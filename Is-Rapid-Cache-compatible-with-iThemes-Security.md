Yes, Rapid Cache is compatible with iThemes Security and other WordPress security plugins that are used to protect a WordPress site.

WordPress plugins, such as iThemes Security, may block parts of the WordPress site, including the back-end administration, thus preventing unauthorized visitors from accessing these areas. iThemes Security may also tweak certain features on the Dashboard and/or host file settings for increased security. Rapid Cache causes no conflict with iThemes Security in this regard, and enabling most of the recommended settings in the Lite version of iThemes Security has no reported issues with the caching process.

There are no specific features that need to be configured for Rapid Cache to work with iThemes Security.

### What if iThemes Security constantly warns me when Rapid Cache caches or clears files?

iThemes Security and other WordPress security plugins may log changes to your site files and notify you of these changes. Rapid Cache is a dynamic plugin that quietly caches pages, and depending on your specified configuration(s), it is able to automatically clear, wipe or update the cache on a specified date or upon a triggered event. These automatic changes may be picked up by the security plugin and reported as unsolicited changes. These notifications are false-positives.

This issue can be resolved in iThemes Security by excluding the cache directory from being monitored in the **WP Dashboard → Security → Settings → File Change Detection → Settings** section of iThemes Security.

![iThemes Security: File Change Detection settings](https://raw.githubusercontent.com/megaoptim/rapid-cache-kb/master/images/questions/21-1.png)

In the pop-up window, scroll down to the **Files and Folders List** section. Exclude files or folders by clicking the red minus next to the file or folder name. We suggest whitelisting `wp-content/cache/rapid-cache/`, or you could whitelist the entire cache directory; i.e., `wp-content/cache`.

![iThemes Security: Files and Folders List](https://raw.githubusercontent.com/megaoptim/rapid-cache-kb/master/images/questions/21-2.png)