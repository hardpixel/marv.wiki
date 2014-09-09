Marv comes with a handful of commands that help make theme development easy.


## Create

	$ marv create your_theme_name

Creates the your_theme directory if it doesn't exist, and sets up a new Marv project in that directory.

A new Marv project contains directories for your assets, templates, functions and includes. Marv also generates a few standard WordPress templates and adds some example Sass / CSS.

See [how Marv works](https://github.com/hardpixel/marv/wiki/How-Marv-works) for a detailed explanation of how a Marv project is structured.

## Server

	$ marv server your_server_name -c

Can be run from any directory.

Creates a new Marv server in your home folder under ./marv/server/your_server_name. It requires your MySQL username, password and host to create a new database for the Wordpress installation. Also it downloads the latest  Wordpress version and installs it into the above directory.

	$ marv server your_server_name

Starts your Marv server and provides a link to open in your browser.

	$ marv server your_server_name -s

Stops your running Marv server

	$ marv server your_server_name -r

Restarts your running Marv server

	$ marv server your_server_name --remove

Removes your Marv server

	$ marv servers --remove

Removes all Marv servers

## Link

	$ marv link your_server_name -f your_theme_name

Must be run from within a Marv project.

Creates a symbolic link from ./marv/servers/your_server_name/wp-content/themes/your_theme_name to the hidden Marv build directory (.watch/build). After running marv link, any changes you make while running marv watch will be reflected in your WordPress installation.

Marv link is just a convenient way to run ln -s .watch/build ./marv/servers/your_server_name/wp-content/themes/your_theme_name

	$ marv link your_theme_name -g -f themes

Creates a global symbolic link from ./marv/servers/all_servers/wp-content/themes/your_theme_name to the hidden Marv build directory (.watch/build).

## Watch

	$ marv watch

Must be run from within a Marv project.

Watches the source directory in your project for changes and compiles those changes in the Marv build directory (.watch/build), which should be linked to your WordPress installation after running marv link.

Marv watch is where the magic happens - you need to leave marv watch running while working on your project.

For a more detailed explanation of what happens during marv watch, check out [how Marv works](https://github.com/hardpixel/marv/wiki/How-Marv-works).


## Build

	$ marv build

Must be run from within a Marv project.

Compiles the theme from the source directory into the build directory. If you want to build somewhere other than build, you can specify the directory by running marv build my_build_directory.

Marv build is useful if you want to review Marv's output before releasing your theme.


## Package

	$ marv package

Must be run from within a Marv project.

Compiles the theme and zips it to package/your_theme_name.zip. To name the zip file, run marv package your_name and the theme will be compiled to package/your_name_name.zip.