## Description
This table holds the list of golfers that members do not want to golf with again.

## Field Descriptions
### uid
The unique record ID


## Table Layout

## Creation Script
    create table _gwm_member_blacklist (uid int auto_increment, MemberID int, BlacklistID int, primary key(uid));