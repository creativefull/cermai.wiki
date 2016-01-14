# Login
```
var ModelUser = db.collection('users');
var data = {
 username : 'user',
 password : 'password'
}

req.cermai.login(ModelUser, data, req, function(err, result) {
 if (result == true) {
  // DO SOMETHING WHEN LOGIN SUCCESS //
 }
 else {
  // DO SOMETHING WHE LOGIN FAILED //
 }
})
```
* ** data ** : _contains the username and password that you want matched to the database_
* ** username ** : _check for matching username_
* ** password ** : _check for matching password_
* ** ModelUser ** : _collections on database mongodb_

# Check Authentication
add midleware on your handler
**example code**
```
cermai.get('/main', cermai.isAuth, Welcome.index);
```

# Logout
```
req.cermai.logout(req,res, urlToRedirect);
```