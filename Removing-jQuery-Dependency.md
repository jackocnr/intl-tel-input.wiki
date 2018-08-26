In order to make this project feasible, we will only support the latest version of all major browsers, which will enable us to use all standardised native methods (and recommend polyfills for browsers that are not standards compliant).

## Important links
- [Issue thread](https://github.com/jackocnr/intl-tel-input/issues/405) for discussion
- [Proof of concept](https://github.com/jackocnr/intl-tel-input/issues/405) codepen with just basic features working
- [jQuery master source](https://github.com/jquery/jquery/tree/master/src)
- [You Might Not Need jQuery](http://youmightnotneedjquery.com/)
- [jQuery's browser bug workarounds](https://docs.google.com/document/d/1LPaPA30bLUB_publLIMF0RlhdnPx_ePXm7oW02iiT6o/edit#).  
- [jQuery Annotated Source](http://robflaherty.github.io/jquery-annotated-source/) (v1.6)
- [Microsoft drop support for IE8, 9 and 10](https://www.microsoft.com/en-us/WindowsForBusiness/End-of-IE-support)
  - So we should not worry about these as they are now obsolete

## To do
Note: Line numbers are from src/js/intlTelInput.js (probably out of date now)  

### Plugin stuff: initialisation, public methods
- `$.fn[pluginName] = function(options) {` on line 1197
- `$.data(this, "plugin_" + pluginName, instance);` on line 1212
- `getNumber: function(format) {` on line 1116

Instead of this we just expose a function that creates a new instance, like [Moment.js](http://momentjs.com/), and pass in the input element to attach it to, along with the initialisation options - see proof-of-concept codepen - link above.

### Selectors/Filters
- ~~`$(window)` on line 49~~  
  - ~~Just use [window.onload](https://developer.mozilla.org/en-US/docs/Web/API/GlobalEventHandlers/onload)~~
- `this.countryList.children(".country")` on line 277  
- `this.selectedFlagInner.parent();` on line 386  

Native solutions
- Find by selector: [querySelectorAll](https://developer.mozilla.org/en-US/docs/Web/API/Element/querySelectorAll) (IE9+)
  - Also works for `.find()`
- Children: [ParentNode.children](https://developer.mozilla.org/en-US/docs/Web/API/ParentNode/children)
- Parent: [Node.parentNode](https://developer.mozilla.org/en-US/docs/Web/API/Node/parentNode)

Research if jQuery provides fixes for browser bugs for these?

### Element manipulation
- Creation: `this.telInput.wrap($("<div>", {` on line 233
  - Use [document.createElement](https://developer.mozilla.org/en-US/docs/Web/API/Document/createElement)
- Insertion: `}).insertBefore(this.telInput);` on line 239
- Removal: `container.before(this.telInput).remove();` on line 1102
- Access/modify properties: `that.telInput.prop("disabled")` on line 391
- Access/modify attributes: - `this.telInput.attr("autocomplete", "off");` on line 223
- Add/remove classes: `$("body").addClass("iti-mobile");` on line 90 
  - Just use [native className property](https://developer.mozilla.org/en-US/docs/Web/API/Element/className), and split on string and loop over if need be (in this case, we can just append " iti-mobile")  
  - TODO: go through instances of class manipulation and see if many could be replaced by simply resetting the className property. Setting "up" or "down" on the arrow is a good example.  

### Event listening (with namespacing) inc .on() and .off()
- `label.on("click" + this.ns, function(e) {` on line 375   
- `that.telInput.one("keypress.plus" + that.ns, function(e) {` on line 534
- `this.telInput.on("blur" + this.ns, function() {` on line 552

### Deferred objects/promises
- `new $.Deferred()` on line 100  
- `return $.when.apply(null, deferreds);` on line 1216  

Should be replaced by ES6 Promises.

### Utilities
Just copy these from jQuery/Underscore source if need be?
- ~~$.inArray~~
  - ~~use [native indexOf](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf) instead~~
- ~~$.extend (shallow extend)~~
  - ~~Use simple for..in loop and Object.hasOwnProperty~~
- ~~$.isNumeric~~
  - ~~Use isNaN and parseInt: https://stackoverflow.com/a/8935649/217866~~
- ~~$.trim~~
  - ~~use [native trim](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/Trim)~~
- $.ajax
  - See proposed solution below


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