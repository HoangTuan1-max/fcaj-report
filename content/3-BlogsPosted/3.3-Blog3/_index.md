---
title: "Blog 3"
date: 2026-12-06
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# ID token or access token? Does API Gateway or my own code return the 401 in my test?

The smoke test of my FCAJ workshop has a step that sends a Cognito ID token to the API (both POST /sessions and GET /sessions/{id}) and demands a 401. The test only checks the 401 status code, so it does not tell me whether that 401 comes from API Gateway or from my own Lambda code. I went back to the documentation to find the answer and wrote it down here. Most of the post is based on the documentation; where I have not tested something myself I say so, and at the end there is a way for you to test it.

To remember the difference: the ID token is like a student card, it tells who you are. The access token is like a ticket at the gate, it tells where you may go.

![Two Cognito token types reaching API Gateway and the ways to block the ID token](/images/3-BlogsPosted/blog3-tokens.png)

**Signing in: authorization code and PKCE**

For an application running in a browser, use the authorization code flow with PKCE, and an app client with no client secret (a browser cannot keep a secret). My workshop uses PKCE with the S256 method: the browser creates a code_verifier, hashes it with SHA-256 into a code_challenge, sends the user to the Cognito sign-in page, receives a code at the callback address and exchanges the code plus the code_verifier for tokens.

The result includes the two tokens this post cares about: the ID token and the access token.

**How the two tokens differ**

- ID token: the aud claim is the app client ID, token_use is id, and there is no scope claim.
- Access token: the client_id claim is the app client ID, token_use is access, and there is a scope claim.

The scopes of the access token depend on how the user signed in. Signing in through the Cognito sign-in page gives the scopes you requested and the app client allows (for example openid or a resource server scope). Signing in through the Cognito API gives an access token with only the aws.cognito.signin.user.admin scope. The Cognito documentation also tells you to check token_use to know whether you hold an ID token or an access token.

**What does the HTTP API JWT authorizer check?**

According to the API Gateway documentation, the authorizer checks four things:

- iss must match the configured issuer.
- aud or client_id must match one entry in the audience list (client_id is evaluated only when the token has no aud).
- exp must be in the future.
- scope or scp: only if the route configures authorizationScopes, and then the token must contain at least one of those scopes.

One sentence stood out here: the documentation says plainly that there is no standard mechanism to differentiate JWT access tokens from other JWTs, for example OpenID Connect ID tokens. If you do not intend to allow ID tokens for API authorization, it recommends requiring scopes on the route, or configuring issuers or audiences that your identity provider uses only for access tokens.

**So does the ID token get through the gate?**

My authorizer has only an issuer and an audience list of app clients. The ID token has the app client ID in aud, which is in the list, so according to the documentation it also satisfies the checks above and gets through. This is inferred from the documentation; I did not isolate the authorizer layer to test it (how to test is at the end of the post).

**Three ways to make the API accept only access tokens**

Way 1: set authorizationScopes on the route. An ID token has no scope claim, so it is stopped at API Gateway before the backend is called. List all valid scopes of every sign-in method you use, because the token needs only one scope from the list. The documentation recommends this. My workshop does not set scopes on the routes, because the sign-in through the Cognito API that my smoke test uses does not grant the openid scope (I left a note about it in my template), so I have not tried this way.

Way 2: check token_use in the backend. With Lambda, read the claims the authorizer already validated (requestContext.authorizer.jwt.claims), accept the request only when token_use is access, otherwise return 401. This is what I use in my workshop, and the test at the top of this post exists to require exactly that.

Way 3: use an issuer or audience that your identity provider uses only for access tokens, the direction the API Gateway documentation mentions. For Cognito I have not found an equivalent.

I think it is best to combine ways 1 and 2: one layer at the gate, one in the code.

**How to test it yourself (a few minutes)**

- Decode both tokens on your own machine (a few lines of code are enough) to see the aud, client_id, token_use and scope claims. Do not paste real tokens into unknown websites.
- Call the API with an ID token and compare the 401 response body with a 401 your own code returns. If they differ you know which layer rejected it.
- Add authorizationScopes to the route and call again with both the ID token and the access token.

How do you block ID tokens at your API: scopes on the route, a token_use check in code, or something else? I would like to hear more.

**What I read:**

- Understanding the access token: https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-access-token.html
- Understanding the ID token: https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-id-token.html
- Authorization code grant with PKCE: https://docs.aws.amazon.com/cognito/latest/developerguide/using-pkce-in-authorization-code.html
- Control access to HTTP APIs with JWT authorizers: https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html

#AWS #AWSStudyGroup #FCAJ #AmazonCognito #APIGateway #JWT