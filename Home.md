_You need to be a little comfortable with your console._

## Application is built on

- Ruby 2.3.0p0
- Rails 4.2.6

## How to setup application locally?

#### - Prerequisites
  - Setup version control for Ruby installation
    - Install Ruby
  - Setup Rails dependencies
    - install Bundler
  - Setup Mongodb
  - Clone iCare repo
  - Application specific setup
    - rename secrets files
    - install gems
    - generate data
  - :tada: Start server :tada:


---------------------

### [Setup version control for Ruby installation](https://www.ruby-lang.org/en/documentation/installation/#managers)

  - Above link has instructions to help you install Ruby manager specific to your system.
    - Manager will help install Ruby version specific to this application.
    - Using your Ruby manager install __Ruby 2.3.0p0__
    - `ruby -v` should output `ruby 2.3.0p0`. If not, please review the documentation provided through the link above.

### Setup Rails dependencies

  - Now that you have the correct Ruby version. We need to install Bundler.
  - In your console run `gem install Bundler`
  - After installation, confirm by running `bundler -v` and you should see similar output `Bundler version 1.11.2`

### [Setup Mongodb](https://docs.mongodb.com/manual/installation/#tutorials)

  - This application uses Mongodb, a NoSQL database.
  - Click the above link to follow tutorials on how to install Mongodb on your machine.
  - Test it by running `mongo` in your console and it should take your into the database console. Type `exit` to leave mongodb console.

### Clone Application repo

  -  Now we will clone our repository to a location of your preference.
  - `git clone https://github.com/joepuli/icare.git`
  - `cd icare`
  
### Application specific setup

  - Run the following commands:
    - `mv config/secrets.yml.sample config/secrets.yml`
    - `bundle exec bundle install`
    - `bundle exec rake db:seed`

### Start application server

  - `rails server`
  - Fire up your favorite browser and visit http://localhost:3000

:fireworks: :fireworks: :fireworks: :fireworks: :fireworks: :fireworks: :fireworks: :fireworks: :fireworks: :fireworks: :fireworks: :fireworks: 
# Happy browsing!
  