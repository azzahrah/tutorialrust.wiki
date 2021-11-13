[Alamat Sumber](https://stackoverflow.com/questions/35137821/laravel-site-not-using-ajax-in-external-javascript-file)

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

Alternative lain

```
<script>
    window.Laravel.get_survey_details_url = "{{ url('/admin/dashboard/get-survey-details') }}";
</script>
```

Kemudian gunakan

```
$.ajax({ 
    url: window.Laravel.get_survey_details_url, 
    method:"GET", 
    data:"", 
    success:function(data) { 
        //console.log(data); 
        var res = data.split('~~'); 
        var dataarr = JSON.parse(res[0]); 
        var dataarr2 = JSON.parse(res[1]); 
        var dataarr4 = JSON.parse(res[3]); 
        //console.log(dataarr); 
    } 
});

```

```
https://www.edureka.co/community/66700/how-load-blade-php-content-into-view-via-ajax-jquery-laravel
```