Marv comes with a handful of commands that help make theme development easy.


## Create

	$ marv create your_theme_name

Creates the your_theme directory if it doesn't exist, and sets up a new Marv project in that directory.

A new Marv project contains directories for your assets, templates, functions and includes. Marv also generates a few standard WordPress templates and adds some example Sass / CSS.

See [how Marv works](https://github.com/hardpixel/marv/wiki/How-Marv-works) for a detailed explanation of how a Marv project is structured.


## Link

**Must be run from within a Marv project**

It creates a symbolic link for your project in a [Marv Server](http://github.com/hardpixel/marv/wiki/Marv-Commands#server) or a local WordPress installation.

###Themes

To link a theme in a Marv server

	$ marv link your_server --folder themes

Creates a symbolic link from `/home/user/.marv/your_server/wp-content/themes/your_theme` to the hidden Marv build directory `.watch/build`. After running marv link, any changes you make while running marv watch will be reflected on your Marv server.

To make a theme available for all your servers created with Marv

	$ marv link --global --folder themes

Creates a global symbolic link from `/home/user/.marv/themes/your_theme` to the hidden Marv build directory `.watch/build`.

To link a theme in a local Wordpress installation

	$ marv link --path /var/www/wordpress --folder themes

Creates a symbolic link from `/var/www/wordpress/wp-content/themes/your_theme` to the hidden Marv build directory `.watch/build`. After running marv link, any changes you make while running marv watch will be reflected in your WordPress installation.

###Plugins

To link a plugin in a Marv server

	$ marv link your_server --folder plugins

Creates a symbolic link from `/home/user/.marv/your_server/wp-content/plugins/your_plugin` to the hidden Marv build directory `.watch/build`. After running marv link, any changes you make while running marv watch will be reflected on your Marv server.

To make a plugin available for all your servers created with Marv

	$ marv link --global --folder plugins

Creates a global symbolic link from `/home/user/.marv/plugins/your_plugin` to the hidden Marv build directory `.watch/build`.

To link a plugin in a local Wordpress installation

	$ marv link --path /var/www/wordpress --folder plugins

Creates a symbolic link from `/var/www/wordpress/wp-content/plugins/your_plugin` to the hidden Marv build directory `.watch/build`. After running marv link, any changes you make while running marv watch will be reflected in your WordPress installation.


## Watch

	$ marv watch

**Must be run from within a Marv project**

Watches the source directory in your project for changes and compiles those changes in the Marv build directory `.watch/build`, which should be linked to your Marv server or WordPress installation after running marv link.

Marv watch is where the magic happens - you need to leave marv watch running while working on your project.

For a more detailed explanation of what happens during marv watch, check out [how Marv works](https://github.com/hardpixel/marv/wiki/How-Marv-works).


## Build

	$ marv build

**Must be run from within a Marv project**

Compiles your project from the source directory into the build directory. If you want to build somewhere other than build, you can specify the directory by running

	$ marv build your_build_directory

Marv build is useful if you want to review Marv's output before releasing your project.


## Package

	$ marv package

**Must be run from within a Marv project**

Compiles your project and zips it to `package/your_project_name.zip`. To name the zip file, run 

	$ marv package your_package_name

and the project will be compiled to `package/your_package_name.zip`.


## Server

	$ marv server your_server_name

Creates a new Marv server in `/home/user/.marv/servers/your_server`. It requires your MySQL username, password, host and port in order to create a new database for the Wordpress installation.

You can use the commands below to control the servers created with Marv. 

	$ marv server your_server --start

Starts your Marv server and provides a link to open in your browser.

	$ marv server your_server --stop

Stops your running Marv server.

	$ marv server your_server --restart

Restarts your running Marv server.

	$ marv server your_server --remove

Removes your Marv server files and database.

	$ marv server --remove --all

Removes all Marv servers files and databases.