## Design/Implementation details on Analysis/Redo/Undo Pass

### Analysis pass
```cpp
std::list<int> analysis_pass()
{
	std::list<int> winners, losers;
	fprintf(fp, "[ANALYSIS] Analysis pass start\n");

	LogRecord1_t log_record;
	uint64_t offset = 0;
	int log_size = 0;
	int max_trx_id = 1;
	while (1)
	{
		pread(log_fd, &log_size, sizeof(int), offset);
		if (log_size == 0) break;
		
		pread(log_fd, &log_record, sizeof(log_record), offset);

		if (log_record.type == BEGIN)
		{
			losers.push_back(log_record.trx_id);
		}
		else if (log_record.type == COMMIT || log_record.type == ROLLBACK)
		{
			losers.remove(log_record.trx_id);
			winners.push_back(log_record.trx_id);
		}

		if (log_record.trx_id > max_trx_id)
			max_trx_id = log_record.trx_id;

		if (log_record.LSN > flushedLSN)
			curr_LSN = log_record.LSN + log_record.log_size;

		offset += log_size;
	}

	TRX_ID = max_trx_id;
	flushedLSN = curr_LSN;

	fprintf(fp, "[ANALYSIS] Analysis success. Winner:");
	for (int winner_id : winners)
		fprintf(fp, " %d", winner_id);

	fprintf(fp, ", Loser:");
	for (int loser_id : losers)
		fprintf(fp, " %d", loser_id);

	fprintf(fp, "\n");

	return losers;
}
```
It traverses all the logs in the log file from beginning to end to end. If BEGIN type log, add trx_id written on the log record to the loser first.  
 And for the log corresponding to COMMIT or ROLLBACK, delete the trx_id written on the log record from the loser list and add it to the winner list.    
The transaction ID must be assigned after the transaction ID before crash, so it recovers to the maximum value of the transaction ID written in the log file.  
The flushed LSN of the in-memory also sets the sum of log sizes in the log file. 


### Redo pass
```cpp
void redo_pass(int flag, int log_num)
{
	fprintf(fp, "[REDO] Redo pass start\n");
	
	LogRecord1_t log_record;
	LogRecord2_t log_record2;
	uint64_t offset = 0;
	int log_size = 0;
	char filename[20];
	char delivery[PAGE_SIZE];
	int64_t page_LSN;

	while (1)
	{
		if (log_num == 0) break;
		if (flag == 1) log_num--;


		pread(log_fd, &log_size, sizeof(int), offset);
		if (log_size == 0) break;
		
		pread(log_fd, &log_record, sizeof(log_record), offset);

		if (log_record.type == BEGIN)
		{
			fprintf(fp, "LSN %lu [BEGIN] Transaction id %d\n", log_record.LSN, log_record.trx_id);
		}
		else if (log_record.type == COMMIT)
		{
			fprintf(fp, "LSN %lu [COMMIT] Transaction id %d\n", log_record.LSN, log_record.trx_id);
		}		
		else if (log_record.type == ROLLBACK)
		{
			fprintf(fp, "LSN %lu [ROLLBACK] Transaction id %d\n", log_record.LSN, log_record.trx_id);
		}
		else 
		{	
			pread(log_fd, &log_record2, sizeof(log_record2), offset);

			sprintf(filename, "DATA%lu", log_record2.table_id);
			file_open_table_file(filename);	
			buf_read_page(log_record2.table_id, log_record2.pagenum, (page_t*)delivery);
			memcpy(&page_LSN, delivery+24, 8);  

			// redo write only log.LSN > page_LSN
			if (log_record2.LSN > page_LSN) 
			{
				uint16_t data_len = log_record2.data_len;
				char new_image[MAX_SIZE_OF_VALUE];
				pread(log_fd, new_image, offset+48+data_len, data_len);
				
				memcpy(delivery+log_record2.offset, new_image, data_len);
				memcpy(delivery+24, &log_record2.LSN, 8);

				buf_write_page(log_record2.table_id, log_record2.pagenum, (page_t*)delivery);

				if (log_record2.type == UPDATE)
					fprintf(fp, "LSN %lu [UPDATE] Transaction id %d redo apply\n", log_record2.LSN, log_record2.trx_id);
				else if (log_record2.type == COMPENSATE)
				{
					uint64_t next_undo_lsn;
					pread(log_fd, &next_undo_lsn, offset+48+(2*data_len), 8);
					fprintf(fp, "LSN %lu [CLR] next redo lsn %lu\n", log_record2.LSN, next_undo_lsn);
				}
			}
			else // consider redo! (just skip)
			{
				fprintf(fp, "LSN %lu [CONSIDER-REDO] Transaction id %d\n", log_record.LSN, log_record.trx_id);
				buf_page_latch_release(log_record2.table_id, log_record2.pagenum);
			}
		}

		offset += log_size;
	}


	if (flag != 1) fprintf(fp, "[REDO] Redo pass end\n");
}

```

According to the ARIES algorithm redo all logs written in the log file regardless of winner and loser. to reconstruct the database state as of the time of the crash.  
In the case of update or compensate log, the speed was accelerated using the condider-redo method to run redo.


### Undo pass
Explore the log file from the beginning and identify the last LSN for each transaction. And run undo until the loser disappears.  
If detecting the log of the BEGIN type, add the log record of the ROLLBACK type and delete the trx_id from the loser list.  
If it's a COMPENSATE log, undo the log record corresponding to the next undoLSN written in the log and set the prevLSN of the record to next undoLSN.

