## Generating a OAUTH 2 token

Most KnetikCloud endpoints require authentication to protect sensitive information. The API specification documents the permissions needed to access each endpoint in the Required Permissions section of the later.

Security at the transport layer is provided by Oauth 2.0 with the following grant types:

**Password grant:** Used for user authentication, usually from an unsecured web or mobile client when a fully authenticated user account is required to perform actions.  

`POST /oauth/token`

content-type: `application/x-www-form-urlencoded` 

request body: `grant_type=password&client_id=knetik&username=jdoe&password=68a4sd3sd`

**Client credentials grant:** Used for server authentication or secured clients when then secret key cannot be discovered. This kind of grant is typically used for administrative tasks on the application itself or to access other user's account information. 

`POST /oauth/token`

content-type: `application/x-www-form-urlencoded` 

request body: `grant_type=client_credentials&client_id=knetik&client_secret=1s31dfas65d4f3sa651c3s54f`

The endpoint will return a response containing the authentication token as follows:

```javascript
{
	"access_token":"25a0659c-6f4a-40bd-950e-0ba4af7acf0f",
	"token_type":"bearer",
	"expires_in":2145660769,
	"scope":"write read"
}
```

## Using the OAUTH 2 token

Use the token obtained in the previous step in subsequent request headers to authenticate (see below).

`Authorization Bearer 25a0659c-6f4a-40bd-950e-0ba4af7acf0f`
`Content-Type: application/json`

<blockquote>

PASSWORD GRANT TOKENS ARE SHORT LIVED: When using public clients (password grant type mostly), you will need to implement some logic to automatically refresh your token before it expires to avoid having to re-authenticate.

</blockquote>

## Getting token details

You can get the details of the current token, and ensure it is still valid, by calling the "me" endpoint.

`GET /me`

# Social Authentication

You can allow users to log into your site using their Facebook or Google+ accounts. We can either generate a new basic account with some information pulled from the other site, or you can link them to an existing user account and provide a new way for them to log in.

The details of how to obtain access differ based on which social media site they are going though, but once obtained both work in a similar way through KnetikCloud.

# Facebook

## Configuring Account and Apps

Log into Facebook and create an app if you have not already. See their site and documentations for up-to-date details on how to do this: https://developers.facebook.com/docs/apps.

Log into the your KnetikCloud admin and head to the "Security Management" -> "API Keys" section (or clieck here). Either create a new API Key or select the one you are already using in your site/app and edit it. To enable facebook, you just need to add "facebook" to the Add Social Auth section.

Additionally, while you are in the admin, you can head to the "Platform Management" -> "Configurations" section (or click here) and check the setting of "social_login_auto_create". A value of "true" indicates that if a user logs in with an unrecognized facebook account that a new KnetikCloud account should be created for them automatically. Set this to "false" if you only want to log in users that have been previously registered and have linked their accounts directly (see below).

## Get a User Logged in

Follow Facebook's current instructions on using their api in whichever language you are working in to retrieve a user access token. Docs currently found here: https://developers.facebook.com/docs/facebook-login/access-tokens#usertokens.

Once you have obtained an access token for the user, you can use it to log the user into KnetikCloud. Retrieving such an OAuth token is very similar to the other methods, using grant_type "facebook" and providing the access token from Facebook as a "token" property. Example:

`POST /oauth/token?grant_type=facebook&client_id=web&token=dghukaeruhkfsdelubsDhudxv`

## Using the Token

Once you have obtained a KnetikCloud token using the above instructions, you can treat it like any other OAuth Token. Add it to the header "Authorization" with the prefix "Bearer " to any call to make it on behalf of the user. If the user later logs and and returns, they can log in with their Facebook account again and if they use the same Facebook account, they will be logged into the same KnetikCloud account again.

## Linking Accounts

If the user is already logged in to a KnetikCloud account and wants to link their Facebook account for future login, you can simply follow the instructions above to obtain an access token for Facebook and then, rather than call the oauth endpoint to log in, use the existing KnetikCloud token to call to the Facebook linking endpoint, passing it the Facebook access token.

CURL example

