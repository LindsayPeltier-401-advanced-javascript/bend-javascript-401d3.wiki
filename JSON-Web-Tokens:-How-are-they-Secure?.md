**JSON Web Tokens (JWTs)**
JSON web tokens are a powerful tool used for web authorization. Once the user is logged in, each subsequent request will include the JWT, allowing the user to access routes, services, and resources that are permitted with that token. But because JWT keys can be displayed in the header, are they really secure? _Shouldn't they be encrypted? _

"The short answer is that JWT doesn't concern itself with encryption. It cares about validation. This means user manipulation of the JWT token is futile because the server will know and disregard the token. The server adds a signature based on the payload when issuing a token to the client. Later on it verifies the payload and matching signature." [Source](https://stackoverflow.com/questions/27301557/if-you-can-decode-jwt-how-are-they-secure)

**Why aren't these tokens encrypted?**

The simplest reason is because it assumes this is a solved problem for the most part. If dealing with a client like the web browser for example, you can store the JWT tokens in a cookie that is secure (is not transmitted via HTTP, only via HTTPS) and httpOnly (can't be read by Javascript) and talks to the server over an encrypted channel (HTTPS). Once you know you have a secure channel between the server and client you can securely exchange JWT or whatever else you want.
