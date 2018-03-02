<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/auth/roles
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Auth_Roles
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates

The Role Service allows you to assign a role to a user, which has been setup with the [permissions](https://github.com/knetikcloud/knetikcloud/wiki/Permission-Service) of the endpoints the user is allowed to access.

<blockquote>

**URI:** /auth/roles

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** None

**Prerequisites:** [Permissions](https://github.com/knetikcloud/knetikcloud/wiki/Permission-Service)

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Role Breakdown](#role_breakdown)
* [Basic Examples](#basic_examples)
  * [Creating a Role](#creating_a_role)
  * [Assigning Permissions](#assiging_permissions)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="role_breakdown"></a>Role Breakdown

Roles are collections of [permissions](https://github.com/knetikcloud/knetikcloud/wiki/Permission-Service) that are used to access endpoints based on their security level.  

There are three default roles in KnetikCloud, with permissions predefined.

 * **ROLE_USER** : This allows access to all endpoints with permission ending in **_USER**.
 * **ROLE_ADMIN** : This allows access to all endpoints with permission ending in **_ADMIN**.
 * **ROLE_GUEST** : This is a role with no permissions, but is allowed to play games that are allowed by guest.

The role model and endpoints for role retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Auth_Roles).

You can also perform role management in the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under Security > Roles.

## <a name="basic_examples"></a>Basic Examples

### <a name="creating_a_role"></a>Creating a Role

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Auth_Roles/createRole)

`POST [YOUR_URL]/auth/roles`

request body:

```javascript
{
	"name": "Role Widget",
	"role": "ROLE_WIDGET",
	"locked": false
}
```

response:

```javascript
{
    "name": "Role Widget",
    "role": "ROLE_WIDGET",
    "locked": false,
    "created_date": 1519970637,
    "role_permission": null,
    "user_count": 0,
    "client_count": 0
}
```

### <a name="assigning_permissions"></a>Assigning Permissions

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=Auth_Roles).