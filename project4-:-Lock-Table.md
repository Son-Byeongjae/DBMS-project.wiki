# Components of Lock Table

### 0. Mutex
```cpp
pthread_mutex_t lock_table_latch;
```
Using lock_table_latch, we determine the order of the access of threads to shared resources.


### 1. Hash Table
```cpp
Bucket* lock_table[TABLE_SIZE];
```

```cpp
typedef struct Bucket
{
	int64_t table_id;
	int64_t record_id;
	lock_t* tail;
	lock_t* head;
	struct Bucket* link;
}Bucket;
```

The lock table uses a hash table as a data structure which has buckets corresponding to the table id and key. Each bucket has a lock list(tail, head) and uses it to manage multi-threads. and it has a table id, record id, and link for the next bucket.

#### add_lock_table()
```cpp
Bucket* add_lock_table(int64_t table_id, int64_t key)
{
    int64_t hash_val = hash_func(table_id, key);

    Bucket* bucket = (Bucket*)malloc(sizeof(Bucket));
    if ( bucket == NULL ) return NULL;

    bucket->table_id = table_id;
    bucket->record_id = key;
    bucket->tail = NULL;
    bucket->head = NULL;
    bucket->link = lock_table[hash_val];
    lock_table[hash_val] = bucket;

    return bucket;
}

```
To solve the collision problem, the chaining method was used.   
If there is no bucket corresponding to the table id and record id(key), create a new bucket and add it to the front of the corresponding chain.


#### hash_func()
```cpp
int64_t hash_func(int64_t table_id, int64_t key)
{
    return (table_id%TABLE_SIZE + key%TABLE_SIZE)%TABLE_SIZE;
}
```
And table id and record id are combined like this. By doing modular operation with hash table size, we can get the key of hash table.


#### search_lock_table()
```cpp
Bucket* search_lock_table(int64_t table_id, int64_t key )
{
    int64_t hash_val = hash_func(table_id, key);
    Bucket* bucket;

    for( bucket = lock_table[hash_val]; bucket; bucket = bucket->link )
    {
        if ( bucket->table_id == table_id && bucket->record_id == key )
            return bucket;
    }

    return NULL;
}
```
Calculate the key of the hash table using table id and record id, and navigate the lock table sequentially from the beginning of the corresponding chain.


### 2. Lock List

```cpp
struct lock_t 
{
	lock_t* prev;
	lock_t* next;
	Bucket* p_sentinel;
	pthread_cond_t cond;	
};

typedef struct lock_t lock_t;
```
Each lock object has a pointer to its previous and next lock object and has a bucket pointer with a lock list to which it currently belongs. It also has a condition variable for sequentially managing multi-threads.



# Design of Lock Table

#### init_lock_table()
```cpp
int init_lock_table() 
{
	 for( int64_t i = 0; i < TABLE_SIZE; i++ )
		 lock_table[i] = NULL;

	 return pthread_mutex_init(&lock_table_latch, NULL);
}
```
Initialize lock table and mutex.

#### lock_acquire()
```cpp
lock_t* lock_acquire(int64_t table_id, int64_t key) 
{
	if (pthread_mutex_lock(&lock_table_latch) != 0) return NULL;

	Bucket* bucket = search_lock_table(table_id, key);	
	if ( bucket == NULL ) bucket = add_lock_table(table_id, key);

	lock_t* lock_obj = (lock_t*)malloc(sizeof(lock_t));
	if ( lock_obj == NULL ) return NULL;
	
	lock_obj->p_sentinel = bucket;
	if (pthread_cond_init(&lock_obj->cond, NULL) != 0) return NULL;

	if ( bucket->head == NULL )
	{
		bucket->head = lock_obj;
		bucket->tail = lock_obj;
		lock_obj->prev = NULL;
		lock_obj->next = NULL;
	}
	else 
	{
		bucket->tail->next = lock_obj;
		lock_obj->prev = bucket->tail;
		bucket->tail = lock_obj;
		lock_obj->next = NULL;

		if (pthread_cond_wait(&lock_obj->cond, &lock_table_latch) != 0) return NULL;
	}

	if (pthread_mutex_unlock(&lock_table_latch) != 0) return NULL;
	
	return lock_obj;
}
```

Allocate and add a new lock object to the lock list of the record having the key. 
If the header of the bucket containing the corresponding lock list is null, update the lock list and return the address of the new lock object because there is currently no precursor's lock object. Otherwise, since the current lock list has a predecessor's lock object, the thread remains in a wait state until the predecessor releases the lock using the condition variable of the new lock object. And it is added at the end of the lock list. 
Synchronize this process using lock_table_latch. (pthread_mutex_lock, pthread_mutex_unlock) 


#### lock_release()
```cpp
int lock_release(lock_t* lock_obj) 
{
	if (pthread_mutex_lock(&lock_table_latch) != 0) return -1;
	
	Bucket* bucket = lock_obj->p_sentinel;

	if ( bucket->tail == lock_obj )
	{
		bucket->head = NULL;
		bucket->tail = NULL;	
	}
	else
	{
		bucket->head = lock_obj->next;
		lock_obj->next->prev = NULL;
		if (pthread_cond_signal(&bucket->head->cond) != 0) return -1;
	}
	free(lock_obj);
	if (pthread_mutex_unlock(&lock_table_latch) != 0) return -1;
	
	return 0;
}
```
Delete the corresponding lock_obj from the lock list, and if the tail of the bucket does not point to that lock_obj (if there is a thread waiting on the lock list), wake up the successor using the pthread_cond_signal(). Synchronize this process using lock_table_latch. (pthread_mutex_lock, pthread_mutex_unlock)
