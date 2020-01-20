## Security 

Protecting data and cyber-security is a paramount concern, and a major responsibility when you are entrusted with sensitive data. 

The steps you will need to take escalate in proportion to the type of information you are protecting:
* Client names and email addresses need to be secured minimally with a password protected database. 
* Client passwords and more sensitive information need encryption.

## Encryption 

Cyphers, tokens, decoding, and keys: it's like being in a spy movie! And truthfully, when it comes to secret code, it's not that different at all. 

**Hash Algorithm:** Takes a piece of data and produces a hash that is deliberately difficult to reverse. If identical data is passed into the algorithm the same hash will always be produced. Hash algorithms are often used for checking the integrity of data.

**Cypher Algorithm** Takes a piece of data and a key and produces encrypted data. Later the encrypted data can be reversed into the original data by decrypting it using the same key.

**Basic Authorization** Sends a username and password in an HTTP request; the username and password are joined with a ‘:’ then “base64 encoded” and placed after the string ‘Basic ‘. The resulting string is set to the value of an Authorization header.

