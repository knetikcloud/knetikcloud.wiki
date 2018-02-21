<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/bre/globals/definitions
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Rule_Engine_Globals
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates


Globals store data within the [Rule Engine](https://github.com/knetikcloud/knetikcloud/wiki/Rule-Engine) for use in [Rules](https://github.com/knetikcloud/knetikcloud/wiki/Rule-Engine-Rules).

<blockquote>

**URI:** /bre/globals/definitions

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** [Additional Properties][additional_properties], [Templates][templates]

**Prerequisites:** None

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Global Breakdown](#global_breakdown)
* [Basic Examples](#basic_examples)
  * [Creating a global](#creating_a_global)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="global_breakdown"></a>Global Breakdown

Global definitions describe the type of data to be stored, as well as any scopes that give context to and separate values stored. A scope of type "user", for instance, allows one to store a different value for each user. If a global has multiple scopes it stores a value for every unique combination, and if it has no scopes it only stores a single value.

Globals are set by specific actions and can be read where any expression is used (in a condition, passed to actions, manipulated in operators, or even used as a scope for another global). The scopes of a global when used in a rule are mapped with expressions and can thus come from parameters, constants, etc. This tells the global, for instance, where to find which user to fetch this value for when the rule runs.

Globals are defined in the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under Rule Engine > Global Variables. The global model and endpoints for global definition management are also described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Rule_Engine_Globals) if open needs to manage them programmatically. A global must be defined before a rule can be built to reference it.

## <a name="basic_examples"></a>Basic Examples

### <a name="creating_a_global"></a>Creating a Global

[API Documentation](Rule_Engine_Globals/createBREGlobal)

`POST [YOUR_URL]/bre/globals/definitions`

request body:

```javascript
{
    "id": "user-widget-spin-count",
    "type": "integer",
    "key": "spin_count",
    "name": "User widget spin count",
    "description": "The number of times a user has spun a given widget",
    "scopes": [
        {
            "name": "user",
            "type": "user"
        },
        {
            "name": "widget",
            "type": "string"
        }
    ]
}
```

response:

```javascript
{
    "id": "user-widget-spin-count",
    "type": "integer",
    "key": "spin_count",
    "system_global": false,
    "name": "User widget spin count",
    "description": "The number of times a user has spun a given widget",
    "scopes": [
        {
            "name": "user",
            "type": "user"
        },
        {
            "name": "widget",
            "type": "string"
        }
    ]
}
```

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=Rule_Engine_Globals). Note that a global definition cannot be edited or deleted if it would invalidate existing rules (generally, the global should be unreferenced first).