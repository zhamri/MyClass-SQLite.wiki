# Command Line Examples:

## Check Version:
```
$ sqlite3 -version
```

## Create Database:
```
$ sqlite3 My_Database.db
```
>If the file exists, it is opened.

## Execute SQL commands from the shell: 
```
$ sqlite3 my_database.db "SELECT * FROM my_table;"
```

## Help:
```
sqlite> .help
```
OR
```
$ sqlite3 --help
```

## List Settings / Display Info:
```
sqlite> .show
```

## Open a Database:
```
sqlite> .open My_Database.db
```

## List Database:
```
sqlite> .databases
```

## Create a Table - `Cars`
```sql
sqlite> CREATE TABLE Cars(Id INTEGER PRIMARY KEY, Name TEXT, Price INTEGER);
```

## Insert Records:
```sql
sqlite> INSERT INTO "Cars" VALUES(1,'Audi',52642);  
sqlite> INSERT INTO "Cars" VALUES(2,'Mercedes',57127);
```

## List Table:
```
sqlite> .tables
```

## Show the Structure of a Table:
```
sqlite> .schema Cars
```
>It gives the DDL SQL to create the table.

## List All Records:
```
sqlite> SELECT * FROM Cars;
```

## Change Separator between Columns:
```
sqlite> .separator :
```
>By default, the output mode is line and the separator is |.

## Output Modes: 
```
sqlite> .mode column  
sqlite> .headers on
```
>By default, the headers are hidden.

## Adjust Column Widths:
```
sqlite> .width 15 18
```
>The first column will be 15 characters wide and the second 18.

## Dump a Table:
```
sqlite> .dump Cars
```
>The .dump command shows us the SQL necessary to create the Cars table.

## Redirect the Output to a File:
```sql
sqlite> .output stid3014.sql
sqlite> .dump Cars
```
> The .output command will redirect the output to the `stid3014.sql` file.

## Clear Screen:
```
sqlite> .shell clear  
```
>The `Ctrl+L` clears the screen and `Ctrl+U` clears the current line.

## Quit/Exit
```
sqlite> .q 
```
OR 
``` 
sqlite> .quit  
```
OR  
```
sqlite> .exit  
```
> OR press Ctrl+D

## Show the Contents of the `stid3014.sql` file:
```
$ cat stid3014.sql 
```

## Reading SQL:
```
sqlite> .read stid3014.sql
```
>Execute all the commands in the `stid3014.sql` file. 

## The `.sqlite_history` file:
```
$ tail -5 ~/.sqlite_history   
$ head -5 ~/.sqlite_history 
```
>Using the tail command, we show the last five entries.  
>Using the head command, we show the first five entries.

## References:

1. [The sqlite3 command line tool](http://zetcode.com/db/sqlite/tool/)
2. [SQLite Commands](https://www.javatpoint.com/sqlite-commands)


