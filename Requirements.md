## WordPress

* Simple Lightbox only officially supports the latest version of [WordPress][wp]
* SLB requires the jQuery library officially included with WordPress. If any other version is loaded (manually or by other plugins/themes), SLB may not function properly.  More information on [jQuery support][jq].

## Server Environment

SLB shares the [same server requirements as WordPress][wpr] itself.

### cURL Support

WordPress may use cURL for some of the built-in functions that SLB uses.  As such:

* cURL must be enabled for PHP
* cURL must be enabled for local requests

You may have to contact your web hosting provider to have cURL configured as above.  Based on reports from others, you may have to contact your web hosting provider a few times for your issue to be looked into more fully.

## Theme

Themes must uses the following template tags to be compatible with SLB.  These tags are standard in any professional theme.

* `wp_head()`
* `wp_footer()`
* `the_content()`


[wp]: http://wordpress.org/ "WordPress"
[wpr]: http://wordpress.org/about/requirements/ "WordPress Requirements"
[jq]: jQuery-Support "jQuery Support"