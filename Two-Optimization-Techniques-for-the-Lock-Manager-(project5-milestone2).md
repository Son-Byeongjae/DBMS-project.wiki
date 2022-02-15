# Overview
To optimize the lock manager in milestone1, I try to use 2 techniques.
* Implicit Locking
* Lock Compression  

I tried to implement lock compression, but I couldn't fully implement it. So I annotated the code that I implemented.

To apply this technique I add or change some code in lock_acquire().

Previous lock_acquire()
1. There is no bucket  
    1.1 make bucket & make acquired S/X lock object  
2. There is a bucket  
    2.1 if my transaction already acquired same or stronger lock type  
=> Free pass  
    2.2 Check whether there is conflict lock.  
    2.2-1 NO Conflict => make acquired S/X lock object  
    2.2-2 Is conflict => Check deadlock => abort OR waiting  



# Apply Implicit locking & Lock compression
## 1. In case of no bucket  
I divided it into two cases according to the lock mode.  
- S lock : make bucket and acquired S lock object and check the bitmap. 
- X lock : make bucket and just return back to db_update() and do write operation.
```cpp
// Case : No Bucket
if (bucket == NULL) 
{		
	bucket = add_lock_table(table_id, page_id);

	if (lock_mode == SHARED)
	{
		lock_t* new_lock_obj = make_new_lock_object(bucket, key, trx_id, lock_mode);

		// Update Bucket lock list
		bucket->head = new_lock_obj;
		bucket->tail = new_lock_obj;
		new_lock_obj->lock_state = ACQUIRED;
	

		// lock compression
		//new_lock_obj->bitmap[record_index] = true;

		pthread_mutex_unlock(&lock_manager_latch);
		return SUCCESS;
	}
	else if (lock_mode == EXCLUSIVE)
	{
		// Do implicit locking, Don't need to make lock object.
		pthread_mutex_unlock(&lock_manager_latch);
		return SUCCESS;
	}
```
## 2. There is a bucket
### 2.1 if my transaction already acquired same or stronger lock type
Add code that checks whether there is already my implicit lock on record or lock compression.
```cpp
bool is_my_trx_already_acquired_same_or_stronger_lock_type(lock_Bucket* bucket, int64_t table_id, pagenum_t page_id, int64_t key, int trx_id, int lock_mode, int record_index)
{
	char delivery[PAGE_SIZE];
	Slot slot;

	buf_read_page(table_id, page_id, (page_t*)delivery);
	buf_page_latch_release(table_id, page_id);

	memcpy(&slot, delivery+(SLOT_STARTING_POINT + SLOT_SIZE*record_index), SLOT_SIZE);
	int record_trx_id = slot.trx_id;

	// Case : A transaction has already implicit lock(X lock) on that record.
	if (record_trx_id == trx_id) return true;


	/* This code is for lock compression */
	/*
	// Case : lock compression check
	lock_t* temp_lock_obj = bucket->head;

	if (lock_mode == SHARED)
	{
		while (temp_lock_obj != NULL)
		{
			if (temp_lock_obj->owner_trx_id == trx_id && temp_lock_obj->lock_mode == SHARED && temp_lock_obj->lock_state == ACQUIRED)
			{
				if (temp_lock_obj->bitmap[record_index] == true) return true;
			}
			temp_lock_obj = temp_lock_obj->next;
		}
	}
	*/

	// Case : A transaction has already same or stronger lock in record lock list.
	lock_t* temp_lock_obj = bucket->head;

	// First, find the lock object with same record id (to seek record lock list)
	while (temp_lock_obj != NULL)
	{
		if (temp_lock_obj->record_id == key) break;
		temp_lock_obj = temp_lock_obj->next;

	}
	if (temp_lock_obj == NULL) return false;
	
	// Second, find whether my trx's already acquired same or stronger lock type or not.
	while (temp_lock_obj != NULL)
	{
		if (temp_lock_obj->owner_trx_id == trx_id && (temp_lock_obj->lock_mode >= lock_mode) && temp_lock_obj->lock_state == ACQUIRED)
			return true;
		
		temp_lock_obj = temp_lock_obj->same_rid_next;
	}
	if (temp_lock_obj == NULL) return false;
}

```


