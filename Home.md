Marv was designed to make developing WordPress themes just a little bit easier. It supports tools such as Sass, LESS, CoffeeScript and Sprockets, and helps you organize your theme the way you want to - instead of the flat structure required by WordPress.

## Quick Start

Install Marv (requires [Ruby](http://www.ruby-lang.org/) and [RubyGems](http://rubygems.org/))

System Dependencies: build-essential, mysql-server, mysql-client, libmysqlclient-dev

    $ gem install marv

Create your new theme project:

    $ marv create your_theme

Change to your project directory:

    $ cd your_theme

Link to your WordPress theme folder:

    $ marv link /wordpress/wp-content/themes/your_theme

Watch for changes and start developing!

    $ marv watch