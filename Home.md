# Welcome to the Inline-LASESI wiki!
## Description


## Setup
The project is build using the [Ruby on Rails](https://rubyonrails.org/) framework. 

Follow these steps to get everything up and running:
* Download Ruby and Ruby on Rails by running `\curl -sSL https://get.rvm.io | bash -s stable --rails
` in the terminal
* Clone this repository by running `git clone https://github.com/Mattens15/Inline-LASESI ` in the terminal (You may have to authenticate before being able to download the contents of this repository)
* Switch to the project's directory by running `cd Inline-LASESI` in the terminal
* Install the gem bundler by running `gem install bundler` in the terminal
* Run the command `bundle install` in the terminal
* You'll need to create the database. To do so run `rake db:create && rake db:migrate` in the terminal
* Launch the server by running the command `rails s`
* In the browser of your choice, visit `http://localhost:3000/`

**Yay! You're all set up!!**