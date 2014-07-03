# Running the RSpec tests on betydb.

## Preparing the test database.

1. Create the test database (if it doesn't yet exist): `createdb -O bety test`
1. Go to the root directory of the copy of the bety rails app you are testing.
1. Ensure Rails has a test database configuration: open the file `config/database.yml`.  It should have a section the looks something like

    ```yaml
    test:
      adapter: postgresql
      encoding: unicode
      reconnect: false
      database: test
      pool: 5
      username: bety
      password: bety

    # Optional: If you are able to install the capybara-webkit gem, 
    #           set up a test environment that will also run 
    #           JavaScript tests that rely on it:
    test_js:
      adapter: postgresql
      encoding: unicode
      reconnect: false
      database: test
      pool: 5
      username: bety
      password: bety

    ```
If it doesn't, you can copy the section for `development` and then change the heading and the database specification to `test`.  (Do a second copy with heading `test_js` and database `test` if you want to set up the test_js environment needed for
JavaScript-related tests.)
1. Ensure that the database for your current enviroment (usually "development") is up to date.  You can test this by running

    ```
      rake db:version
    ```
and checking that the version number matches the last migration contained in the `db/migrate/` directory.  If a migration is needed, run

    ```
      rake db:migrate
    ```
*Note: this step assumes the current environment is configured in database.yml.
1. Clone the current environment's database schema into the test database

    ```
    rake db:test:clone_structure
    ```
This will purge any data and schema that were already in the test database, generate a new db/development_structure.sql, and then use this to recreate the test database with new, empty tables. *Note: By _test_ database, I mean the database that is configured as the database to be used by the `test` environment.  This is set in your config/database.yml file.  The _test_ database may or may not be named `test`.
* Note: I found that I ran into permissions problems when attempting this step.  To get around this, I started psql as a superuser and then ran "ALTER USER bety WITH SUPERUSER;" to make user `bety` a superuser as well.  This shouldn't be a security worry if you are just running tests on your own copy of BetyDB.  You may have to re-create the test database (previous step) after a failed clone attempt.]
1. Populate the database from the fixtures:

    ```
    RAILS_ENV=test rake db:fixtures:load
    ```
(The fixtures are YAML files under `test/fixtures`.)


## Running the tests

* The simplest way to run the tests is to simply run `rspec` from the root directory of the copy of the bety rails app you are testing. This will run all the tests under the "spec" directory.
* Note: In order to successfully run JavaScript-based tests that require capybara-webkit, you will have to use the "test_db" environment: `RAILS_ENV=test_js rspec`
* To run a specific file of tests, run `rspec path/to/testfile`.
* You can run a specific test in a file by appending a line number: `rspec path/to/testfile:line_number_of_first_line_of_test`.  This command will appear under the "Failed examples" section of a test run (assuming the test failed); for example `rspec ./spec/features/management_integration_spec.rb:48`
* Some useful options to rspec are: 
  1. --fail-fast (Abort the run on first failure)
  2. --format doc (get nicely formatted output)

## Troubleshooting

Sometimes it is useful to carry out a features test manually as a web site user.  To do this, start up the rails server in the _test_ environment using the command `rails s -etest`.  Many or most of the features tests are written in such a way that you can figure out exactly what actions to carry out in order to mimic the test.