### 2.2 Check whether there is conflict lock in record lock list.
Add code that checks whether implicit lock is alive or not, if it's alive, check if it's converted or not.  
And for checking lock compression, iterates bucket lock list.
```cpp
pair<int, int> is_conflict_lock_in_record_lock_list(lock_t* pred_same_rid_lock_obj, int64_t table_id, pagenum_t page_id, int trx_id, int64_t record_id, int lock_mode, int record_index)
{

	char delivery[PAGE_SIZE];
	Slot slot;

	buf_read_page(table_id, page_id, (page_t*)delivery);
	pthread_mutex_lock(&trx_manager_latch);
	
	memcpy(&slot, delivery+(SLOT_STARTING_POINT + SLOT_SIZE*record_index), SLOT_SIZE);
	int record_trx_id = slot.trx_id;
	
	// Case : Another trx's implicit lock is active
	if (trx_table.find(record_trx_id) != trx_table.end())
	{
		while (pred_same_rid_lock_obj != NULL)
		{
			if (pred_same_rid_lock_obj->owner_trx_id == record_trx_id && pred_same_rid_lock_obj->lock_mode == EXCLUSIVE && pred_same_rid_lock_obj->lock_state == ACQUIRED) 
			{
				buf_page_latch_release(table_id, page_id);
				pthread_mutex_unlock(&trx_manager_latch);
				return make_pair(IMPLICIT_ALIVE_CONVERTED, -1);
			}
			pred_same_rid_lock_obj = pred_same_rid_lock_obj->same_rid_prev;
		}


		return make_pair(IMPLICIT_ALIVE_NOT_CONVERTED, record_trx_id);
	}
	

	// Case : There is conflict lock in record lock list
	while (pred_same_rid_lock_obj != NULL)
	{
		if (is_conflict_2(pred_same_rid_lock_obj, trx_id, record_id, lock_mode)) 
		{
			buf_page_latch_release(table_id, page_id);
			pthread_mutex_unlock(&trx_manager_latch);
			return make_pair(IS_CONFLICT_LOCK, -1);
		}
		pred_same_rid_lock_obj = pred_same_rid_lock_obj->same_rid_prev;
	}
	

	/* This code is for lock compression */
	/* 
	// Case : There is conflict lock in lock compression.
	if (lock_mode == EXCLUSIVE)
	{
		lock_Bucket* bucket = search_lock_table(table_id, page_id);	
		lock_t* temp_lock_obj = bucket->head;
		
		while (temp_lock_obj != NULL)
		{
			if (temp_lock_obj->lock_mode == SHARED && temp_lock_obj->lock_state == ACQUIRED)
			{
				if (temp_lock_obj->bitmap[record_index] == true) 
				{
					//cout << "conflict in compression \n";

					buf_page_latch_release(table_id, page_id);
					pthread_mutex_unlock(&trx_manager_latch);
					return make_pair(CONFLICT_IN_COMPRESSION, -1);
				}
			}
			temp_lock_obj = temp_lock_obj->next;
		}
	}
	*/

	// There is not conflict lock
	buf_page_latch_release(table_id, page_id);
	pthread_mutex_unlock(&trx_manager_latch);
	return make_pair(NO_CONFLICT, -1);
}
```

* After this conflict check, there can be 5 type of result.
1. NO_CONFLICT
2. IMPLICIT_ALIVE_NOT_CONVERTED
3. IMPLICIT_ALIVE_CONVERTED
4. CONFLICT_IN_COMPRESSION
5. IS_CONFLICT_LOCK

#### Case 1
- S lock   
    - There is already my acquried S lock in bucket lock list  
      => just check on the bitmap in that S lock
    - Otherwise 
      => make acquired S lock, and check in bitmap. 
- X lock :
    - nothing to do, just return and do implicit locking.

#### Case 2 :
- S / X lock : convert the implicit lock to explicit lock object(acquired) in front of my lock object and make my lock object(waiting) and connect them.
& Deadlock checking.

#### Case 3,4,5 :
- S / X lock : make my lock object(waiting) and update lists & Deadlock checking.


### Changed functions for lock compression.
1. 
```cpp
// record_index is for lock compression
bool check_deadlock(lock_t* new_lock_obj, int record_index)
```

For checking compressed S lock I added this code.
This code call is_cycle() if there is acquired S lock which bitmap according do given record_index is true and the owner trx is sleeping
```cpp
// for lock compression
if (new_lock_obj->lock_mode == EXCLUSIVE)
{
	lock_t* temp_lock_obj = new_lock_obj->p_sentinel->head;
		
	// Search bucket lock list
	while (temp_lock_obj != NULL)
	{
		if (temp_lock_obj->lock_mode == SHARED && temp_lock_obj->lock_state == ACQUIRED)
		{
			if (temp_lock_obj->bitmap[record_index] == true && trx_table[temp_lock_obj->owner_trx_id].trx_state == SLEEPING) 
			{
				if (is_cycle(temp_lock_obj->owner_trx_id, new_lock_obj->owner_trx_id)) return true; 
			}
		}
	}
	temp_lock_obj = temp_lock_obj->next;
}

```  


