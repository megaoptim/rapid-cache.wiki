If you are running the [Nginx Web Server](http://nginx.org), Rapid Cache will show a message inside the plugin options indicating that you must [update your Nginx configuration manually](https://github.com/megaoptim/rapid-cache/wiki/Recommended-Nginx-Configuration-for-Rapid-Cache), as modifying your Nginx server configuration is not something that Rapid Cache is allowed to do:

![Rapid Cache NGINX Notice](https://raw.githubusercontent.com/megaoptim/rapid-cache-kb/master/images/questions/12-1.png)

If you've already updated your server with the [recommended Nginx configuration](https://github.com/megaoptim/rapid-cache/wiki/Recommended-Nginx-Configuration-for-Rapid-Cache), then you're all set and you can safely ignore the notice. If you want to get rid of the notice completely, you can create a small [MU-Plugin](http://codex.wordpress.org/Must_Use_Plugins) to disable the message.

Create this file and directory: `wp-content/mu-plugins/cc-disable-nginx-htaccess-notice.php`:

```php
<?php
/*
Plugin Name: Disable Rapid Cache Nginx htaccess notice
Description: Disables the Nginx htaccess notice on the Dashboard
Author: MegaOptim
Version: 1.0
Author URI: https://megaoptim.com/rapid-cache
*/

add_filter('rapid_cache_wp_htaccess_nginx_notice', '__rapid_cache_wp_htaccess_nginx_notice', 10, 0);

function __rapid_cache_wp_htaccess_nginx_notice() {
	return TRUE; // Yes, disable the Nginx htaccess notice
}

```