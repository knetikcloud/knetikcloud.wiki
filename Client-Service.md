<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/auth/clients
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Auth_Clients
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates

The Client Service lets you create clients used to connect to KnetikCloud, and define their connection methods and token expiration times. 

<blockquote>

**URI:** /auth/clients

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** None

**Prerequisites:** None

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Client Breakdown](#client_breakdown)
* [Basic Examples](#basic_examples)
  * [Creating a Client ](#creating_a_client)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="client_breakdown"></a>Client Breakdown

When using KnetikCloud, one must specify a client when getting their [OAuth token](https://github.com/knetikcloud/knetikcloud/wiki/Authentication).  You may use the default **knetik** client; however, you will have no control over the token expiration time or the grant types.  It is highly recommended you create your own client.

The client model and endpoints for client retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Auth_Clients).

## <a name="basic_examples"></a>Basic Examples

### <a name="creating_a_client"></a>Creating a Client

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Auth_Clients/createClient)

`POST [YOUR_URL]/auth/clients`

request body:

```javascript
{
  "access_token_validity_seconds": 10000,
  "client_key": "red_widget",
  "is_public": true,
  "name": "Red Widget",
  "refresh_token_validity_seconds": 10000,
  "secret": "df87f438u7u34f"
}
```

response:

```javascript
{
    "id": 3,
    "name": "Red Widget",
    "client_key": "red_widget",
    "secret": "df87f438u7u34f",
    "is_public": true,
    "access_token_validity_seconds": 10000,
    "refresh_token_validity_seconds": 10000,
    "locked": false,
    "grant_types": null,
    "redirect_uris": null
}
```

Next, we need to add grant_types to our client.  We will give it **client_credentials** and **refresh_token**.

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Auth_Clients/setClientGrantTypes)

`PUT [YOUR_URL]/auth/clients/red_widget/grant-types`

request body:

```javascript
[
  "client_credentials", "refresh_token"
]
```

All set!  Now we can connect to our new client with the **client_credentials** [connection method](https://github.com/knetikcloud/knetikcloud/wiki/Authentication) using client_id of **red_widget** and client_secret of **df87f438u7u34f**.

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=Auth_Clients).