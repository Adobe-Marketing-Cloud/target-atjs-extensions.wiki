**Remote Offers** extension for at.js library is used to deliver one or multiple HTML offers hosted on a remote host of same domain using single mbox. It provides a "flicker-free" implementation that loads and injects a remote HTML code hosted on the same domain. Conveniently, this extension can be added to the application using DTM.

**Remote Offers** extension is especially useful for AEM application to retrieve one or many HTML components onto the page with only one mbox call.

##Prerequisites: 
  1. AT.js library
  1. Remote Offers module 

##Integration Instructions:
  1. Use at.js with the auto-created mbox
  1. Add the extension [adobe.target.ext.remoteoffers.js](https://github.com/Adobe-Marketing-Cloud/target-atjs-extensions/tree/master/src/remoteoffers) to your page after _at.js_ OR add the extension to the end of _at.js_ in the Target Tool configuration of DTM.
  1. Initialize with `adobe.target.ext.remoteoffers.init` method by passing arguments as shown below in the Target HTML offer. This will pre-hide all specified elements, make the remote call to retrieve new content,  inject into the element and unhide it. 

``` javascript
adobe.target.ext.remoteoffers.init(
    [
        {
            'url': '/promotion1.html',          //remote offer url (required, must be same domain) 
            'selector': '.menu a',              //CSS selector of element to deliver offer to
            'callbackSuccess': function(){},    //successful callback
            'callbackError':   function(){},    //error handler
            'method': 'replace'                 //method to handle offer injection into DOM: 'append' (default) or 'replace'                   
        },
        {
            'url': '/promotion2.html',
            'selector': '#banner'
        }
    ],
    {debug:true}  //displays Console log messages
    );
```

##Demo 
[Remote Offers Example](http://lab.adobetarget.com/immerse/single-mbox/?swap)

Default content with [no remote offers](http://lab.adobetarget.com/immerse/single-mbox/)