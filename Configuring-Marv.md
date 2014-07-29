Marv requires config.rb to be present at the root of your theme. config.rb can be used to change Compass configuration as well as enable LiveReload.

Marv also looks for a config file located in at ~/.watch/config.rb. Any global configuration you want to apply to all Marv projects can go here. The config.rb of individual projects will take priority over your global settings.

Below is a list of the configuration options.

**live_reload**

Set to true to use [LiveReload](https://github.com/mockko/livereload) with Marv (optional)

    config[:live_reload] = true 


**compress_js**

Set to true to minify Javascript files with Marv (optional)

    config[:compress_js] = true

**compass**

Control line comments and output style

    Compass.configuration do |compass|
	    compass.line_comments = false
	    compass.output_style = :expanded
    end

**require**

You can also include additional Compass frameworks by requiring them:

    require 'bourbon'
    require 'neat'