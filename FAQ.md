####Will this Plugin work on my WordPress.com website?
Sorry, this plugin is available for use only on self-hosted (WordPress.org) websites.


####My Sidebar Options are gone. Help!

In version 3.0 the sidebar options were removed to streamline the plugin.

####Does Simple Custom CSS support using double quotes (")?

Yes! And you no longer need to click a checkbox to make it happen.

####Why isn't my Custom CSS showing up?

There are several reasons this could be happening:

***Your CSS is targeting the wrong selector.***

***Your CSS selectors aren't specific enough.***

For instance, you may have:

	a {
		color: #f00;
	}

When you need:

	#content a {
		color: #f00;
	}

The specificity you need depends upon the CSS rules you are attempting to override.

***Your CSS isn't valid.***

Please check your CSS at the [W3C CSS Validation Service](http://jigsaw.w3.org/css-validator/#validate_by_input+with_options" "W3C CSS Validation Service").

####How do I use this with my SSL enabled website? 

First off, *Do not edit this plugin's styles!* When you update the plugin to a new version, your changes will be lost.

In your _theme_ files (or if you're using a customized personal plugin) add the following code:

```
function sccss_ssl_styles() {
 wp_deregister_style( 'sccss_style' );
 wp_dequeue_style( 'sccss_style' );
 wp_register_style( 'sccss_style', 'https://yourdomain.dom/?sccss=1' );
 wp_enqueue_style( 'sccss_style' );
}
add_action( 'wp_enqueue_scripts', 'sccss_ssl_styles', 99 );
```

