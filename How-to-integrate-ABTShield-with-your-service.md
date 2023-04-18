**ABTShield** uses a JavaScript code snippet for integration, making it easy to get started. Code snippet sends a live data feed to our servers, allowing us to monitor your web traffic and identify potential ad fraud activity. 

Integration is available through two methods: manual integration and integration via a Google Tag Manager template. The manual integration involves including a prepared code snippet in your web service's code, while the GTM integration can be done by simply adding the ABTShield template to your GTM account and configuring it with your ABTShield account information.

### Google Tag Manager integration steps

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
