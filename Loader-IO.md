Loader IO provides load testing.

* Website: https://loader.io/
* Heroku add-on: https://elements.heroku.com/addons/loaderio

## Instructions

* Run `heroku addons:create loaderio` to add
* Run `heroku addons:open loaderio` to open in browser
* Go to target host
  * Add new host
  * Verify via DNS
* Go to Tests
  * Add new test
  * In test settings
    * Add name
    * Select "clients per test"
    * Set ~ 500 clients over 1 minute
    * In advanced settings
      * Set Error % to 1
      * Set timeout to 2 seconds
  * In client requests
    * Method = get
    * Protocol = https
    * Path = '/home' or another page
  * Schedule test