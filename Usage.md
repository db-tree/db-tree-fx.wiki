# DB Tree
Database row search and navigation using primary and foreign key constaints.

[[https://github.com/vzhn/db-tree-fx/blob/master/site/screen.png|alt=MainWindow]]

## Usage

### Search
Enter text to the search field and hit `Enter`:

[[https://github.com/vzhn/db-tree-fx/blob/master/site/search-2.png]]

4 rows was found. One row in `DEPARTMENTS` table, one in `EMPLOYEES` and two in `JOB_HISTORY`.

### Navigation
Expand `EMPLOYEES` node: 

[[https://github.com/vzhn/db-tree-fx/blob/master/site/search-3.png]]

Column `JOB_ID` is a foreign key that refers to row in `JOBS` table. 
Expanding `JOB_ID` node gives you access to referenced row in `JOBS` table: 

[[https://github.com/vzhn/db-tree-fx/blob/master/site/search-4.png]]

### Human-readable value expressions

Note that primary key value `AD_ASST` is not readable enough. `Administration Assistant` is more convenient. 
There is ability to compose readable string from
other columns value. Double-click `String` cell and type `JOB_TITLE`: 

[[https://github.com/vzhn/db-tree-fx/blob/master/site/search-5.png]]

Now you see `Administration value` in String column that is more convenient than primary key value.

[[https://github.com/vzhn/db-tree-fx/blob/master/site/search-7.png]]

### Advanced search

You can select any text or number column for search. For example `JOBS.JOB_TITLE`.

[[https://github.com/vzhn/db-tree-fx/blob/master/site/search-8.png]]

[[https://github.com/vzhn/db-tree-fx/blob/master/site/search-9.png]]