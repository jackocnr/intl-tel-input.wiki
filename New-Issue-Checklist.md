Please follow these guidelines when creating a new issue.

- Since v14 we have removed the jQuery dependency. See the readme for how to initialise and use the plugin with pure JavaScript. If you want to stick with the jQuery version, there is now a separate jQuery wrapped version (see the [build/js/](https://github.com/jackocnr/intl-tel-input/tree/master/build/js) directory).
- We use [libphonenumber](https://github.com/googlei18n/libphonenumber) for formatting, validation and generating placeholder numbers - if your issue relates to one of these things, please check [their test site](https://rawgit.com/googlei18n/libphonenumber/master/javascript/i18n/phonenumbers/demo-compiled.html) first and if you see the problem there please file an issue with them instead.
- Please note that the auto-format feature (AKA format-as-you-type) was removed in v8. [Discussion here](https://github.com/jackocnr/intl-tel-input/issues/346). Please do not open any new issues about this topic.
- Note that if you simply need to upgrade to the latest version of libphonenumber, it only takes 5 minutes to do this yourself - see [Contributing page](https://github.com/jackocnr/intl-tel-input/blob/master/.github/CONTRIBUTING.md#updating-to-a-new-version-of-libphonenumber).
- Please try using the latest version of the plugin before reporting any issues.
- Please search through existing issues to see if your question has already been answered before opening a new one.

Thank you 🙏 