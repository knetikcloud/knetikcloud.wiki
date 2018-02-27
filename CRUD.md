<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/REPLACE_URI
[swagger_api]: https://sandbox.knetikcloud.com/api.html
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates

This is a basic guide on how KnetikCloud REST calls are made.  We are covering CRUD, that is, the **c**reation, **r**eading, **u**pdating, and **d**eleting of data through a service.

## Table of Contents 
* [CRUD Walkthrough](#crud_walkthrough)
  * [CRUD Breakdown](#crud_breakdown)
* [Basic Examples](#basic_examples)
  * [Get a token](#get_a_token)
  * [Creating a resource](#creating_a_resource)
  * [Reading a resource](#reading_a_resource)
  * [Editing a resource](#editing_a_resource)
  * [Viewing a resource](#viewing_a_resource)

## <a name="crud_walkthrough"></a>CRUD Walkthrough

### <a name="crud_breakdown"></a>CRUD Breakdown

The examples below will walk you through how to make a request of each request type we support (POST, GET, PUT, DELETE).  To [test these calls](https://github.com/knetikcloud/knetikcloud/wiki/Tools), you can use curl, or our recommended suggestion, POSTMAN.  

The models and endpoints for retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html).

You can also perform resource management in the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel).

## <a name="basic_examples"></a>Basic Examples

In these examples, we will be operating on the [Currency Service](https://github.com/knetikcloud/knetikcloud/wiki/Currency-Service), a simple service that requires no prior configuration, with admin privileges.  

### <a name="get_a_token"></a>Get a token

Acquiring a token is covered in [Authentication](https://github.com/knetikcloud/knetikcloud/wiki/Authentication).  We will repeat it here, however.  We will be using the **password** method.

`POST [YOUR_KNETIKCLOUD_DOMAIN]/oauth/token`

`Content-Type:` `application/x-www-form-urlencoded`

request body: 

`grant_type=password&client_id=knetik&username=[YOUR_KNETIKCLOUD_USERNAME]&password=[YOUR_KNETIKCLOUD_PASSWORD]`

response:

```javascript
{
    "access_token": "62a9b428-358d-43e0-b95a-8cfb5c92de11",
    "token_type": "bearer",
    "refresh_token": "2a1c74d6-4a51-418c-a261-fd96035533dd",
    "expires_in": 3599,
    "scope": "write read"
}
```

Note the access_token value, we will be using this value in all other calls.  This token will expire in **3599** seconds, after which you will need to call this endpoint again to get a new token.  If you'd like to get a new token before it expires, please see the [Authentication](https://github.com/knetikcloud/knetikcloud/wiki/Authentication) section for the refresh token documentation. 

### <a name="creating_a_resource"></a>Creating a resource (currency service)

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Currencies/createCurrency)

`POST [YOUR_KNETIKCLOUD_DOMAIN]/currencies`

with the required headers:
`Content-Type:` `application/json`
`Authorization `Bearer [YOUR ACCESS_TOKEN]` 

request body:

```javascript
{
    "code": "COP",
    "name": "Copper",
    "factor": 0,
    "active": true,
    "default_currency": false,
    "type": "virtual"
}
```

response:

```javascript
{
    "code": "COP",
    "name": "Copper",
    "factor": 0,
    "icon": null,
    "created_date": 1519760804,
    "updated_date": 1519760804,
    "active": true,
    "default_currency": false,
    "type": "virtual"
}
```

### <a name="reading_a_resource"></a>Reading a resource (currency service)

We will be reading the currency we created previously.

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Currencies/getCurrency)

`GET [YOUR_KNETIKCLOUD_DOMAIN]/currencies/COP`

with the required headers:
`Content-Type:` `application/json`
`Authorization `Bearer [YOUR ACCESS_TOKEN]` 

response:

```javascript
{
    "code": "COP",
    "name": "Copper",
    "factor": 0,
    "icon": null,
    "created_date": 1519760805,
    "updated_date": 1519760805,
    "active": true,
    "default_currency": false,
    "type": "virtual"
}
```

### <a name="editing_a_resource"></a>Editing a resource (currency service)

We will be editing the currency we created previously.

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Currencies/updateCurrency)

`PUT [YOUR_KNETIKCLOUD_DOMAIN]/currencies/COP`

with the required headers:
`Content-Type:` `application/json`
`Authorization `Bearer [YOUR ACCESS_TOKEN]` 

request body:

```javascript
{
    "code": "COP",
    "name": "Copper Elite",
    "factor": 2,
    "active": false,
    "type": "virtual"
}
```

We got back a `204 No Content` which means our resource was edited, but let's confirm.

`GET [YOUR_KNETIKCLOUD_DOMAIN]/currencies/COP`

with the required headers:
`Content-Type:` `application/json`
`Authorization `Bearer [YOUR ACCESS_TOKEN]` 

response:

```javascript
{
    "code": "COP",
    "name": "Copper Elite",
    "factor": 2,
    "icon": null,
    "created_date": 1519760805,
    "updated_date": 1519761728,
    "active": false,
    "default_currency": false,
    "type": "virtual"
}
```

### <a name="deleting_a_resource"></a>Deleting a resource (currency service)

We will be deleting the currency we created previously.

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Currencies/deleteCurrency)

`DELETE [YOUR_KNETIKCLOUD_DOMAIN]/currencies/COP`

We got back a `204 No Content` which means our resource was deleted, but let's confirm.

`GET [YOUR_KNETIKCLOUD_DOMAIN]/currencies/COP`

with the required headers:
`Content-Type:` `application/json`
`Authorization `Bearer [YOUR ACCESS_TOKEN]` 

response:

```javascript
{
    "code": 4,
    "result": [
        {
            "message": "Currency not found with code COP",
            "field": null,
            "details": null
        }
    ],
    "request_id": "1519761959656-8782"
}
```


Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=REPLACE_SWAGGER_REF).