### Public
**Version 3+**  
* [LinkTexting](https://www.linktexting.com)
  * Initialisation options: `nationalMode` and `autoFormat`, as well as `defaultCountry: "auto"` to get the user's country
  * Methods: calls `isValidNumber` on submit, and uses `getNumberType` to ensure it's a mobile number
* [soldsie](http://new.soldsie.com/soldsie-get-started/)
  * Another great example
* [Bitrefill](https://www.bitrefill.com/)
  * Uses right on the front page. Uses nationalMode and ipinfo for country lookup.

### Requires signup
**Version 3+**  
* [incrediblue](https://www.incrediblue.com/en/dashboard/profile)
  * Plugin appears on edit profile page
  * Reacts to `invalidkey` event!
* [Mitoo](http://mitoo.co)
  * Plugin appears on edit profile popup
  * Uses `nationalMode` - note the automatic placeholders for each country
* [Team on the Run](https://teamontherun.com/)
  * Plugin appears on signup, login and adminsitration interface

**Older versions**  
* [Azorly](http://www.azorly.com/en/dashboard/profile)
  * Plugin appears on edit profile page
* [Eyewitness.io](https://eyewitness.io/)
  * Plugin appears on edit alert group page