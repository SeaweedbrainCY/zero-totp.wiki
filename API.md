Zero-TOTP API documentation
# Endpoints 
## Documentation

The API's endpoints are defined according to the OpenAPI specs. [See the swagger](http://api.zero-totp.com/ui)

## Authorization
We define 4 levels of authorization: 
- `Anyone` : Everyone can query this endpoint, even without any cookie.
- `Unverified user`: A user successfully authenticated with an **user token** but with an email not verified or a blocked account
- `Valid user`: A user successfully authenticated with a verified email and which is not blocked.
- `Admin role` : A user with an admin role and a user API token.
- `Admin token`: An user with an admin role, a user API token and **an admin token**.

|Endpoint   | `Anyone`  |`Unverified user`| `Valid user`  |   `Admin role` | `Admin token` |
|---|---|---|---|---|---|
|  /signup |✅| ✅  |✅  | ✅  |  ✅ |
|  /login | ✅| ✅  |✅  | ✅  |  ✅ |
|  /login/specs |  ✅| ✅  |✅  | ✅  |  ✅ |
| /encrypted_secret/{uuid} | ❌ | ❌ | ✅  | ✅  |  ✅ |