Here's a list of all of the current props you can pass to the new IntlTelInput react component.

**initialValue**  
Type: `String`  
The initial value to put in the input. This will get auto-formatted on init (according to `formatOnDisplay` option). IntlTelInput is an uncontrolled input, so ignores any changes to this value.

**onChangeNumber**  
Type: `Function`  
A handler to be called when the number changes. It will be passed the new number.

**onChangeCountry**  
Type: `Function`  
A handler to be called when the selected country changes. It will be passed the new country iso2 code e.g. "gb" for UK.

**onChangeValidity**  
Type: `Function`  
A handler to be called when the number validity changes e.g. to true/false. It will be passed the new isValid boolean.

**onChangeErrorCode**  
Type: `Function`  
A handler to be called when the number validation error changes. It will be passed the new error code (or `null`).

**usePreciseValidation**  
Type: `Boolean`, Default: `false`  
By default we use `isValidNumber` for validation, but if you'd rather use `isValidNumberPrecise` you can set this to `true`.

**initOptions**  
Type: `Object`  
An object containing all of the [initialisation options](https://github.com/jackocnr/intl-tel-input?tab=readme-ov-file#initialisation-options) to pass to the plugin. You can use these exactly the same as when using the plugin with pure JavaScript.

**className**  
Type: `String`  
The class name to apply to the input.

**placeholder**  
Type: `String`  
The placeholder to apply to the input.

**disabled**  
Type: `Boolean`  
The disabled property for the input.

**onFocus**  
Type: `Function`  
A handler to be called when the input is focused.

**onBlur**  
Type: `Function`  
A handler to be called when the input is blurred.