`curl -X POST \
  https://sandbox.knetikcloud.com/social/facebook/users \
  -H 'authorization: Bearer XXXCURRENTKNETIKCLOUDTOKENXXXX' \
  -H 'content-type: application/json' \
  -d '{
	"access_token":"XXXXXXXXFACEBOOKACCESSTOKENXXXXXXXXX"
}'`

Request URL

`https://sandbox.knetikcloud.com/social/facebook/users` 

Request Headers

```javascript
{
  "Accept": "application/json",
  "authorization" "Bearer XXXCURRENTKNETIKCLOUDTOKENXXXX""
}
``` 

Request Body

```javascript
{
	"access_token":"XXXXXXXXFACEBOOKACCESSTOKENXXXXXXXXX"
}
``` 

Response Code

`202`

If successful, the user can log in using their Facebook account as described above and the resulting KnetkCloud token will be linked to this account, rather than a new account. The call will fail if the Facebook token is invalid or if the associated Facebook account it already linked to another user. If the current KnetikCloud user was already linked to another Facebook account, that link will be replaced.

# Google

## Configuring Account and Apps

Log into the google API Console and create a project if you have not already. See their site and documentations for up-to-date details on how to do this: https://developers.google.com/identity/sign-in/web/devconsole-project.

Log into the your KnetikCloud admin and head to the "Security Management" -> "API Keys" section (or clieck here). Either create a new API Key or select the one you are already using in your site/app and edit it. To enable google, you just need to add "google" to the Add Social Auth section.

Additionally, while you are in the admin, you head to the "Platform Management" -> "Configurations" section (or click here) and set the following configs.

 * social.google.client_id - From your Google OAuth client
 * social.google.secret_key - From your Google OAuth client
 * social.google.redirect_url - The redirect url registered with Google

You can also check the setting of "social_login_auto_create". A value of "true" indicates that if a user logs in with an unrecognized google account that a new KnetikCloud account should be created for them automatically. Set this to "false" if you only want to log in users that have been previously registered and have linked their accounts directly (see below).

## Get a User Logged in

Follow Google's current instructions on using their api in whichever language you are working in to retrieve an authorization token. Docs currently found here: https://developers.google.com/identity/sign-in/web/server-side-flow.

Once you have obtained an authorization token for the user, you can use it to log the user into KnetikCloud. Retrieving such an OAuth token is very similar to the other methods, using grant_type "google" and providing the access token from Google as a "token" property. Example:

`POST /oauth/token?grant_type=google&client_id=web&token=dghukaeruhkfsdelubsDhudxv`

## Using the Token

Once you have obtained a KnetikCloud token using the above instructions, you can treat it like any other OAuth Token. Add it to the header "Authorization" with the prefix "Bearer " to any call to make it on behalf of the user. If the user later logs and and returns, they can log in with their Google account again and if they use the same Google account, they will be logged into the same KnetikCloud account again.

## Linking Accounts

If the user is already logged in to a KnetikCloud account and wants to link their Google account for future login, you can simply follow the instructions above to obtain an authorization token for Google and then, rather than call the oauth endpoint to log in, use the existing KnetikCloud token to call to the Google linking endpoint, passing it the Google authorization token.
CURL example

`curl -X POST \
  https://sandbox.knetikcloud.com/social/google/users \
  -H 'authorization: Bearer XXXCURRENTKNETIKCLOUDTOKENXXXX' \
  -H 'content-type: application/json' \
  -d '{
	"access_token":"XXXXXXXXGOOGLEAUTHORIZATIONTOKENXXXXXXXXX"
}'` 

Request URL

`https://sandbox.knetikcloud.com/social/google/users` 

Request Headers

javascript```
{
  "Accept": "application/json",
  "authorization" "Bearer XXXCURRENTKNETIKCLOUDTOKENXXXX""
}```

Request Body

javascript```
{
	"authorization_code":"XXXXXXXXGOOGLEAUTHORIZATIONTOKENXXXXXXXXX"
}```

Response Code

`202`

If successful, the user can log in using their Google account as described above and the resulting KnetkCloud token will be linked to this account, rather than a new account. The call will fail if the Google token is invalid or if the associated Google account it already linked to another user. If the current KnetikCloud user was already linked to another Google account, that link will be replaced.