## Update (Nov 5th 2016)
In order to make this project feasible, I've decided the way to proceed is to use native methods wherever possible, even if there is not universal support. People who want to support old browsers can use polyfills.

## Important links
- [jQuery master source](https://github.com/jquery/jquery/tree/master/src)
- [You Might Not Need jQuery](http://youmightnotneedjquery.com/)
- [jQuery's browser bug workarounds](https://docs.google.com/document/d/1LPaPA30bLUB_publLIMF0RlhdnPx_ePXm7oW02iiT6o/edit#).  
- [jQuery Annotated Source](http://robflaherty.github.io/jquery-annotated-source/) (v1.6)
- [Microsoft drop support for IE8, 9 and 10](https://www.microsoft.com/en-us/WindowsForBusiness/End-of-IE-support)
  - So basically we should stop worrying about these because soon they will be obsolete

## jQuery features we are currently using
Note: Line numbers are from src/js/intlTelInput.js  

**Plugin stuff: initialisation, public methods**  
- `$.fn[pluginName] = function(options) {` on line 1197
- `$.data(this, "plugin_" + pluginName, instance);` on line 1212
- `getNumber: function(format) {` on line 1116

I guess instead of this we just expose a function that creates a new instance, like [Moment.js](http://momentjs.com/), and pass in the input element to attach it to? This needs research.

**Selectors/Filters**  
- `$(window)` on line 49  
  - Just use [window.onload](https://developer.mozilla.org/en-US/docs/Web/API/GlobalEventHandlers/onload)
- `this.countryList.children(".country")` on line 277  
- `this.selectedFlagInner.parent();` on line 386  

Native solutions
- Find by selector: [querySelectorAll](https://developer.mozilla.org/en-US/docs/Web/API/Element/querySelectorAll) (IE9+)
  - Also works for `.find()`
- Children: [ParentNode.children](https://developer.mozilla.org/en-US/docs/Web/API/ParentNode/children)
- Parent: [Node.parentNode](https://developer.mozilla.org/en-US/docs/Web/API/Node/parentNode)

Research if jQuery provides fixes for browser bugs for these?

**Element manipulation**  
- Creation: `this.telInput.wrap($("<div>", {` on line 233
  - Use [document.createElement](https://developer.mozilla.org/en-US/docs/Web/API/Document/createElement)
- Insertion: `}).insertBefore(this.telInput);` on line 239
- Removal: `container.before(this.telInput).remove();` on line 1102
- Access/modify properties: `that.telInput.prop("disabled")` on line 391
- Access/modify attributes: - `this.telInput.attr("autocomplete", "off");` on line 223
- Add/remove classes: `$("body").addClass("iti-mobile");` on line 90 
  - Just use [native className property](https://developer.mozilla.org/en-US/docs/Web/API/Element/className), and split on string and loop over if need be (in this case, we can just append " iti-mobile")  
  - TODO: go through instances of class manipulation and see if many could be replaced by simply resetting the className property. Setting "up" or "down" on the arrow is a good example.  

**Event listening (with namespacing) inc .on() and .off()**  
- `$(window).load(function() {` on line 49  
- `label.on("click" + this.ns, function(e) {` on line 375   
- `that.telInput.one("keypress.plus" + that.ns, function(e) {` on line 534
- `this.telInput.on("blur" + this.ns, function() {` on line 552

**Deferred objects/promises**  
- `new $.Deferred()` on line 100  
- `return $.when.apply(null, deferreds);` on line 1216  

Should be replaced by ES6 Promises, though no support for IE, so we could say we require a polyfill, or maybe we could just use a callback option instead?  

**Utilities**  
Just copy these from jQuery/Underscore source if need be?
- $.inArray
  - use [native indexOf](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf) instead (suggest polyfill for IE8)
- $.extend (shallow extend)
  - Use native [Object.assign](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/assign)
- $.isNumeric
  - From [jQuery source](https://github.com/jquery/jquery/blob/master/src/core.js#L217): `!isNaN( obj - parseFloat( obj ) );`
- $.trim
  - use [native trim](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/Trim) (suggest polyfill for IE8)
- $.ajax
  - Only used for fetching utils.js - could replace with [Fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API), but no support in IE or Safari - could recommend a polyfill, or could be left to the user as a function option, like `geoIpLookup` - I think I prefer this option.
- $.each
  - Replace with regular for loop
  - Note: no point in doing this yet, as it's only used by the plugin initialisation code


## Notes

**Different ways of loading utils.js**
- If intlTelInput.js is loaded at page load time (meaning we can keep track of the window.load event), you can use the `utilsScript` option when initialising the plugin (waits for window.load)
- If intlTelInput.js is lazy loaded (so it cannot keep track of the window.load event) you can use the static method `loadUtils` when ever you want (incl. before or after initialising the plugin)

With BOTH options, if you specify a `utilsScript` option, then it will create a `Deferred` object which will only resolve when utils.js has finished loading - currently this works because our script loading code calls `$(".intl-tel-input input").intlTelInput("handleUtils");` when it's done. Another result of this call is that every instance of the plugin will be updated when utils.js loads, so we will update the placeholder, and we will format the number (if `formatOnInit` is true).

UPDATE 06.03.16 (see fetch-utils branch) - instead of below solution, I think the simpler option would be to change the `utilsScript` option to a `fetchUtils` function (like `geoIpLookup`), and the example will just be a 6 line ajax call (like below, except the function will receive a `callback` arg, which they should call on `complete`). This is a nice simple solution and will solve the problem for most people. We can also add a boolean option e.g. `forceFetch`, which will tell it not to wait for window.load event, for those who have lazy loaded the plugin. For those crazy cats who want to load the utils file before initializing the plugin, I'm sure they can handle that manually.

SOLUTION: just give them an example snippet of code for how to load utils.js (e.g. using jQuery), and let them do it whenever they want - if they want to keep track of window.load that is up to them. Then in the success handler, advise them to call `$(".intl-tel-input input").intlTelInput("handleUtils");` the same way we do now, to tell all current instances that we now have utils.js loaded - this will both update their state (e.g. placeholder), and resolve their Deferred objects. Also have a `waitForUtils` option, which when `true` will create a deferred object that only resolves when `handleUtils` is called (or straight away if window.intlTelInputUtils already exists).

Manual snippet (using jQuery's $.ajax):
```js
function loadUtils() {
  if (!window.intlTelInputUtils) {
    $.ajax({
      url: "/path/to/utils.js", // also available here: https://cdnjs.com/libraries/intl-tel-input
      complete: function() {
        // tell all instances that the utils request is complete
        $(".intl-tel-input input").intlTelInput("handleUtils");
      },
      dataType: "script",
      cache: true
    });
  }
}
```
Note: if you might be initialising the plugin at page load time, we recommend you wait until the window.load event before you start loading utils.js. To do that, you need to keep track of the window.load event, as this cannot be checked retrospectively, so include the following code ***in your page*** (to make sure it executes before the window.load event fires!):
```html
<script>
  $(window).load(function() {
    window.windowLoaded = true;
  });
</script>
```
Then when you initialise the plugin, before loading utils.js, you can check if that event has already fired and if not then wait for it:
```js
if (window.windowLoaded) {
  loadUtils();
} else {
  $(window).load(function() {
    loadUtils();
  });
}
```