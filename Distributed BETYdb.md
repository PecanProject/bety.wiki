# Distributed instances of BETYdb

## Instructions for Importing Exporting Data

You can sync a local instance of the BETYdb database with other instances.

This is done using the [`load.bety.sh`](https://github.com/PecanProject/pecan/blob/master/scripts/load.bety.sh) script:

```sh
MYSITE=X REMOTESITE=Y load.bety.sh
```
This will set the number range based on the `MYSITE` variable

> (1,000,000,000 * MYSITE) - ((1,000,000,000 * (MYSITE + 1)) - 1)

### Primary Key Allocations

Assigning a unique set of primary key values to each instance of BETYdb allows each distributed system to create new records that can later be shared, and to import new records from other databases.

Any changes to existing records should be done on the server that owns that

|Institution | server | url | id | allocated primary key values| 
|---|---|---|---|---|
| University of Illinois|ebi-forecast.igb.illinois.edu| https://betydb.org| 0 | 1-1,000,000,000|
| Boston University| | | 1 | 1,000,000,001-2,000,000,000|
| Brookhaven National Lab|test.esh.bnl.gov|http://test.esh.bnl.gov/bety|  2 | 2,000,000,001-3,000,000,000|
| Purdue| bety.bio.purdue.edu | http://bety.bio.purdue.edu/ | 3 | 3,000,000,001-4,000,000,000|
| Virginia Tech| | | 4 | 4,000,000,001-5,000,000,000|
| Virtual Machine|localhost|  https://localhost:6480/bety| 99 | 99,000,000,000-a zillion|

### How it works

#### Exporting Data

The [dump.bety.sh](https://github.com/PecanProject/pecan/blob/master/scripts/dump.bety.sh) script does the following:
* dumps all data except:
 * (access_level > 3 and checked != 0) restricted tables: traits, yields, input tables 
* anonymizes users
 * sets user1 to carya/illinois with access_level =1, page_access_level = 1, 
 * other users get access_level = 3, page_access_level = 4. 
 * Users id's are preserved in order to allow admin to identify issues that are uncovered in anonymized version of db.
 * runs, workflows contents not dumped (after implementing benchmarking, we will need to dump reference runs)

Output: 
* schema as .sql file, named after the most recent value in migrations table, to ensure that the data can be loaded (schema versions must match in order to sync)
* each table exported as a csv file, and tar-zipped. (psql function '\copy')

#### Importing Data

The [load.bety.sh](https://github.com/PecanProject/pecan/blob/master/scripts/load.bety.sh) script will import data from other servers.

### Tests

## Feedback Tab

New users and 'feedback tab' submissions are sent to all users with Admin privileges ([gh-56](https://github.com/PecanProject/bety/issues/)).
 
## Design

No one has attempted this yet, but it should be simple to set up a system where each host is able to implement an institution or project specific design (e.g. colors, header, text on the front page). However, please keep the footer with citation information and sponsors intact. 

## Remaining concerns

* to get latest data, have to query each server (or can get full dump from one server, but this is as out of date as the last sync)
* to edit data from records owned by another server, must edit on that server (or risk loosing this on next update)
* only MsSQL has properly syncing across master databases (others have master and slave, but only write to master, slaves are read-only).