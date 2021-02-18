# Three bugs have been detected

### Bug 1:
* Bug preventing the addition of new todos to the list (**controller.js** line 95)
`**Error** - Controller.prototype.adddItem = function (title) {`
`**Correction** - Controller.prototype.addItem = function (title) {`