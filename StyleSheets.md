# Dom.StyleSheets

> `Function` \
Add new style sheet rules for page \
Return Void

- Dom.StyleSheets
	>`Function( {String} selector, {String} rules )`
- Dom.StyleSheets
	> `Function( {Object} rules )` \
	Add multiply rules

```javascript
import {StyleSheets} from "rvjs-dom";

StyleSheets("div.class-name, div.class-name > span", "border: 1px solid red; float: left;");
StyleSheets({ 
	"div.red": "color: #900;",
	"div.class-name": "float: left;"
});
```