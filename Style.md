# Dom.Style

> `Function` \
Css property (HtmlElement.style) manipulations

- Style
	> Function( {HtmlElement} element, {String} name, {String | Number} value ) \
	Add `name` property to `element` style

```javascript
import {Element, Style} from "rvjs-dom";

Style( Element.byId("app"), "--red", "#900");
Style( Element.byId("app"), "border", "1px solid var(--red)" );
```
