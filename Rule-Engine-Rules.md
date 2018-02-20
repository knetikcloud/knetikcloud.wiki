<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/bre/rules
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Rule_Engine_Rules
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates


Rules are an element of the [Rules Engine](https://github.com/knetikcloud/knetikcloud/wiki/Rules-Engine) that combine a [Trigger](https://github.com/knetikcloud/knetikcloud/wiki/Rule-Engine-Triggers) and one or more [Actions](https://github.com/knetikcloud/knetikcloud/wiki/Rule-Engine-Actions) to add logic to existing systems.

<blockquote>

**URI:** /bre/rules

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** [Additional Properties][additional_properties], [Templates][templates]

**Prerequisites:** None

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Rule Breakdown](#rule_breakdown)
* [Basic Examples](#basic_examples)
  * [Creating a rule](#creating_a_rule)
  * [Disabling a rule](#disabling_a_rule)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="rule_breakdown"></a>Rule Breakdown

Rules are defined by a single trigger, an optional condition and one or more actions. When an event occurs for the trigger the condition is check and, if it passes, the actions are carried out. Rules are generally created via the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under Rule Engine > Rules. The breadth of what can be done with rules is expansive as it is a major point of customization. One can even have a rule call to any other cloud service to chain together systems for custom logic.

 The rule maps data from the trigger's parameters, constant values, [Globals](https://github.com/knetikcloud/knetikcloud/wiki/Rule-Engine-Globals) and operations to the condition tests and the action variables. As an example the "Add to Wallet Action", which adds virtual currency to a user's wallet, takes a user, currency type, quantity and details. One could map a user mentioned in the trigger, a constant currency type, get a quantity from a global, and concatenate together a details string from constants and trigger parameters.

The rule model and endpoints for rule retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Rule_Engine_Rules).

## <a name="basic_examples"></a>Basic Examples

### <a name="creating_a_rule"></a>Creating a Rule

[API Documentation](Rule_Engine_Rules/createBRERule)

The admin pages provide a friendly way to create rules. They can, however, be created programmatically if needed.

`POST [YOUR_URL]/bre/rules`

request body:

```javascript
{
    "name": "Starter Cash",
    "description": "Give initial funds to new users if they are not bozo.",
    "start_date": null,
    "end_date": null,
    "event_name": "register_user",
    "condition": {
        "type": "predicate",
        "op": "NE",
        "args": [
            {
                "type": "parameter",
                "of": "string",
                "value": "username"
            },
            {
                "type": "constant",
                "value_type": "string",
                "value": "bozo"
            }
        ]
    },
    "actions": [
        {
            "mapping": {
                "user": {
                    "type": "parameter",
                    "of": "user",
                    "value": "id"
                },
                "quantity": {
                    "type": "constant",
                    "value_type": "integer",
                    "value": "10"
                },
                "currency": {
                    "type": "constant",
                    "value_type": "currency",
                    "value": "GOL"
                },
                "details": {
                    "type": "constant",
                    "value_type": "string",
                    "value": "Initial funds for new user"
                }
            },
            "type": "Add to Wallet Action"
        }
    ],
    "enabled": true,
    "sort": 500
}
```

response:

```javascript
{
    "id": "7d77894f-ee36-4989-9430-40b81d4a6cc1",
    "name": "Starter Cash",
    "description": "Give initial funds to new users if they are not bozo.",
    "start_date": null,
    "end_date": null,
    "event_name": "register_user",
    "condition": {
        "type": "predicate",
        "op": "NE",
        "supported_operators": null,
        "args": [
            {
                "type": "parameter",
                "of": "string",
                "value": "username",
                "definition": "An expression that resolves to a value of the event/trigger property at runtime. You must provide the expected type of the data in the 'of' field. the 'value' field is the name of the property to resolve to. (Ex: {value: 'owner', 'of: 'user'} will extract the value of the 'owner' field in the event, and it's a user type"
            },
            {
                "type": "constant",
                "value_type": "string",
                "value": "bozo",
                "definition": "An expression that is already resolved, a basic simple value. Examples of use include referencing other objects when binding to actions parameters, or as a hard-coded value inside a condition (i.e: user ID == 5)"
            }
        ],
        "return_type": "boolean",
        "definition": "An operation that resolves to a boolean (true/false) value. These operations are mainly used in rule conditions but can also be bound to actions requiring boolean values. You can get a list of available predicate operations with the GET /operations?filterByReturnType=boolean endpoint"
    },
    "condition_text": "username != bozo",
    "actions": [
        {
            "mapping": {
                "user": {
                    "type": "parameter",
                    "of": "user",
                    "value": "id",
                    "definition": "An expression that resolves to a value of the event/trigger property at runtime. You must provide the expected type of the data in the 'of' field. the 'value' field is the name of the property to resolve to. (Ex: {value: 'owner', 'of: 'user'} will extract the value of the 'owner' field in the event, and it's a user type"
                },
                "quantity": {
                    "type": "constant",
                    "value_type": "integer",
                    "value": 10,
                    "definition": "An expression that is already resolved, a basic simple value. Examples of use include referencing other objects when binding to actions parameters, or as a hard-coded value inside a condition (i.e: user ID == 5)"
                },
                "currency": {
                    "type": "constant",
                    "value_type": "currency",
                    "value": "GOL",
                    "definition": "An expression that is already resolved, a basic simple value. Examples of use include referencing other objects when binding to actions parameters, or as a hard-coded value inside a condition (i.e: user ID == 5)"
                },
                "details": {
                    "type": "constant",
                    "value_type": "string",
                    "value": "Initial funds for new user",
                    "definition": "An expression that is already resolved, a basic simple value. Examples of use include referencing other objects when binding to actions parameters, or as a hard-coded value inside a condition (i.e: user ID == 5)"
                }
            },
            "type": "Add to Wallet Action"
        }
    ],
    "enabled": true,
    "system_rule": false,
    "sort": 500,
    "evaluation_count": 0,
    "run_count": 0
}
```

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=Rule_Engine_Rules).

### <a name="disabling_a_rule"></a>Disabling a Rule

[API Documentation](Rule_Engine_Rules/setBRERule)

The system comes with a number of default "system" rules. Each can be disabled if desired.

`PUT [YOUR_URL]/bre/rules/7d77894f-ee36-4989-9430-40b81d4a6cc1/enabled`

request body:

```javascript
{
    "value": false
}
```

response:

```javascript
null
```
