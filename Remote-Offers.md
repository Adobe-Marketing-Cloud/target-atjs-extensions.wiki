**Remote Offers** extension for at.js library is used to deliver one or multiple HTML offers hosted on a remote host of same domain. It provides a "flicker-free" implementation that loads and injects remote HTML code hosted on the same domain.

**Remote Offers** extension is especially useful for AEM applications, where multiple HTML components can be retrieved onto the page with only one `getRemoteOffers()` call.

##Prerequisites: 
  1. AT.js library
  1. Remote Offers module 

##Integration Instructions:
  1. Include **at.js** with the auto-created mbox
  1. Choose an appropriate [at-remote-offers extension distribution](https://github.com/Adobe-Marketing-Cloud/target-atjs-extensions/tree/master/remote-offers/dist) and add it to your page after **at.js** OR add the extension to the end of **at.js** in the Target Tool configuration of DTM.
  1. Initialize with `adobe.target.ext.getRemoteOffers(params)` method by passing parameters as shown in the example below (see [the extension README](https://github.com/Adobe-Marketing-Cloud/target-atjs-extensions/tree/master/remote-offers) for the full list of parameters and additional info).  
This will pre-hide all elements matched by the provided selector, make the remote calls to retrieve new content, apply the offers and finally make them visible.

##Example
``` javascript
adobe.target.ext.getRemoteOffers([
    {
        url: '/promo1.html',
        selector: '#one',
        success: function () {
            console.log('Offer one delivered');
        },
        error: function () {
            console.log('Unable to fetch offer one');
        },
        method: 'replace'
    },
    {
        url: '/promo2.html',
        selector: '.two p'
    }
]);
```

##Notes
* In case an offer was successfully fetched, but the DOM element matching the offer selector is not yet present in the DOM at that time, the extension will attempt to apply the offer later, once any elements are added to the DOM.
