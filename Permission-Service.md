<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/REPLACE_URI
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=REPLACE_SWAGGER_REF
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates

The Permission Service lets you view existing permissions and create your own permissions.

<blockquote>

**URI:** /auth/permissions

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** None

**Prerequisites:** None

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Permission Breakdown](#permission_breakdown)
* [Basic Examples](#basic_examples)
  * [Creating a Permission](#creating_a_permission)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="permission_breakdown"></a>Permission Breakdown

The Permission Service will allow to create your own permissions.  While the services in KnetikCloud will not recognize your custom permissions, your application may want to set and check custom permissions for your front-end logic to verify.

The permission model and endpoints for permission retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Auth_Permissions).

You can also perform permission management in the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under Security > Permissions.

## <a name="basic_examples"></a>Basic Examples

### <a name="creating_a_permission"></a>Creating a Permission

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Auth_Permissions/createPermission)

`POST [YOUR_URL]/auth/permissions`

request body:

```javascript
{
	"name": "Custom",
	"permission": "REDWIDGET_USER",
	"description": "Allows for read access to certain pages."
}
```

response:

```javascript
{
	"permission": "REDWIDGET_USER",
	"name": "Custom",
	"parent": null,
	"locked": false,
	"description": "Allows for read access to certain pages.",
	"created_date": 1520230218,
	"updated_date": 1520230218
}
```

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=Auth_Permissions).