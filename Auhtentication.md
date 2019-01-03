### Authentication via Token
To authenticate via Token you must first obtain one. To do so send a POST request to "_open/auth"
containing username and password JSON-encoded like so:
```json
//endpoint example: https://vpn.inventa.com:10000/_open/auth
{
  "username":"YOUR_USERNAME",
  "password":"YOUR_PASSWORD"
}
```
Upon success the endpoint will return a 200 OK and an answer containing the Token in a JSON-encoded object like so:
```json
{
  "jwt":"eyJhbGciOiJIUzI1NiI..x6EfI",
  "must_change_password":false
}
```
This Token should then be used within the Authorization HTTP header in subsequent requests:
```
Authorization: bearer eyJhbGciOiJIUzI1NiI..x6EfI
```