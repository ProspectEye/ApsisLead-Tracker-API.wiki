ProspectEye Tracker API
=======================

**You need an active ProspectEye account to be able to use the API**

This is a documentation for ProspectEye Tracker API and it's functions. This documentation is intended for web-developers and the main purpose is to explain how our tracker can be called from your site through javascript to be able to track dynamic webpages.

Add the script to your footer
--------------------
First of all, you need to include our tracker script on your site in order to load our API.

```
<script type="text/javascript">
  var psSite = "YOUR_SITE_ID"; var psDynamicSite = true;
  var peJsHost = (("https:" == document.location.protocol) ? "https://" : "http://");
  document.write(unescape("%3Cscript src='" + peJsHost + "tr.prospecteye.com/track.js' type='text/javascript'%3E%3C/script%3E"));
</script>
```

### Explanation

`var psSite = "YOUR_SITE_CODE"; var psDynamicSite = true;`

Make sure you replace `YOUR_SITE_CODE` in `psSite` with your own site code or your pageviews won't be tracked. If you have a dynamically generated webpage and you want to trigger pageviews yourself, just set `psDynamicSite = true` and we won't trigger a pageview on DOMReady/pageload.

`var peJsHost = (("https:" == document.location.protocol) ? "https://" : "http://");`

This code makes sure you **don't** get any javascript warnings based on http/https mismatch.

`document.write(unescape("%3Cscript src='" + peJsHost + "tr.prospecteye.com/track.js' type='text/javascript'%3E%3C/script%3E"));`

This code adds track.js to your site and enables you to call our API.

### Asynchronous implementation

```
<script type="text/javascript">
    var psSite = "YOUR_SITE_CODE"; var psDynamicSite = true;
    (function() {
        var pe = document.createElement('script'); pe.type = 'text/javascript'; pe.async = true;
    	pe.src = ('https:' == document.location.protocol ? 'https://' : 'http://') + "tr.prospecteye.com/track.js";
        var s = document.getElementsByTagName('script')[0]; s.parentNode.insertBefore(pe, s)
    })();
</script>
```

Automatic form tracking
--------------------
ProspectEye can automatically track all emails written in any form on your website. To enable this contact your salesperson @ ProspectEye.

In order to get a better overview of what forms your visitors use you can assign each form a name that will show up in ProspectEye. For this to work you need to make sure all `<input>` fields where the user types in their email address is of the type `email`. In most cases input fields are of the type `text`, and you need to make sure you changed this to `email` on all intended fields for us to be able to track the form correctly.

To give the form at name, just add the attribute `data-formname`, or for example `data-formname="pricelist"`.

A correct input field for the users email could look like this.

```
<input type="email" name="email" data-formname="login"/>
```

You can keep whatever other attributes you need in the tag - `class`, other `data-attributes` and whatever else you need. The most important is that the type is `email` and that the `data-formname` attribute is set.

Dynamic tracking API
====================

### Function
`ProspectEye.callTracker(jsonSettings, nAppendType, bShouldAppend, callback)`

### Parameters
`Param: jsonSettings = {}`

Optional settings:

```
{
  'url': 'Page Url',        //example http://www.prospecteye.com/index.php
  'pagename': 'Page Title', //example ProspectEye Mainpage
  'referer': 'Referer Url', //example http://www.google.se/q=prospecteye%20ab
  'cookie': true|false,     //example Should the tracker set a cookie or not
  'pedata': {
    'type': 'F',
    'email': 'info@prospecteye.com',
    'form_name': 'Newsletter'
  }
}
```

`Param: nAppendType = ProspectEye.kPEAppendScript|ProspectEye.kPEAppendFrame`

`ProspectEye.kPEAppendScript` - This alternative appends the tracker as a script-call

`ProspectEye.kPEAppendFrame` - This alternative appends the tracker as a 1x1-pixel IFrame

`Param: bShouldAppend = true|false`

`true` - The tracker is appended and called automatically

`false` - The tracker is returned as a script-object or a iframe-object for you to append by yourself

`Param: callback = function, Called when tracker has recieved data`

### PEData
PEData is optional and can be sent with the tracker-call. PEData is user-based information that is picked up from
forms on your website.

Types:

 - 'F' Forms

Example 1: You have a form that lets your users subscribe to a newsletter. In order to send this information to the
tracker you extend the `jsonSettings` with the value `pedata`

```
{
  url: 'Page Url',
  ...
  pedata: {
    type: 'F',
    email: 'info@prospecteye.com',
    form_name: 'Newsletter'
  }
}
```

`type` and `form_name` are standard fields and you can assign almost any key-pair of string-data. In this example
we add the data `email: 'info@prospecteye.com'

Example 2: You have a login on your webpage and want to send this information to be able to exclude login-customers

```
{
  url: 'Page Url',
  ...
  pedata: {
    type: 'F',
    username: 'info@prospecteye.com',
    form_name: 'Login'
  }
}
```

API Call Examples
--------------------

Standard:

`ProspectEye.callTracker({}, ProspectEye.kPEAppendScript, true);`

Custom:

```
ProspectEye.callTracker({
  'url': 'http://www.prospecteye.com/index.php',
  'pagename': 'ProspectEye Mainpage'
}, ProspectEye.kPEAppendScript, true);
```

Custom (with formdata):

```
ProspectEye.callTracker({
  'url': 'http://www.prospecteye.com/index.php',
  'pagename': 'ProspectEye Mainpage',
  'pedata': {
    'type': 'F',
    'email': 'info@prospecteye.com',
    'form_name': 'Newsletter'
  }
}, ProspectEye.kPEAppendScript, true);
```

Custom (Append by yourself):

```
var tracker = ProspectEye.callTracker({
  'url': 'http://www.prospecteye.com/index.php',
  'pagename': 'ProspectEye Mainpage',
  'pedata': {
    'type': 'F',
    'email': 'info@prospecteye.com',
    'form_name': 'Newsletter'
  }
}, ProspectEye.kPEAppendScript, false);

document.getElementsByTagName("head")[0].appendChild(tracker);
```

### Further examples
We have written two more extensive examples on how to track forms and single page applications. See [WORKING WITH THE PROSPECTEYE DYNAMIC TRACKING API](https://github.com/ProspectEye/ProspectEye-Tracker-API/wiki/Working-with-the-ProspectEye-dynamic-tracking-API) for the examples.