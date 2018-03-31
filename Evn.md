# Dom.Evn

> `Object` \
Add and remove default events for html nodes

- Evn.support
	>`Object {}` \
	Mixed support values
- Evn.add
	>`Function({*} nodes, {String} event, {Function} callback)` \
	Add `event` for nodes
- Evn.remove
	>`Function({*} nodes, {String} event, {Function} callback)` \
	Remove `event` for nodes
- Evn.resize
	>`Function({Function} callback[, {Function} removeCallback])` \
	Add resize event for window object
- Evn.scroll
	>`Function({Function} callback[, {Function} removeCallback])` \
	Add scroll event for window object
- Evn.on
	>`Function({String} event, {Function} callback[, {Function} removeCallback])` \
	Add `event` for window object
- Evn.hover
	>`Function({*} nodes, {Function} enterCallback, {Function} leaveCallback[, {Function} removeCallback])` \
	Add mouseenter and mouseleave events for nodes
- Evn.ready
	>`Function({Function} eventCallback)` \
	Add callback for DOMContentLoaded event
- Evn.native
	>`Function({Boolean | String} add, {HtmlElement} node, {String} event, {Function} callback[, {*} useCapture=false])` \
	Use native event listener for fast
	