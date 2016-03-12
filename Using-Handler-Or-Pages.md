# New Handler
if you want to add new page in **CermaiJS** you just add file on directory **routes**
example code and i named with **newpage.js**
```
function NewPage(db) {
 this.index = function(req,res,next) {
   res.send("Hellow This is new page of CermaiJS");
 }
}
module.exports = NewPage;
```
* **db** : _if you want to use database_
* **req** : _to handle request from HTTP Server_
* **res** : _to handle respone from HTTP Server_
* **res.send** : _output with 1 line_
* **res.json** : _output json format_
* **res.render** : _render template jade (default cermai)_
* **module.exports** : _that can be called with require_

# Call Handler
open and edit file **routes.js** on root directory add new code
**example**
```
var NewPageHandler = require('./routes/newpage');
var NewPage = new NewPageHandler(db);

cermai.get('/newpage', NewPage.index);
```
* **cermai** : _is server in cermaijs_
* **get** : _method url get_
* **post** : _method url post_
* **delete** : _method url delete (maybe not used on cermaijs)_

to test it's work or not you can open your website with page **/newpage** with get method