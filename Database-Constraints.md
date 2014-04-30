# Categories of Constraints

1.	value constraints
 *	range constraints on continuous variables
 *	“enum” constraints on, for example, state or country designations; this is a form of normalization (“US” and “USA” should be folded into a common designation); forms utilized by SELECT controls should perhaps be favored
 *	consistency constraints: for example (year, month, day) can’t be (2001, 2, 29); or city-(state)-country vs. latitude-longitude (this may be hard, but some level of checking may not be too difficult; for example, “select * from sites where country in ('US', 'United States', 'USA') and lon > 0;” shouldn’t return any rows)
2.	foreign key constraints
3.	non-NULL constraints
4.	uniqueness constraints (esp. designation of natural key)

# Value Constraints

## Covariates

*	Check level is in the range corresponding to variable referenced by variable_id.
	
## 	managements:

*	mgmttype: constrain to one of the values in the web interface’s dropdown
*	level: should be either >= 0 or NULL (or perhaps we should create a new type that allows "missing" as text value alongside numeric values)
*	units: should be constrained to a known set of values—in fact, on a per mgmttype basis; currently there are several varying designations for the same unit in a number of cases
*	date: CHECK(date < NOW()) 
*	dateloc: should be constrained to specific values
* all values of citation_id in managements should also be associated with treatment via citations_treatments table

##	species:

*	Ensure scientificname LIKE CONCAT(genus, ‘ ‘, species, ‘%’)
*	Ensure genus is capitalized.

## 	sites:

*	each site must have a lat, lon
 *	lat range -90, 90
 *	lon range -180, 180
*	Standardize geographic names (city, country, state) using TIGER / OpenStreetMap.  
 *	use geocoding / reverse geocoding to enfoce consistency between lat, lon and city, state, country 
 *	country names should be normalized (use enum?)
*	som: 0 – 100
*	mat: range: -50, 150 
*	masl: -1000, 30,000
*	sitename: unique and non-null; also, ensure it does not have leading or trailing white space and no internal sequences of 2 or more consecutive spaces.  (A similar white space constraint should apply to all textual keys in all tables.)
	
## traits:

*	identify required foreign keys
*	It isn’t clear what a natural key would be, but it would probably involve several foreign key columns.  Perhaps (site_id, specie_id, cultivar_id, treatment_id, variable_id, and some combination of date and time fields.  But it is important to have some sort of uniqueness constraint other than just the default unique-id constraint.  For example, if the web-interface user accidentally presses the Create button on the New Trait page twice, two essentially equal trait rows will be created (they will differ only in the id and timestamp columns).
*	check date/time fields consistency: For example, if dateloc is 91—97, date and date_year should both be NULL (but maybe old data doesn’t adhere to this?).  If date_year, date_month, or date_day is NULL, date should be NULL as well.
*	Check mean is in the range corresponding to the variable referenced by variable_id.
*	Constraint (n, statname): For example if n =1, statname should be NULL.
*	specie_id and cultivar_id need to be consistent.
	
## treatments:

*	possibly standardize capitalization of names (easiest would be to have all words in all names not capitalized; this would convey the most information because (e.g.) author names would stand out from other words)
*	similarly for definitions
*	control: can there be more than one control treatment per citation (currently there often are)
*	names should be unique within a citation

## users:

*	Uniqueness: login, email
*	Non-null: login, name(?), crypted_password, salt, access_level, page_access_level
	


## yields: [see also traits constraints]

* mean should be in the range of plausible yield values

# Foreign Key Constraints

All foreign key constraints follow the form `table_id references tables`, following Ruby style conventions. 

A [Github Gist](https://gist.github.com/dlebauer/12d8d9ed1b2965301d64) contains a list of foreign key constraints to be placed on BETYdb. The foreign keys are named using the form `fk_foreigntable_lookuptable_1` where the foreigntable has the foreign key. 

# Non Null Constraints

This is a list of fields that should not be allowed to be null. In all cases, the primary key should not be null. For many-to-many relationship tables, the foreign keys should be non-null.

* citations: author, year, title
* covariates: trait\_id, variable\_id
* cultivars: specie\_id, name
* dbfiles: file_name, file\_path, container\_type, container\_id, machine\_id
* ensembles: workflow\_id
* formats: dataformat
* formats\_variables: ?
* inputs: name, access\_level, format\_id
* likelihoods: run\_id, variable\_id, input\_id
* machines: hostname
* managements: date, management\_type
* methods: name, description, citation\_id
* models: model\_name, model\_path, revision, model\_type
* pfts: definition, name
* posteriors: pft\_id, format\_id
* priors: phylogeny, variable\_id, distn, parama, paramb
* runs: model\_id, site\_id, start\_time, finish\_time, outdir, outprefix, setting, parameter\_list, started\_at, ensemble\_id (note: finished\_at will not be available when record is created)
* sites: lat, lon, sitename, greenhouse
* species: genus, species, scientificname
* traits: specie\_id, citation\_id, treatment\_id, mean, variable\_id, checked, access\_level
* treatments: name, control
* users: login, name, email, crypted\_password, salt, access\_level, page\_access\_level, apikey
* variables: namem, units 
* workflows: folder, started\_at, site\_id, model\_id, hostname, params, advanced\_edit, start\_date, end\_date 
* yields: specie\_id, citation\_id, treatment\_id, mean, variable\_id, checked, access\_level



# Uniqueness constraints

These are "natural keys", i.e. combinations of fields that should be unique within a table. Ideally, each table would have a natural key, but a table may have 0, 1, or many uniqueness constraints.

For many-to-many relationship tables, the foreign key pairs should be unique; these should be implemented but are not listed here for brevity.

* citations: author, year, title
* covariates: trait\_id, variable\_id
* cultivars: specie\_id, name
* dbfiles: file\_name, file\_path, machine\_id
* dbfiles: container\_type, container\_id
* formats\_variables: ?
* formats: site\_id, start\_date, end\_date, format\_id
* likelihoods: run\_id, variable\_id, input\_id
* machines: hostname
* managements: date, management\_type
* methods: name, citation\_id
* models: model\_path
* pfts: name
* posteriors: pft\_id
* priors: phylogeny, variable\_id, distn, parama, paramb
* priors: phylogeny, variable\_id, notes
* runs: (?) model\_id, site\_id, start\_time, finish\_time, parameter\_list, ensemble\_id
* sites: lat, lon, sitename
* species: scientificname (not genus, species because there may be multiple varieties)
* traits: site\_id, specie\_id, citation\_id, cultivar\_id, treatment\_id, date, time, variable\_id, entity\_id, method\_id, date\_year, date\_month, date\_day, time\_hour, time\_minute
* treatments: 
 * for a given citation, name should be unique; 
 * for a given citation and site, there should be only one control
* users: (each of the following fields should be independently unique from other records) 
 * login
 * email
 * crypted\_password
 * salt 
 * apikey
* variables: name
* workflows: site\_id, model\_id, params, advanced\_edit, start\_date, end\_date
* yields: site\_id, specie\_id, citation\_id, cultivar\_id, treatment\_id, date, entity\_id, method\_id, date\_year, date\_month, date\_day