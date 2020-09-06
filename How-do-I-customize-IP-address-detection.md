# How do I customize IP address detection?

When detecting the remote IP address, Rapid Cache uses the following lookup order, where each source is an array key in the [`$_SERVER` superglobal](http://php.net/manual/en/reserved.variables.server.php). We use the first public IPv4 or IPv6 address found in these headers, starting from the top and working down.

```text
'HTTP_CF_CONNECTING_IP',
'HTTP_CLIENT_IP',
'HTTP_X_FORWARDED_FOR',
'HTTP_X_FORWARDED',
'HTTP_X_CLUSTER_CLIENT_IP',
'HTTP_FORWARDED_FOR',
'HTTP_FORWARDED',
'HTTP_VIA',
'REMOTE_ADDR',
```

To modify the list of sources, you can add this filter to your theme or plugin:

```php
<?php
if( isset($GLOBALS['rapid_cache__advanced_cache'] ) ) {

$ac = $GLOBALS['rapid_cache__advanced_cache'];
$ac->add_filter('rapid_cache\\share::current_ip_sources', function($sources)
{
    // A source is an array key in the `$_SERVER` superglobal.
    return array(
     'HTTP_CF_CONNECTING_IP',
     'HTTP_CLIENT_IP',
     'HTTP_X_FORWARDED_FOR',
     'HTTP_X_FORWARDED',
     'HTTP_X_CLUSTER_CLIENT_IP',
     'HTTP_FORWARDED_FOR',
     'HTTP_FORWARDED',
     'HTTP_VIA',
     'REMOTE_ADDR',
    );
});

}

```