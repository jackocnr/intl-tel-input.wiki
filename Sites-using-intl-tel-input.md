### Public
**Version 3+**  
* [LinkTexting](https://www.linktexting.com)
  * Initialisation options: `nationalMode` and `autoFormat`, as well as `defaultCountry: "auto"` to get the user's country
  * Methods: calls `isValidNumber` on submit, and uses `getNumberType` to ensure it's a mobile number
* [soldsie](http://new.soldsie.com/soldsie-get-started/)
  * Another great example
* [Bitrefill](https://www.bitrefill.com/)
  * Uses right on the front page. Uses nationalMode and ipinfo for country lookup.
* [incrediblue](https://www.incrediblue.com)
  * Plugin appears on [yacht profile](https://www.incrediblue.com/yachts/Greece/Dodecanese/1398?ends_at=2015-09-26&starts_at=2015-09-19) page (Ask a question modal)
  * Reacts to `invalidkey` event!

### Requires signup
**Version 3+**  
* [incrediblue](https://www.incrediblue.com)
  * Plugin appears on [edit profile](https://www.incrediblue.com/dashboard/profile) page and [booking confirmation](https://www.incrediblue.com/booking) page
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