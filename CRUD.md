<!---
This is a template for service pages. Be sure to replace the following placeholders:
REPLACE_URI
REPLACE_SWAGGER_REF
REPLACE_CAPITALIZED_NAME
REPLACE_UNCAPITALIZED_NAME
REPLACE_SWAGGER_CREATE_REF
ADMIN_LOCATION

-->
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

MORE DETAILED DESCRIPTION

The models and endpoints for retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html).

You can also perform resource management in the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel).

## <a name="basic_examples"></a>Basic Examples

In these examples, we will be operating on the [Currency Service](https://github.com/knetikcloud/knetikcloud/wiki/Currency-Service), a basic service that requires no prior configuration, with admin privileges.  

### <a name="get_a_token"></a>Get a token

Acquiring a token is covered in [Authorization](https://github.com/knetikcloud/knetikcloud/wiki/Authorization).  We will repeat it here, however.  We will be using the **password** method.



### <a name="creating_a_resource"></a>Creating a resource (currency service)

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Currencies/createCurrency)

`POST [YOUR_URL]/currencies`

with the required headers:
`Content-Type:` `application/json`
`Authorization `Bearer [YOUR TOKEN]` 

request body:

```javascript
{
  EXAMPLE REQUEST
}
```

response:

```javascript
{
    EXAMPLE RESPONSE
}
```

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=REPLACE_SWAGGER_REF).