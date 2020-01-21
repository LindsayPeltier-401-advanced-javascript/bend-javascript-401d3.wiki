## What is OAuth
OAuth allows two unrelated services with a mutual user to share secure aspects of either program. It seems commonplace on the web, and if you've ever logged into a service with your google account, then you have used OAuth. 

OAuth is about authorization, and not directly about authentication. What's the difference? Glad you asked! Authentication is the process of a user proving they are who they say they are, usually with a login ID and password. Authorization is the process of letting a user access resources after a successful authentication.  

## How does OAuth work?
1. The user requests a resource or site login from the application.
2. The site sees that the user is not authenticated. It formulates a request for the identity provider, encodes it, and sends it to the user as part of a redirect URL.
3. The user's browser requests the redirect URL for the identity provider, including the application's request
4. If necessary, the identity provider authenticates the user (perhaps by asking them for their username and password)
5. Once the identity provider is satisfied that the user is sufficiently authenticated, it processes the application's request, formulates a response, and sends that back to the user along with a redirect URL back to the application.
6. The user's browser requests the redirect URL that goes back to the application, including the identity provider's response
7. The application decodes the identity provider's response, and carries on accordingly.
8. (OAuth only) The response includes an access token which the application can use to gain direct access to the identity provider's services on the user's behalf.
[(Source)](https://en.wikipedia.org/wiki/OAuth)



The unfortunate answer is that OAuth security does have vulnerabilities. 