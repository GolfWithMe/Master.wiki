    +--------+---------+------+-----+---------+----------------+
    | Field  | Type    | Null | Key | Default | Extra          |
    +--------+---------+------+-----+---------+----------------+
    | id     | int(11) | NO   | PRI | NULL    | auto_increment |
    | gsid   | int(11) | NO   |     | NULL    |                |
    | userid | int(11) | NO   |     | NULL    |                |
    | sdate  | int(11) | NO   |     | NULL    |                |
    | status | int(2)  | NO   |     | NULL    |                |
    +--------+---------+------+-----+---------+----------------+

### id
The unique id of the record

### gsid
I think this is the unique id of the golf request record

### userid
This looks like the user id of the member

### sdate
I think this is the id of the date record

### status
Status code for the entry, still not sure of the values.  Looks like 0, 1 and 2 are valid values.