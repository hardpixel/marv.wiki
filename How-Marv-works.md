Running marv create generates a skeleton project for developing your theme. All of your development work takes place in the source directory of that project.

When you run marv watch, marv build, or marv package the underlying process is the same - Marv compiles the source directory into a working theme. As we explain how Marv works, we’ll be referring to the final_theme directory, which represents the "compiled" theme.

The source directory is made up of 4 sections: Assets, Templates, Functions and Includes.

## Server

Marv server creates a directory in you home folder under './marv/servers'. Inside that directory is stored every new server that is created with the 'marv server your_theme_name -c' command, which carries a new Wordpress installation without the use of the apache server of your system(if any). Despite that it requires the use of a MySQL database.

## Assets

Assets are your JavaScript, CSS, and image files. You may use CoffeeScript, Sass, LESS, and Sprockets. If you want to stick with plain CSS and JavaScript, you can do that as well.

Assets fall into 3 categories: Stylesheets, JavaScript, and Images.


### Stylesheets

Stylesheets in Marv use Sass or LESS, languages that make stylesheet development quicker and easier. By default, Marv generates source/assets/stylesheets/style.scss.

Marv supports both the Sass (.sass) and SCSS (.scss) syntax - just change the extension to style.sass if you prefer Sass syntax.

Or, if you prefer LESS to Sass, just name your stylesheet file style.less, and the LESS processor will take over.

In addition, Marv supports Compass and Blueprint mixins for Sass.

By default, the only stylesheet included with your theme is the main stylesheet (style.css), which is located at source/assets/stylesheets/style.scss.

Sass supports importing of partial stylesheets. Marv allows as many partials you want for breaking up your CSS into an organized structure.

For example, assume the following files exist:

	source/assets/stylesheets/_pages.scss
	source/assets/stylesheets/_reset.scss
	source/assets/stylesheets/style.scss

Simply edit your source/assets/stylesheets/style.scss file to include these partials:

	@import "reset";
	@import "pages";

	body { color: #333; }
	…

style.scss will be processed and the result output to final_theme/style.css.

### JavaScript

JavaScript in Marv harnesses the power of CoffeeScript and Sprockets. The master JavaScript file for your project is source/assets/javascripts/theme.js. In theme.js, you can include any other JavaScript or CoffeeScript files you'll need in your final theme.

For example, with these files:

	source/assets/javascripts/slider.js
	source/assets/javascripts/tags.coffee
	source/assets/javascripts/theme.js

Including other files is as easy as

(in source/assets/javascripts/theme.js)

	//= require 'slider'
	//= require 'tags'

	$('#more .javascript .here').show();
	...

theme.js will be processed and output to your_theme/javascripts/theme.js

Marv also processes an admin JavaScript file, for scripts to be used only in the WordPress admin.

	source/assets/javascripts/admin.js

This is processed the same way as theme.js, but is output to

	your_theme/javascripts/admin.js

Read more about [CoffeeScript](http://coffeescript.org/) and [Sprockets](https://github.com/sstephenson/sprockets).

### Additional Assets

Additional assets in Marv are implemented very easily, just by editing the 'config.rb' file in the source directory of your project's folder. By removing the hashtag(#) from this line, 

    # config[:additional_assets] = [['custom.js'], ['stylesheets', 'custom.css'], ['includes', 'javascripts', 'includes.js']]

you can import for example 'custom.css' in the stylesheets folder and 'include.js' in both includes and javascripts folders. You can add as many directories you'd like.

### Images

Images in Marv are kept in source/assets/images/

Everything in the images folder will be copied unchanged to final_theme/images/

The only exception to this rule is your screenshot file - named screenshot.png, screenshot.jpg, screenshot.jpeg, or screenshot.gif. This file will be copied directly to the root of your theme.

To clarify with an example - the following images folder setup:

	source/assets/images/photo.jpg
	source/assets/images/screenshot.png
	source/assets/images/animals/wild/lion.jpg
	source/assets/images/food/hamburger.png

would translate to the following:

	final_theme/images/photo.jpg
	final_theme/images/animals/wild/lion.jpg
	final_theme/images/food/hamburger.png
        // screenshot goes in the root
	final_theme/screenshot.png


## Templates

The templates directory is simply a way to organize your template files. In a normal theme, all templates would go in the root directory. With Marv, you can organize your templates however you prefer, and they’ll be moved to the root when the theme is built.

For example, the following set up:

	source/templates/index.php
	source/templates/pages/my_template.php
	source/templates/this/is/getting/really_deep.php

will translate to this in your theme:

	final_theme/index.php
	final_theme/my_template.php
	final_theme/really_deep.php

Marv gives you some default folders that we think make sense, but there’s no specific structure required.


## Functions

Marv copies source/functions/functions.php as-is into final_theme/functions.php and the other files from source/functions/ are copied into final_theme/functions/.

To clarify with an example:

	source/functions/functions.php
	source/functions/theme_library.php

becomes

	final_theme/functions.php
	final_theme/functions/theme_library.php


## Includes

If you have any libraries you want to include with your project, you can put them into source/includes/ and they will be copied over directly into final_theme/includes/.

To clarify with an example:

	source/includes/options.php
	source/includes/theme_library.php
	source/includes/javascripts/external.js

becomes

	final_theme/includes/options.php
	final_theme/includes/theme_library.php
	final_theme/includes/javascripts/external.js


## Extras

Marv simply copies the contents of source/extras as-is into final_theme/.

If you have any extras or folders you want to include with your project, you can put them into source and they will be copied over directly into final_theme/.

To clarify with an example:

	source/options.php
	source/theme_library.php
	source/javascripts/external.js
    source/my_folder

becomes

	final_theme/options.php
	final_theme/theme_library.php
	final_theme/javascripts/external.js
    final_theme/my_folder

## Global Plugins - Themes

Plugins are linked in plugins folder

    ./marv/servers/server_name/wp-content/plugins

Themes are linked in themes folder

    ./marv/servers/server_name/wp-content/themes