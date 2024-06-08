## How to import data from csv file

```
% sqlite3 MyMoheS.sqlite

SQLite version 3.40.1 2022-12-28 14:03:47
Enter ".help" for usage hints.

sqlite> .mode csv
sqlite> .import /Users/zhamri/Downloads/race.csv t001race
```