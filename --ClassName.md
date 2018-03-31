## Dom.ClassName

> `Object` \
Class name html nodes manipulations

- ClassName.set
	>`Function( {String | HTMLCollection | Dom.Collection} nodes, {String} classes ) : {Dom.ClassName}` \
	Set class or classes for nodes
- ClassName.add
	>`Function( {String | HTMLCollection | Dom.Collection} nodes, {String} classes) : {Dom.ClassName}` \
	Add class or classes for nodes
- ClassName.pick
	>`Function( {Boolean} add, ...args )` \
	Add or Remove class classes for nodes, the first argument indicates a function further arguments are passed to the function
- ClassName.remove
	>`Function({String | HTMLCollection | Dom.Collection} nodes, {String} classes) : {Dom.ClassName}` \
	Remove class or classes for nodes
- ClassName.toggle
	>`Function({String | HTMLCollection | Dom.Collection} nodes, {String} classes) : {Dom.ClassName}` \
	Toggle class or classes for nodes
- ClassName.has
	>`Function({String | HTMLCollection | Dom.Collection} nodes, {String} classes[, {Function} callback]) : {Boolean}` \
	Check class or classes assigned for nodes \
	If classes is found and $callback arguments is function then $callback function will be called
- ClassName.not
	>`Function({String | HTMLCollection | Dom.Collection} nodes, {String} classes[, {Function} callback]) : {Boolean}` \
	Check class or classes is not assigned for nodes \
	If classes is not found and $callback arguments is function then $callback function will be called
- ClassName.dispatch
	>`Function({String | HTMLCollection | Dom.Collection} nodes, {String} classes, {Function} callback) : {Dom.ClassName | Boolean}` \
	Short method for all `Dom.ClassName` methods: \
	`: class-name` - set \
	`+ class-name` - add \
	`- class-name` - remove \
	`~ class-name` - toggle \
	`? class-name` - has \
	`! class-name` - not \
	`?` and `!` used $callback method and return `Boolean`. Other method return `ClassName` object
