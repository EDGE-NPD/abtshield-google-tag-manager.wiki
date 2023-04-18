**ABTShield** uses a JavaScript code snippet for integration, making it easy to get started. Code snippet sends a live data feed to our servers, allowing us to monitor your web traffic and identify potential ad fraud activity. 

Integration is available through two methods: manual integration and integration via a Google Tag Manager template. The manual integration involves including a prepared code snippet in your web service's code, while the GTM integration can be done by simply adding the ABTShield template to your GTM account and configuring it with your ABTShield account information.

### Google Tag Manager integration steps

tbd.

### Manual integration steps

Include the code below on each page of your site, preferably in the `<head>` section. You can also add this code with GTM as a `custom HTML` block.

```html
<script type="text/javascript">
_abtshield = [];
_abtshield.push(['create', '<client-id>.<service-id>', {
  timezone: 'Europe/Warsaw'
}]);
_abtshield.push(['send', 'page_view']);
</script>
<script async src="https://cdn.snippet.abtshield.com/static/prod/abtshield-snippet.js"></script>
```

#### Main code snippet for site monitoring with Google Ads segment:

Include the following code on each page of your website, preferably in the `<head>` section or at the beginning of the `<body>` section. 

Before placing the code on your website, make sure to replace the `AW-XXX` string with the proper Google Ads Tag. The Google Ads segment will represent low-value traffic, which should be excluded from the campaign traffic. For instructions on creating a Google Ads Tag, please see: https://support.google.com/google-ads/answer/2476688?hl=en

```html
<script type="text/javascript">
 _abtshield = [];
 _abtshield.push(['create', '<client-id>.<service-id>', {
   timezone: 'Europe/Warsaw'
 }]);
 _abtshield.push(['callback', "uid", function(data) {
   if (data["b"] === 1) {
     gtag('event', 'conversion', {
       'send_to': 'AW-XXX',
       'aw_remarketing_only': true
     });
   }
 }]);
 _abtshield.push(['send', 'page_view']);
</script>
<script async src="https://cdn.snippet.abtshield.com/static/prod/abtshield-snippet.js"></script>
```

> **Note**
> Please note that the code snippet provided above requires the implementation of Google's gtag on your website to populate the Google Ads segment. If gtag has not been implemented on your website, this snippet may not function as intended.
>
> For more information on how to integrate gtag into your website, please refer to the product documentation page at https://support.google.com/google-ads/answer/11994839?hl=pl&visit_id=638174011223124299-151124872&rd=1
