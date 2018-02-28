<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/auth/tokens
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Auth_Tokens
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates

The Token Service allows you to see who has requested a token and clear existing tokens.

<blockquote>

**URI:** /auth/tokens

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** [Additional Properties][additional_properties], [Templates][templates]

**Prerequisites:** None

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Token Breakdown](#token_breakdown)
* [Basic Examples](#basic_examples)
  * [Getting a token](#getting_a_token)
  * [Deleting a token](#deleting_a_token)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="token_breakdown"></a>Token Breakdown

Tokens are established through the /oauth/token endpoint covered in the [Authentication](https://github.com/knetikcloud/knetikcloud/wiki/Authentication).  Once you are given a token, its roles and permissions are fixed to that token.  If new roles/permissions are added/removed for a user, it is advised that you delete that user's token and force them to get a new one.  Refresh tokens do NOT give you the adjusted roles/permissions.

The token model and endpoints for token retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Auth_Tokens).

You can also perform token management in the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under Security > Sessions.

## <a name="basic_examples"></a>Basic Examples

### <a name="getting a token"></a>Getting a token

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Auth_Tokens/getToken)

In the example's case, the value for username is **admin** and the value for client_id is **knetik**.

`GET /auth/tokens/[username]/[client_id]`

response:

```javascript
{
    "token": "7b9d25d9-3cb1-4f5e-a642-4b9d16cc7546",
    "username": "admin",
    "client_id": "knetik"
}
```

### <a name="getting a token"></a>Removing a token

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Auth_Tokens/deleteTokens)

In this example, we removed the token we clarified as existing in the previous example.  Note that you can delete multiple tokens with this endpoint, so be careful!  Make sure you include both the client id and the username as parameters.  

`DELETE /auth/tokens?username=admin&client_id=knetik`

Now let's try to get the token again.

`GET /auth/tokens/admin/knetik`

response:

```javascript
{
    "error": "invalid_token",
    "error_description": "Invalid access token: 7b9d25d9-3cb1-4f5e-a642-4b9d16cc7546"
}
```

The token is gone!  We will now have to call the [/oauth/token](https://github.com/knetikcloud/knetikcloud/wiki/Authentication) endpoint to get a new one.

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=Auth_Tokens).