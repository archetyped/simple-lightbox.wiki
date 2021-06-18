## WordPress

* Simple Lightbox only officially supports the [latest version of WordPress][wpd].
* SLB requires the jQuery library officially included with WordPress. If any other version is loaded (manually or by other plugins/themes), SLB may not function properly.  More information on [jQuery support][jq].

## Server Environment

SLB shares the [same recommended server requirements as WordPress][wpr] itself.

### Minimum Requirements

* PHP: 7.2
* MySQL: 5.0

### cURL Support

WordPress may use cURL for some of the built-in functions that SLB uses.  As such:

* cURL must be enabled for PHP.
* cURL must be enabled for **local requests** (this is key).

You may have to contact your web hosting provider to have cURL configured as above.  Based on reports from others, you may have to contact your web hosting provider a few times for your issue to be looked into fully by your host's support staff.

### HTTP Authentication

**Note:** ["Basic" HTTP authentication](https://en.wikipedia.org/wiki/Basic_access_authentication) (e.g. requiring a username/password to access the entire site) can block the loading of files and prevent SLB from functioning properly.

## Theme

Themes must uses the following template tags to be compatible with SLB.  These tags are standard in any professional theme.

* `wp_head()`
* `wp_footer()`
* `the_content()`


[wpd]: https://wordpress.org/download/ "Get latest version of WordPress"
[wpr]: http://wordpress.org/about/requirements/ "WordPress Requirements"
[jq]: jQuery-Support "jQuery Support"