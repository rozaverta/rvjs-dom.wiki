# Dom.Element

> `Object` \
Default html nodes manipulations

- Element.byId
	>`Function({String} name) : {HtmlElement | null}` \
	Similarly to calling the `document.getElementById(name)` function
- Element.byQueryOne
	>`Function({String} name[, {HtmlElement} element = null])` \
	Similarly to calling the `HtmlElement.querySelector(name)` function \
	If the element is null it is used `document` object
- Element.byQuery
	>`Function({String} name[, {HtmlElement} element = null])` \
	Similarly to calling the `HtmlElement.querySelectorAll(name)` function \
	If the element is null it is used `document` object
- Element.byClassName
	>`Function({String} name)` \
	Similarly to calling the `document.getElementsByClassName(name)` function
- Element.byTag
	>`Function({String} name)` \
	Similarly to calling the `document.getElementsByTagName(name)` function
- Element.byName
	>`Function({String} name)` \
	Similarly to calling the `document.getElementsByName(name)` function
- Element.create
	>`Function({Object} properties) : {HtmlElement}`
	Create HtmlElement \
	Properties:
	- `{String} name` - tag name, default `"div"`, you can use selectors, e.g. `"div#id.class-name"`
	- `{String} className` - class name
	- `{String} id` - id attribute
	- `{String} nameSpace` - name space
	- `{Object} attrs` - html attributes
	- `{Object} props` - properties for element
	- `{Object} data` - data attributes for element
	- `{Object} events` - events for element
	- `{HtmlElement} parent` - if exists the `parent` property then the element will be appended to parent
	- `{Boolean} prepend` - if exists the `parent` property and `prepend` is `true` then the element will be prepended to parent
	- `{String | Function} text` - append TextNode to the created HtmlElement
	- `{String | Function} html` - set html text to the created HtmlElement (used property `innerHTML`)
	- `{Array} children` - children elements
	- `{*} child` - child element
- Element.css
	>`Function({*} nodes, {String} name, {String} value) : {Dom.Collection}` \
	Assign style property `name` equal to `value` for all `nodes`
- Element.css
	>`Function({*} nodes, {Object} styles) : {Dom.Collection}`\
    Assign multiply `styles` properties
