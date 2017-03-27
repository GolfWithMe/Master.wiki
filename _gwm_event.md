# _gwm_event

## Table Layout

`+--------------+------------+------+-----+---------+----------------+`
`| Field        | Type       | Null | Key | Default | Extra          |`
`+--------------+------------+------+-----+---------+----------------+`
`| uid          | int(11)    | NO   | PRI | NULL    | auto_increment |`
`| RequesterID  | int(11)    | YES  |     | NULL    |                |`
`| GroupID      | int(11)    | YES  |     | NULL    |                |`
`| CourseID     | int(11)    | YES  |     | NULL    |                |`
`| MaxPicks     | int(11)    | YES  |     | NULL    |                |`
`| MaxResponses | int(11)    | YES  |     | NULL    |                |`
`| Notify       | tinyint(1) | YES  |     | NULL    |                |`
`| Opened       | datetime   | YES  |     | NULL    |                |`
`| Closed       | datetime   | YES  |     | NULL    |                |`
`| ResponsBy    | date       | YES  |     | NULL    |                |`
`| FinalDate    | date       | YES  |     | NULL    |                |`
`| FinalTime    | time       | YES  |     | NULL    |                |`
`| Status       | int(11)    | YES  |     | NULL    |                |`
`+--------------+------------+------+-----+---------+----------------+`
`13 rows in set (0.00 sec)`


## Creation Script
create table _gwm_event (uid int auto_increment, RequesterID int, GroupID int, CourseID int, MaxPicks int, MaxResponses int, Notify bool, Opened datetime, Closed datetime, ResponsBy date, FinalDate date, FinalTime time, Status int, primary key(uid));