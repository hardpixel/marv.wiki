Marv was designed to make developing WordPress themes and plugins just a little bit easier. It supports tools such as Sass, LESS, CoffeeScript and Sprockets, and helps you organize your project the way you want to - instead of the flat structure required by WordPress.

## Quick Start

Install system dependencies:

    $ apt-get install build-essential mysql-server mysql-client libmysqlclient-dev

Install Marv (requires [Ruby](http://www.ruby-lang.org/) and [RubyGems](http://rubygems.org/))

    $ gem install marv

Create your new project:

    $ marv create your_project_name

Change to your project directory:

    $ cd your_project

Link to your WordPress installation themes folder:

    $ marv link --path /var/www/wordpress --folder themes

Link to your WordPress installation plugins folder:

    $ marv link --path /var/www/wordpress --folder plugins

Watch for changes and start developing!

    $ marv watch