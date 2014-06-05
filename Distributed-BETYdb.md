# Distributed instances of BETYdb

## Primary Key Allocations

This allows each distributed system to create new records. 

Any changes to existing records should be done on the server that owns that

| University of Illinois: index 1-1,000,000,000|
| Boston University: index 1,000,000,001-2,000,000,000|
| Brookhaven National Lab: 2,000,000,001-3,000,000,000|
| Purdue| 3,000,000,001-4,000,000,000|
| Virtual Machine| 

## How it works

### Sharing data

Dumps: schema, plus each table exported as a csv file, and tar-zipped. (psql function '\copy'

script [scripts/dump.bety.sh](https://github.com/PecanProject/pecan/blob/master/scripts/dump.bety.sh):
* restricted tables: to dump data from traits, yields, input tables (access_level > 3 and checked != 0)
* anonymizes users
 * sets user1 to carya/illinois with access_level =1, page_access_level = 1, 
 * other users get access_level = 3, page_access_level = 4. 
 * Users id's are preserved in order to allow admin to identify issues that are uncovered in anonymized version of db.
 * runs, workflows contents not dumped


### Tests