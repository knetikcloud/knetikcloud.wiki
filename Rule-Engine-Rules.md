<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/bre/rules
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Rule_Engine_Rules
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates


Rules are an element of the [Rule Engine](https://github.com/knetikcloud/knetikcloud/wiki/Rule-Engine) that combine a [Trigger](https://github.com/knetikcloud/knetikcloud/wiki/Rule-Engine-Triggers) and one or more [Actions](https://github.com/knetikcloud/knetikcloud/wiki/Rule-Engine-Actions) to add logic to existing systems.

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
  * [Adding a condition](#adding_a_condition)
  * [Adding an action](#adding_an_action)
  * [Creating a rule via api](#creating_a_rule_via_api)
  * [Disabling a rule](#disabling_a_rule)


## <a name="general_walkthrough"></a>General Walkthrough

### <a name="rule_breakdown"></a>Rule Breakdown

Rules are defined by a single trigger, an optional condition and one or more actions. When an event occurs for the trigger the condition is check and, if it passes, the actions are carried out. Rules are generally created via the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under Rule Engine > Rules. The breadth of what can be done with rules is expansive as it is a major point of customization. One can even have a rule call to any other cloud service to chain together systems for custom logic.

 The rule maps data from the trigger's parameters, constant values, [Globals](https://github.com/knetikcloud/knetikcloud/wiki/Rule-Engine-Globals) and operations to the condition tests and the action variables. As an example the "Add to Wallet Action", which adds virtual currency to a user's wallet, takes a user, currency type, quantity and details. One could map a user mentioned in the trigger, a constant currency type, get a quantity from a global, and concatenate together a details string from constants and trigger parameters.

The rule model and endpoints for rule retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Rule_Engine_Rules).

## <a name="basic_examples"></a>Basic Examples

### <a name="creating_a_rule"></a>Creating a Rule

To create a new rule, go to the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under Rule Engine > Rules and click "Add New" in the top right. First fill in basic info like the rule's name and when it will be active (leave start and end blank for a permanent rule).

![](https://github.com/knetikcloud/knetikcloud/blob/master/images/rules-engine/choose-trigger.png?raw=true)

Select a trigger from the list. This will be the event in the system that will cause your rule to run. Here we select "Device Added" to run this rule when a new device is added to the system.

You can then optionally add a "condition" to limit when the rule executes. You must also add at least one "action".


### <a name="adding_a_condition"></a>Adding a Condition

Conditions limit when a rule will run.

![](https://github.com/knetikcloud/knetikcloud/blob/master/images/rules-engine/add-condition-1.png?raw=true)

Click on the edit icon on the condition. You will be presented with a few different ways to resolve the "boolean" type. 

![](https://github.com/knetikcloud/knetikcloud/blob/master/images/rules-engine/add-condition-2.png?raw=true)

For a condition, you will want to select "Operations" and then "Predicate Operators". This will present you with a list of operators that resolve to a true/false. The rule will run when the result is a "true".

![](https://github.com/knetikcloud/knetikcloud/blob/master/images/rules-engine/predicate-operations.png?raw=true)

In this example we will select "contains". This will return us to the main screen and we will now need to tell the system what string we are checking and what sub-string to inspect it for.

![](https://github.com/knetikcloud/knetikcloud/blob/master/images/rules-engine/predicate-contains-1.png?raw=true)

Select the first variable "string" to choose the string to be inspected. This will bring back up the type selection and this time we will use an "Event Property". This means selecting some of the data from the trigger which will be provided each time the event occurs.

![](https://github.com/knetikcloud/knetikcloud/blob/master/images/rules-engine/parameter.png?raw=true)

This gives us a list of parameters of the appropriate type that the trigger provides. Select the one you want. In this example, we will use the "device.os" parameter.

![](https://github.com/knetikcloud/knetikcloud/blob/master/images/rules-engine/predicate-contains-2.png?raw=true)

The selected parameter will be displayed in place, and now we can choose the "sequence" string to search for. This time, selecting a "Constant".

![](https://github.com/knetikcloud/knetikcloud/blob/master/images/rules-engine/constant.png?raw=true)

The dialog box for a constant allows one to simply enter the value to use each time. Here we enter the word "android".

![](https://github.com/knetikcloud/knetikcloud/blob/master/images/rules-engine/predicate-contains-3.png?raw=true)

Now this simple condition is complete. When a new device is created, this rule will only run if the device's "os" field contains the word "android".


### <a name="adding an action"></a>Adding an Action

Actions are the effects that a rule has.

![](https://github.com/knetikcloud/knetikcloud/blob/master/images/rules-engine/add-action-1.png?raw=true)

Click on "Add an action".

![](https://github.com/knetikcloud/knetikcloud/blob/master/images/rules-engine/add-action-2.png?raw=true)

Choose an action from the list.

![](https://github.com/knetikcloud/knetikcloud/blob/master/images/rules-engine/add-action-3.png?raw=true)

The action parameters will appear. All of the non optional parameters must be filled in in the same way that the condition was filled in above, using any combination of constants, parameters, operations and globals.

![](https://github.com/knetikcloud/knetikcloud/blob/master/images/rules-engine/add-action-4.png?raw=true)

This example nests operations to get a random number from 0-2 and then add 1. Our completed rule here will award 1-3 copies of the store item with the unique key "gear" to give to the user with id 1 (admin). It does this every time anyone creates a device with an os that contains the word "android". Once finished you can add more actions to be executed in sequence, or finish and save the rule.


### <a name="creating_a_rule_via_api"></a>Creating a Rule Via API

[API Documentation](Rule_Engine_Rules/createBRERule)

The admin pages provide a friendly way to create rules. They can, however, be created through the API if needed.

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
