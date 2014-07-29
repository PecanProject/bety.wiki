# Running the RSpec tests on betydb.

## Preparing the test database.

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
1. Create the test database by running

    ```
    rake db:test:prepare
    ```
This will check for any pending migrations in the current environment's database.  If there are none, it will re-create the *\_structure.sql file for that environment (usually db/development_structure.sql), create the database for the test environment ("test" if you use the confiugration listed above) and then create the tables, views, functions, etc. mentioned in the _structure_ file.
1. If there are pending migrations, run them ("`rake db:migrate`") and repeat the previous step.
*Note: I found that I ran into permissions problems when attempting this step.  To get around this, I started psql as a superuser and then ran "ALTER USER bety WITH SUPERUSER;" to make user `bety` a superuser as well.  This shouldn't be a security worry if you are just running tests on your own copy of BetyDB.]
1. If there are pending migrations, run them ("rake db:migrate") and repeat the previous step.
1. Populate the database from the fixtures:

    ```
    RAILS_ENV=test rake db:fixtures:load
    ```
(The fixtures are YAML files under `test/fixtures`.)


## Running the tests

* The simplest way to run the tests is to simply run 

    ```
    RAILS_ENV=test_js rspec
    ```
from the root directory of the copy of the bety rails app you are testing. This will run all the tests under the "spec" directory, with support for JavaScript-based tests that require capybara-webkit enabled.
* If you did not set up the test_js environment or did not install capybara-webkit, you can run all the tests that do not need webkit support with the command

    ```
    rspec --tag ~js
    ```
This will skip all the tests that have the tag `:js => true` and run all the others in the default testing environment (vis. "`test`").  Conversely, to run _only_ the tests requiring capybara-webkit, use the command

    ```
    RAILS_ENV=test_js rspec --tag js
    ```
* To run a specific file of tests, run `rspec path/to/testfile`, optionally specifying the test_js environment and/or using the --tag option to skip certain tests.
* You can run a specific test in a file by appending a line number: 

    ```
    rspec path/to/testfile:line_number_of_first_line_of_test
    ```
This command will appear under the "Failed examples" section of a test run (assuming the test failed); for example 

    ```
    rspec ./spec/features/management_integration_spec.rb:48
    ```
* Some useful options to rspec are: 
  1. --fail-fast (Abort the run on first failure)
  2. --format doc (get nicely formatted output)

## Troubleshooting

Sometimes it is useful to carry out a features test manually as a web site user.  To do this, start up the rails server in the _test_ environment using the command `rails s -etest`.  Many or most of the features tests are written in such a way that you can figure out exactly what actions to carry out in order to mimic the test.