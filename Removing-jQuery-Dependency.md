In order to make this project feasible, we will only support the latest version of all major browsers, which will enable us to use all standardised native methods (and recommend polyfills for browsers that are not standards compliant).

## Important links
- [Issue thread](https://github.com/jackocnr/intl-tel-input/issues/405) for discussion
- [Proof of concept](https://codepen.io/jackocnr/pen/eBbMPY) codepen with just basic features working
- [Converting jQuery to JavaScript](https://github.com/jackocnr/intl-tel-input/wiki/Converting-jQuery-to-JavaScript) - wiki page with notes from creating the proof-of-concept
- [jQuery master source](https://github.com/jquery/jquery/tree/master/src)
- [You Might Not Need jQuery](http://youmightnotneedjquery.com/)
- [jQuery's browser bug workarounds](https://docs.google.com/document/d/1LPaPA30bLUB_publLIMF0RlhdnPx_ePXm7oW02iiT6o/edit#).  
- [jQuery Annotated Source](http://robflaherty.github.io/jquery-annotated-source/) (v1.6)
- [Microsoft drop support for IE8, 9 and 10](https://www.microsoft.com/en-us/WindowsForBusiness/End-of-IE-support)
  - So we should not worry about these as they are now obsolete

## To do
- [x] Convert markup generation to pure JS (`_generateMarkup` and `_appendListItems`)
- [x] Convert event handling to pure JS (`_initListeners`, `_bindDropdownListeners`, and their counterparts)
- [x] Convert instance props to pure JS node objects (`this.telInput`, `this.countryListItems` etc)
- [x] Replace plugin init code with pure JS - see proof-of-concept codepen
- [ ] Replace `utilsScript` option with `fetchUtils` - see notes below (also convert deferred objects)
- [ ] Remove jQuery from page and do some cross browser testing
- [ ] Update readme and do a major release

## Ideas
Note: Line numbers are from src/js/intlTelInput.js (probably out of date now)  

### Deferred objects/promises
- `new $.Deferred()` on line 100  
- `return $.when.apply(null, deferreds);` on line 1216  

Should be replaced by ES6 Promises (if available - so if you want this functionality you have to add the polyfill).


## Notes

### Different ways of loading utils.js

Current implementation:

- If intlTelInput.js is loaded at page load time (meaning we can keep track of the window.load event), you can use the `utilsScript` option when initialising the plugin (waits for window.load)
- If intlTelInput.js is lazy loaded (so it cannot keep track of the window.load event) you can use the static method `loadUtils` when ever you want (incl. before or after initialising the plugin)

With BOTH options, if you specify a `utilsScript` option, then it will create a `Deferred` object which will only resolve when utils.js has finished loading - currently this works because our script loading code calls `$(".intl-tel-input input").intlTelInput("handleUtils");` when it's done. Another result of this call is that every instance of the plugin will be updated when utils.js loads, so we will update the placeholder, and we will format the number (if `formatOnInit` is true).

Proposed implementation:

Without jQuery, it doesn't make sense to impose our own Ajax technique (and hence the required dependencies/polyfills of that choice), so I think we should open this up to the developer in a similar fashion to the `geoIpLookup` option. So instead of the current `utilsScript` option, we will support a `fetchUtils` option which takes a function that fetches the utils script however they like, and when it's finished they simply have to invoke the provided callback (again, similar to the `geoIpLookup` option).

We can provide the following functionality around this: first check if `window.intlTelInputUtils` already exists (in which case skip the request), only trigger the request on `window.load` (to save blocking the rest of the page), set a global `startedLoadingUtilsScript` (to make sure we only start the request once), and only resolve the plugin's initialisation promise when the request has finished (so they know when the plugin has completely finished initialising).

Also for those that want to lazy-load the plugin script (so we don't have access to the `window.load` event) we should provide a `fetchUtilsImmediately` option to fetch the utils script immediately (replicating the current `loadUtils` method behaviour).