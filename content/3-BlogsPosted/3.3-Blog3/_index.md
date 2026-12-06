---
title: "Blog 3"
date: 2026-12-06
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# Does API Gateway Tell Cognito ID Tokens and Access Tokens Apart? What the HTTP API JWT Authorizer Checks and Who Blocks the Wrong Token

You protect an HTTP API with Amazon Cognito and an API Gateway JWT authorizer, and the browser sends a token in the Authorization header. But which token? Cognito returns both an ID token and an access token; both are JWTs from the same issuer, so they look very alike. This post compiles from the official AWS documentation how the two tokens differ, what the JWT authorizer checks, and which ways exist to make the API accept only access tokens.

Most of the post is based on the documentation. Where I have not tested something myself I say so, and at the end there is a way for you to test it.

![Two Cognito token types reaching API Gateway and the ways to block the ID token](/images/3-BlogsPosted/blog3-tokens.png)

## [1] Background: sign-in with the authorization code flow and PKCE

- For an application running in a browser, use the authorization code flow with PKCE. The app client has no client secret.
- The browser creates a code_verifier, hashes it with SHA-256 into a code_challenge (method S256), sends the user to the Cognito sign-in page, receives a code at the callback address and exchanges the code plus the code_verifier for tokens at the token endpoint.
- The result includes the two tokens this post cares about: the ID token and the access token.

## [2] How the two tokens differ

- The ID token tells who the user is. Its aud claim is the app client ID, token_use is id, and it has no scope claim.
- The access token authorizes calls to an API. Its client_id claim is the app client ID, token_use is access, and it has a scope claim. The scopes depend on how the user signed in: signing in through the Cognito sign-in page gives the scopes you requested and the app client allows (for example openid or a resource server scope), while signing in through the Cognito API gives an access token with only the aws.cognito.signin.user.admin scope.
- The Cognito documentation tells you to check token_use to know whether you hold an ID token or an access token.

## [3] What does the HTTP API JWT authorizer check?

According to the API Gateway documentation, the authorizer checks:

- iss must match the configured issuer.
- aud or client_id must match one entry in the audience list. client_id is evaluated only when the token has no aud.
- exp must be in the future.
- scope or scp: only if the route configures authorizationScopes, and then the token must contain at least one of those scopes.

The documentation says plainly that there is no standard mechanism to differentiate JWT access tokens from other JWTs such as OpenID Connect ID tokens. If you do not intend to allow ID tokens for API authorization, it recommends requiring scopes on the route, or configuring issuers or audiences that your identity provider uses only for access tokens.

## [4] The consequence

With an authorizer that has only an issuer and an audience list of app clients: an ID token has the app client ID in aud, which is in the list, so according to the documentation it also satisfies the checks above. This is inferred from the documentation; I did not isolate the authorizer layer to test it (see section [6]).

## [5] Ways to accept only access tokens

1. Set authorizationScopes on the route. An ID token has no scope claim, so it is stopped at API Gateway before the backend is called. List all valid scopes of every sign-in method you use, because the token needs only one scope from the list. I have not tried this one.
2. Check token_use in the backend. With Lambda, read the claims the authorizer already validated (requestContext.authorizer.jwt.claims), accept the request only when token_use is access, otherwise return 401. This is what I use in my FCAJ workshop: after every deploy an automated test sends an ID token and requires a 401.
3. Use an issuer or audience that your identity provider uses only for access tokens, the direction the API Gateway documentation mentions. For Cognito I have not found an equivalent.

Combine 1 and 2: one layer at the gate, one in the code.

## [6] How to test it yourself

- Decode both tokens on your own machine (a few lines of code are enough) to see the aud, client_id, token_use and scope claims. Do not paste real tokens into unknown websites.
- Call the API with an ID token and compare the 401 response body with a 401 your own code returns. If they differ you know which layer rejected it.
- Add authorizationScopes to the route and call again with both the ID token and the access token.

## [7] Lessons

- The two tokens look alike, so do not assume the authorizer tells them apart.
- Choose an explicit gate: scopes on the route, a token_use check in code, or both.
- Write an automated test that sends both the wrong and the right token type. It is the only way to trust that the configuration does what you think.

How do you block ID tokens at your API: scopes on the route, a token_use check in code, or something else? I would like to hear more.

## [8] References

- Understanding the access token: https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-access-token.html
- Understanding the ID token: https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-id-token.html
- Authorization code grant with PKCE: https://docs.aws.amazon.com/cognito/latest/developerguide/using-pkce-in-authorization-code.html
- Control access to HTTP APIs with JWT authorizers: https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html

#AWS #AWSStudyGroup #FCAJ #FirstCloudAIJourney #AmazonCognito #APIGateway #JWT #Serverless #Security