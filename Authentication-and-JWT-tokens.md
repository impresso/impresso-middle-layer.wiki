## local authentication

```
POST localhost:3030/authentication 
```
with header `Content-Type: application/json` and payload:
```
{
  "strategy": "local",
  "email": "gui.daniele@gmail.com",
  "password": "your password"
}
```

https://docs.feathersjs.com/api/authentication/local.html

## Oauth2 authentication
For the moment, ony github Oauth2 is supported (see [feathers doc](https://docs.feathersjs.com/api/authentication/oauth2.html)). Point your browser to: [localhost:3030/auth/github](https://localhost:3030/auth/github).
