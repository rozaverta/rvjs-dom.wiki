# Dom.Collection

> `Class` \
Create html nodes collection

- Collection
	> `Class new Dom.Collection({*} nodes[, {Boolean} isWindow = false])` \
	Create new Collection
- Collection.make
	> `Function({*} nodes[, {Boolean} isWindow = false])` \
	Similarly to new Collection( ... args ) but you may use Collection instance for the nodes argument
	
### Collection instance

- constructor
	>`Function({*} nodes[, {Boolean} isWindow = false])` \
	New instance
- fill
	>`Function({*} nodes[, {Boolean} isWindow = false])` \
	Add new nodes
- forEach
	>`Function({Function} callback)` \
	Similarly to Array.prototype.forEach
- map
	>`Function({Function} callback)`\
	Similarly to Array.prototype.map, return new Collection instance
	
```javascript
import {Collection, Element} from "rvjs-dom";

let collection_1 = new Collection(document.body);
let collection_2 = new Collection(['body', 'footer', 'header, #head', Element.byId("app")]);
let collection_3 = new Collection(Element.byQuery("div.class-name")); // Similarly to
let collection_4 = new Collection("div.class-name");

// collection_5 === collection_1
let collection_5 = Collection.make(collection_1);
```