2. 
```cpp
bool is_cycle(int suspicious_trx_id, int new_trx_id)
```
To check lock compression for each waiting X lock object in trx_lock_list in conflict lock's owner
```cpp
// for lock compression
if (trx_lock_obj->lock_state == WAITING && trx_lock_obj->lock_mode == EXCLUSIVE)
{
	lock_t* temp_lock_obj = trx_lock_obj->p_sentinel->head;
					
	Leaf_page* leaf_page = (Leaf_page*)malloc(sizeof(Leaf_page));
	char delivery[PAGE_SIZE] = {};
	Slot slot;

	int64_t table_id = trx_lock_obj->p_sentinel->table_id;
	pagenum_t page_id = trx_lock_obj->p_sentinel->page_id;

	buf_read_page(table_id, page_id, (page_t*)leaf_page);
	buf_page_latch_release(table_id, page_id);
							
	memcpy(delivery, leaf_page, PAGE_SIZE);

	long low = 0, high = leaf_page->numOfkeys-1, mid = 0;
	while (low <= high)
    	{
     		mid = (low + high) / 2;
		memcpy(&slot, delivery+(SLOT_STARTING_POINT+SLOT_SIZE*mid), SLOT_SIZE);
		
       		if ( slot.key == trx_lock_obj->record_id ) break;
     		else if ( slot.key > trx_lock_obj->record_id ) high = mid-1;
      		else low = mid+1;
    	}
							
	int record_index = mid;
	free(leaf_page);	
					
	// Search bucket lock list
	while (temp_lock_obj != NULL)
	{
	        if (temp_lock_obj->lock_mode == SHARED && temp_lock_obj->lock_state == ACQUIRED)
		{	
		        if (temp_lock_obj->bitmap[record_index] == true && trx_table[temp_lock_obj->owner_trx_id].trx_state == SLEEPING) 
			{
							
				if (temp_lock_obj->owner_trx_id == new_trx_id)  return true;
			}
			trx_t& temp_trx_obj = trx_table[temp_lock_obj->owner_trx_id];
			if (temp_trx_obj.visited != true)
			{
				q.push(temp_lock_obj->owner_trx_id);
				temp_trx_obj.visited = true;
			}
		}
	}
	temp_lock_obj = temp_lock_obj->next;				
}
```

3.
```cpp
int lock_release(lock_t* lock_obj) 
```
if lock object to be released is acquired S lock, then check its bitmap to wake up successor lock object.

```cpp
/* This code is for lock compression
else if (lock_obj->lock_mode == SHARED && lock_obj->lock_state == ACQUIRED)
{
	char delivery[PAGE_SIZE];
	Slot slot;

	int64_t table_id = lock_obj->p_sentinel->table_id;
	pagenum_t page_id = lock_obj->p_sentinel->page_id;

	buf_read_page(table_id, page_id, (page_t*)delivery);
	buf_page_latch_release(table_id, page_id);

	for (int i = 0; i < MAX_NUM_OF_SLOT; i++)
	{
		if (lock_obj->bitmap[i] == true)
		{
			memcpy(&slot, delivery+(SLOT_STARTING_POINT + SLOT_SIZE * i), SLOT_SIZE);
			int record_id = slot.key;

			lock_t* temp_lock_obj = lock_obj->p_sentinel->head;

			// First, find record lock list
			while (temp_lock_obj != NULL)
			{
				if (temp_lock_obj->record_id == record_id) break;
				temp_lock_obj = temp_lock_obj->next;

			}
			if (temp_lock_obj == NULL) return false;


			// Released lock is compressed S lock.
			// If another lock is acquried, then nothing to do.
			// Else no one else is not acquired, then awake.
			if (!is_acquired_lock_in_record_lock_list(lock_obj))
			{
				lock_t* next_same_rid_lock_obj = temp_lock_obj->same_rid_next;
			
				while (next_same_rid_lock_obj != NULL)
				{
					pthread_cond_signal(&next_same_rid_lock_obj->cond);

					if (!is_conflict_1(next_same_rid_lock_obj, next_same_rid_lock_obj->same_rid_next))
						next_same_rid_lock_obj = next_same_rid_lock_obj->same_rid_next;
					else break;
				}
			}
		}
	}
}
```




