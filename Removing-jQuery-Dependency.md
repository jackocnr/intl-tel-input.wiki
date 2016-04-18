# jQuery features we are currently using
Line numbers are from src/js/intlTelInput.js

**Initialisation**  
e.g. `$.fn[pluginName] = function(options) {` on line 1197  
e.g. `$.data(this, "plugin_" + pluginName, instance);` on line 1212  

**Selectors/Filters**  
e.g. `$(window)` on line 49  
e.g. `this.countryList.children(".country")` on line 277  
e.g. `this.selectedFlagInner.parent();` on line 386  

**Class manipulation**  
e.g. `$("body").addClass("iti-mobile");` on line 90  

**Element creation/insertion**  
e.g. `this.telInput.wrap($("<div>", {` on line 233  
e.g. `}).insertBefore(this.telInput);` on line 239  

**.attr()**  
- `$(element).attr("placeholder")` on line 65  
  - Just use [native placeholder property](http://www.w3schools.com/jsref/prop_text_placeholder.asp)
- `this.telInput.attr("autocomplete", "off");` on line 223  

**DOM manipulation**  
e.g. `container.before(this.telInput).remove();` on line 1102  

**event listening (with namespacing) inc .on() and .off()**  
e.g. `$(window).load(function() {` on line 49  
e.g. `label.on("click" + this.ns, function(e) {` on line 375   

**Deferred objects/promises**  
e.g. `new $.Deferred()` on line 100  
e.g. `return $.when.apply(null, deferreds);` on line 1216  
Should be replaced by ES6 Promises  

**Utilities**
- $.inArray
- $.extend
- $.isNumeric
- $.trim
- $.ajax
  - Only used for fetching utils.js - could be left to the user as a function option, like geoIpLookup
- $.each
  - Replace with regular for loop
