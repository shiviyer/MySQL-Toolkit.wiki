This is a Python script for real-time monitoring of MySQL locks. The script depends on the performance_schema.data_locks table, which provides information about the data locks that threads have acquired in the server. The table contains columns that describe the lock, including:

- THREAD_ID: The ID of the thread that holds the lock.
- EVENT_NAME: The name of the event or process that is acquiring the lock.
- OBJECT_SCHEMA: The schema of the database object being locked.
- OBJECT_NAME: The name of the database object being locked.
- OBJECT_TYPE: The type of the database object being locked (e.g. table, database, row).
- LOCK_TYPE: The type of lock being acquired (e.g. read, write, exclusive).
- LOCK_MODE: The mode of the lock being acquired (e.g. shared, exclusive).
- LOCK_DURATION: The duration of the lock in microseconds.
- LOCK_STATUS: The status of the lock (e.g. granted, waiting).
- SQL_TEXT: The SQL statement that caused the lock.


