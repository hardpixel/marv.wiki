Marv was designed to make developing WordPress themes and plugins just a little bit easier. It supports tools such as Sass, LESS, CoffeeScript and Sprockets, and helps you organize your project the way you want.

## Quick Start

Install system dependencies:

    $ apt-get install build-essential mysql-server mysql-client libmysqlclient-dev

Install Marv (requires [Ruby](http://www.ruby-lang.org/) and [RubyGems](http://rubygems.org/))

    $ gem install marv

Create your new project:

    $ marv create project-name

Change to your project directory:

    $ cd project-name

Create a Marv development server:

    $ marv server server-name

Link your project to the Marv server:

    $ marv link server-name --folder themes
    $ marv link server-name --folder plugins

Link to an existing WordPress installation:

    $ marv link /var/www/wordpress --folder themes
    $ marv link /var/www/wordpress --folder plugins

Make your project available to all servers (global):

    $ marv link --global --folder themes
    $ marv link --global --folder plugins

Watch for changes and start developing!

    $ marv watch