## Installation

In order to get up and running with Project Unity, you need to follow these steps:
- [Set Up your development environment](#prepare-your-development-environment)
  Currently we have instructions for
    - [c9.io](#setup-on-c9.io)
    - [OSX](#setup-on-osx)
- [Clone the github repo to your machine](#github)

### Prepare your Development Environment

#### Setup on c9.io
1. Create a new workspace using the "Custom" template and let c9 create your instance.
2. postgres is already installed in all c9 instances, but you have to configure it:
    1. `sudo sed -i 's/local[ ]*all[ ]*postgres[ ]*peer/local all postgres peer map=basic/' /etc/postgresql/9.3/main/pg_hba.conf`
    2. `sudo sed -i "$ a\basic $USER postgres" /etc/postgresql/9.3/main/pg_ident.conf`
    3. `sudo /etc/init.d/postgresql restart`
    4. Edit config/database.yml to add `template: template0` to the "default: &default" section, to get rid of a character set error

#### Setup on OSX
1. Install [RVM](https://rvm.io/).

  ```shell
  $ gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
  $ curl -L https://get.rvm.io | bash -s stable --auto-dotfiles --autolibs=enable --ruby
  ```
  
  Once the installation is complete you need to load `rvm` for your current session. 

  ```shell
  $ source ~/.rvm/scripts/rvm
  ```

2. Install [Ruby 2.3.0](https://rvm.io/rubies/installing).

  ```shell
  $ rvm install 2.3.0
  ```
  
3. Install [Homebrew](http://brew.sh) if you don't have it already.  

  ```shell
  $ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
  ```
  
  If you do have Homebrew, run `brew update`.

4. Install [postgreSQL](http://www.postgresql.org).
 
  ```shell
  $ brew install postgresql
  ```

5. Create the `postgres` user.

  ```shell
  $ createuser -s postgres
  ```

6. Start postgres: `postgres -D /usr/local/var/postgres` 
**NOTE TO REVIEWERS** This last step starts it manually - perhaps it's better to have it always run on startup?  Can y ou add instructions to do so if desired?

***
### GitHub
To begin with, you should fork the repo under your own username and then create a branch called "develop" from that.
This is your own repo where you will push code you work on (unless you create additional feature branches off of this)
Once your chosen development environment is prepared, you will need to get the repo to your machine as follows:

1. `git clone git@github.com:<yourusername>/project_unify.git`
2. Add an upstream remote to the main Unify repo from the repository directory: 

   `git remote add upstream https://github.com/AgileVentures/project_unify` 

   for when you want to pull in code from there.
3. Switch to the develop branch: 
   `git branch develop`
4. Pull the code down from the remote repo: 
   `git pull origin develop`
5. It is always good practise to ensure you have the latest code from the main repo's develop branch incase your own is not up to date, so:
   `git pull upstream develop`
6. Now install all the gems:
   `bundle install --without production`
7. Set up the database:
    1. `bundle exec rake db:create`
    2. `bundle exec rake db:migrate`
    3. `bundle exec rake db:seed`
8. Make sure all the unit tests are passing:
   `bundle exec rake spec`
9. Make sure all the accpetance tests are passing:
   `bundle exec rake cucumber`
10. Go code!
