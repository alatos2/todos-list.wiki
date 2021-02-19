# Three bugs have been detected

## Bug 1:
### Bug preventing the addition of new todos to the list (**controller.js** line 95)

* `**Error** - Controller.prototype.adddItem = function (title) {`
* `**Correction** - Controller.prototype.addItem = function (title) {`

## Bug 2:
### Bug preventing the addition of new todos to the list (**store.js** line 84)

* `**Error** - 
var newId = "";
var charset = "0123456789";
for (var i = 0; i < 6; i++) {
  newId += charset.charAt(Math.floor(Math.random() * charset.length));
}
`
* `**Correction** - var newId = Date.now();`

## Bug 3:
### Unnessesary code (**controller.js** line 165 - code removed)

* `**Unnecessary** - items.forEach(function(item) {
  if (item.id === id) {
    console.log("Element with ID: " + id + " has been removed.");
  }
);`