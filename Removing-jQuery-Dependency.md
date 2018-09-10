In order to make this project feasible, we will only support the latest version of all major browsers, which will enable us to use all standardised native methods (and recommend polyfills for browsers that are not standards compliant).

## Important links
- [Issue thread](https://github.com/jackocnr/intl-tel-input/issues/405) for discussion
- [Proof of concept](https://codepen.io/jackocnr/pen/eBbMPY) codepen with just basic features working
- [Converting jQuery to JavaScript](https://github.com/jackocnr/intl-tel-input/wiki/Converting-jQuery-to-JavaScript) - wiki page with notes from creating the proof-of-concept
- [jQuery master source](https://github.com/jquery/jquery/tree/master/src)
- [You Might Not Need jQuery](http://youmightnotneedjquery.com/)
- [jQuery's browser bug workarounds](https://docs.google.com/document/d/1LPaPA30bLUB_publLIMF0RlhdnPx_ePXm7oW02iiT6o/edit#)  
- [jQuery Annotated Source](http://robflaherty.github.io/jquery-annotated-source/) (v1.6)
- [Microsoft drop support for IE8, 9 and 10](https://www.microsoft.com/en-us/WindowsForBusiness/End-of-IE-support)
  - So we should not worry about these as they are now obsolete

## To do
- [x] Convert markup generation to pure JS (`_generateMarkup` and `_appendListItems`)
- [x] Convert event handling to pure JS (`_initListeners`, `_bindDropdownListeners`, and their counterparts)
- [x] Convert instance props to pure JS node objects (`this.telInput`, `this.countryListItems` etc)
- [x] Replace plugin init code with pure JS - see proof-of-concept codepen
- [x] Change `loadUtils` method to just inject a script element
- [x] Remove jQuery from demo, examples and package files
- [x] Update readme
- [ ] Do loads of cross browser testing of all features
