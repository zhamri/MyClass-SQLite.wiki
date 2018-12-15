# Example:

## Create Table:

```sql
CREATE TABLE COMPANY(  
   ID INT PRIMARY KEY     NOT NULL,  
   NAME           TEXT    NOT NULL,  
   AGE            INT     NOT NULL,  
   ADDRESS        CHAR(50),  
   SALARY         REAL  
); 

CREATE TABLE AUDIT(  
    EMP_ID INT NOT NULL,  
    ENTRY_DATE TEXT NOT NULL  
); 

```

## Create Trigger:

```sql
CREATE TRIGGER audit_log AFTER INSERT   
ON COMPANY  
BEGIN  
INSERT INTO AUDIT(EMP_ID, ENTRY_DATE) VALUES (new.ID, datetime('now'));  
END; 
```

## Insert a record:

```sql
INSERT INTO COMPANY (ID,NAME,AGE,ADDRESS,SALARY)
VALUES (1, 'Paul', 32, 'California', 20000.00 );
```

## Listing TRIGGERS:

```sql
select * from sqlite_master 
where type='trigger';
```

## References:

1. [SQLite Trigger: AFTER INSERT/ BEFORE INSERT](https://www.javatpoint.com/sqlite-trigger-after-insert)