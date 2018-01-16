A Content Management System (CMS) written with Ruby on Rails. Although it is a working project, it was not created with the intention of being a production system. Instead this has been my practice project over the years, used for testing new ideas.

* [[Deployment]]

# Development setup

1. Download [Vagrant](https://www.vagrantup.com/)
1. Download [VirtualBox](https://www.virtualbox.org/)
1. `vagrant up` to start a virtual machine
1. `vagrant ssh` to log onto the virtual machine
1. `cd /vagrant` to go to the repository
1. `./bin/test` to run all tests or `./bin/test spec/models/user_spec.rb` to run one test or folder
1. `./bin/run` to spin up a development web server
1. Visit http://cms.test:3000/ to access the site
1. Visit http://cms.test:3000/emails to check development emails (e.g. forgot password emails)
1. Visit http://cms.test:3000/swagger to view API docs
