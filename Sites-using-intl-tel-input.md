**Version 6+**  
* [incrediblue](https://www.incrediblue.com)
  * Plugin appears on [yacht profile](https://www.incrediblue.com/yachts/Greece/Dodecanese/1398?ends_at=2015-09-26&starts_at=2015-09-19) page (Ask a question modal)
  * Reacts to `invalidkey` event

**Older versions**  
* [Invision](https://projects.invisionapp.com/d/main#/projects) (requires login)
  * Plugin appears in the share project popup when you click SMS
* [Product Hunt](http://www.producthunt.com/tech/moods-story-of-emotions)
  * Plugin appears when you click to share via SMS
* [LinkTexting](https://www.linktexting.com)
  * Initialisation options: `nationalMode` and `autoFormat`, as well as `defaultCountry: "auto"` to get the user's country
  * Methods: calls `isValidNumber` on submit, and uses `getNumberType` to ensure it's a mobile number