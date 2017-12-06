Loader IO provides load testing.

* Website: https://loader.io/
* Heroku add-on: https://elements.heroku.com/addons/loaderio

## Instructions

1. Run `heroku addons:create loaderio` to add
1. Run `heroku addons:open loaderio` to open in browser
1. Go to target host
    1. Add new host
    1. Verify via DNS
1. Go to Tests
    1. Add new test
    1. In test settings
        1. Add name
        1. Select "clients per test"
        1. Set ~ 500 clients over 1 minute
        1. In advanced settings
            1. Set Error % to 1
            1. Set timeout to 2 seconds
    1. In client requests
        1. Method = get
        1. Protocol = https
        1. Path = '/home' or another page
    1. Schedule test