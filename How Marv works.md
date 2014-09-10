Running marv create generates a skeleton project for developing your project. All of your development work takes place in the source directory of that project.

When you run `marv watch`, `marv build`, or `marv package` the underlying process is the same - Marv compiles the source directory into a working project. As we explain in how Marv works, we’ll be referring to the `final_project` directory, which represents the "compiled" project.

The source directory is made up of 4 sections: Assets, Templates, Functions and Includes.


## Assets

Assets are your JavaScript, CSS, and image files. You may use CoffeeScript, Sass, LESS, and Sprockets. If you want to stick with plain CSS and JavaScript, you can do that as well.

Assets fall into 3 categories: Stylesheets, JavaScript, and Images.


### Stylesheets

Stylesheets in Marv use Sass or LESS, languages that make stylesheet development quicker and easier. By default, Marv generates source/assets/stylesheets/style.scss.

Marv supports both the Sass (.sass) and SCSS (.scss) syntax - just change the extension to style.sass if you prefer Sass syntax.

Or, if you prefer LESS to Sass, just name your stylesheet file style.less, and the LESS processor will take over.

By default, the only stylesheet included with your theme is the main stylesheet style.css, which is located at source/assets/stylesheets/style.scss.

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

style.scss will be processed and the result output to `final_project/style.css`.

### JavaScript

JavaScript in Marv harnesses the power of CoffeeScript and Sprockets. The master JavaScript file for your project is `source/assets/javascripts/theme.js` for themes. In theme.js, you can include any other JavaScript or CoffeeScript files you'll need in your final theme.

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

theme.js will be processed and output to `your_theme/javascripts/theme.js`

Marv also processes an admin JavaScript file, for scripts to be used only in the WordPress admin.

	source/assets/javascripts/admin.js

This is processed the same way as theme.js, but is output to

	your_theme/javascripts/admin.js

Read more about [CoffeeScript](http://coffeescript.org/) and [Sprockets](https://github.com/sstephenson/sprockets).

### Additional Assets

Additional assets in Marv are implemented very easily, just by editing the `config.rb` file in the source directory of your project folder. By removing the hashtag(#) from this line,

	# config[:additional_assets] = [['custom.js'], ['stylesheets', 'custom.css'], ['includes', 'javascripts', 'includes.js']]

you can compile for example `custom.js` in the root folder, `custom.css` in the stylesheets folder and `includes.js` in the includes/javascripts folder. You can add as many directories you like.

### Images

Images in Marv are kept in `source/assets/images/`

Everything in the images folder will be copied unchanged to `final_project/images/`

The only exception to this rule is your screenshot file - named screenshot.png, screenshot.jpg, screenshot.jpeg, or screenshot.gif. This file will be copied directly to the root of your project.

To clarify with an example - the following images folder setup:

	source/assets/images/photo.jpg
	source/assets/images/screenshot.png
	source/assets/images/animals/wild/lion.jpg
	source/assets/images/food/hamburger.png

would translate to the following:

	final_project/images/photo.jpg
	final_project/images/animals/wild/lion.jpg
	final_project/images/food/hamburger.png
	// screenshot goes in the root
	final_project/screenshot.png


## Templates

The templates directory is simply a way to organize your template files. In a normal theme, all templates would go in the root directory. With Marv, you can organize your templates however you prefer, and they’ll be moved to the root when the theme is built.

For example, the following set up:

	source/templates/index.php
	source/templates/pages/my_template.php
	source/templates/this/is/getting/really_deep.php

will translate to this in your theme:

	final_project/index.php
	final_project/my_template.php
	final_project/really_deep.php

Marv gives you some default folders that we think make sense, but there’s no specific structure required.


## Functions

Marv copies source/functions/functions.php as-is into final_project/functions.php and the other files from source/functions/ are copied into final_project/functions/.

To clarify with an example:

	source/functions/functions.php
	source/functions/theme_library.php

becomes

	final_project/functions.php
	final_project/functions/theme_library.php


## Includes

If you have any libraries you want to include with your project, you can put them into source/includes/ and they will be copied over directly into final_project/includes/.

To clarify with an example:

	source/includes/options.php
	source/includes/theme_library.php
	source/includes/javascripts/external.js

becomes

	final_project/includes/options.php
	final_project/includes/theme_library.php
	final_project/includes/javascripts/external.js


## Extras


If you have extra folders you want to include with your project, you can put them into source folder and they will be copied over directly into final_project/.

To clarify with an example:

	source/my_folder
	source/my_other_folder

becomes

	final_project/my_folder
	final_project/my_other_folder


## Server

Marv server creates a directory in you home folder under `/home/user/.marv/servers`. Inside that directory is stored every new server that is created with the `marv server your_server_name` command, which carries a new Wordpress installation without the use of the Apache2 server of your system (if any). Despite that it requires the use of a MySQL database.


## Global Projects

When you make a project global using marv link, it will be available on all servers created with Marv.

Plugins are linked in plugins folder

	/home/user/.marv/plugins

Themes are linked in themes folder

	/home/user/.marv/themes