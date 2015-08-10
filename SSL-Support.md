First off, ***do not edit this plugin's styles!*** When you update the plugin to a new version, your changes will be lost.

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