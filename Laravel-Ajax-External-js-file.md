```
By default, external js file don't support blade syntax. So, to send the ajax request from external js file need to do the followings:

create a global variable to ur template.blade.php file as follows:

var SITE_URL = "{{URL::to('/')}}";
then when to send the ajax request do:

$.ajax({ url: SITE_URL + '/route_name' });

Share
Improve this answer
Follow
edited Sep 1 '
```