Rapid Cache automatically disables the Akismet Comment Nonce using [the `akismet_comment_nonce` filter](https://github.com/wp-plugins/akismet/blob/3.1.5/class.akismet.php#L32) provided by Akismet, which improves compatibility between Akismet and the page caching functionality provided by Rapid Cache. This ensures that pages do not contain time-sensitive `nonce` values that should not be cached.

If you would like to prevent Rapid Cache from disabling the Akismet comment nonce, you can use an [MU-Plugin](http://codex.wordpress.org/Must_Use_Plugins). Please note, however, that Rapid Cache _will never_ cache a page that contains a `akismet_comment_nonce` value, so by preventing Rapid Cache from disabling the Akismet comment nonce, you may discover that many pages on your site are no longer being cached.

Create this file and directory: `wp-content/mu-plugins/rc-prevent-akismet-nonce-disable.php`:

```php
<?php
/*
Plugin Name: Prevent Rapid Cache from Disabling Akismet Comment Nonce
Description: Prevents Rapid Cache from automatically disabling the Akismet comment nonce
Author: MegaOptim
Version: 1.0
Author URI: https://megaoptim.com
*/

add_filter('rapid_cache_disable_akismet_comment_nonce', '__return_false');
```