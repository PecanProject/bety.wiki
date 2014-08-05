
## Overview

see https://ebi-forecast.igb.illinois.edu/redmine/issues/1918

## New features

* add "select / create citation". User should be able to select or create a citation before uploading. Currently, the upload workflow requires user to navigate away from bulk upload page in order to create a new citation.
* relax checks on strings in data and on column headers (ignore spaces, capitalization)
* make interface design consistent with rest of website (and use elements from http://pecandev.igb.illinois.edu/)

## Adding Constraints

add constraints as needed to support bulk upload (see related [Redmine issue 2033](https://ebi-forecast.igb.illinois.edu/redmine/issues/2033))

when adding constraints, move violators to new databases:
* 'ebi_violators' for data that violate constraints
* 'ebi_orphans` for orphaned records in lookup tables (e.g. records that are not referenced by a foreign key)

## Saving raw data 

**to be implemented later**

1. allow raw data to be uploaded to dbfiles 
2. register in dbfiles
3. link raw data to records (either via citations or a new field or new table (e.g. using the dbfiles container_type to indicate that this is a type 'trait/yield upload')
