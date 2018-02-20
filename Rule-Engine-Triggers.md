<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/bre/triggers
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Rule_Engine_Triggers
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates
[rules_engine]: https://github.com/knetikcloud/knetikcloud/wiki/Rules-Engine


Triggers are an element of the [Rules Engine][rules_engine] which define the events that occur in the system that rules may act upon.

<blockquote>

**URI:** /bre/triggers

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** None

**Prerequisites:** None

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Trigger Breakdown](#trigger_breakdown)
* [Basic Examples](#basic_examples)
  * [Creating a trigger](#creating_a_trigger)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="trigger_breakdown"></a>Trigger Breakdown

Triggers define an event that occurs in the system. It consists of a unique event_name and a list of parameters that define the relevant data that the events will include. The system comes with a large number of predefined system triggers that will be fired automatically when the time comes. Additional custom triggers can be added through the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under Rule Engine > Triggers, but must be fired through an external call with the relevant data.

Each parameter to a trigger has a "type". The types have a base (integer, string, etc) that indicates the data type to send, but types categorize further to prevent mismatch. Some types also correspond to a resource and if included the sub-properties will be automatically listed afterwards (e.g. user.username, user.email, etc). The sub properties need not be sent when firing a [Rule Engine Event](https://github.com/knetikcloud/knetikcloud/wiki/Rule-Engine-Events).

The trigger model and endpoints for trigger retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Rule_Engine_Triggers).

## <a name="basic_examples"></a>Basic Examples

### <a name="creating_a_trigger"></a>Creating a Trigger

[API Documentation](Rule_Engine_Triggers/createBRETrigger)

`POST [YOUR_URL]/bre/triggers`

request body:

```javascript
{
  "event_name": "widget_spun",
  "trigger_name": "Widget Spun",
  "trigger_description": "Fired when a user spins a widget",
  "parameters": [
    {
      "name": "spinner",
      "optional": false,
      "type": "user"
    },
    {
      "name": "widget",
      "optional": false,
      "type": "string"
    },
    {
      "name": "clockwise",
      "optional": false,
      "type": "boolean"
    }
  ],
  "tags": [
    "widget", "rotation"
  ]
}
```

response:

```javascript
{
    "event_name": "widget_spun",
    "system_trigger": false,
    "category": "custom",
    "trigger_name": "Widget Spun",
    "trigger_description": "Fired when a user spins a widget",
    "parameters": [
        {
            "name": "spinner",
            "type": "user",
            "optional": false,
            "implicit": false
        },
        {
            "name": "spinner.additional_properties",
            "type": "map",
            "optional": true,
            "implicit": true
        },
        {
            "name": "spinner.address",
            "type": "string",
            "optional": true,
            "implicit": true
        },
        {
            "name": "spinner.address2",
            "type": "string",
            "optional": true,
            "implicit": true
        },
        {
            "name": "spinner.avatar_url",
            "type": "string",
            "optional": true,
            "implicit": true
        },
        {
            "name": "spinner.children",
            "type": "list",
            "optional": true,
            "implicit": true
        },
        {
            "name": "spinner.city",
            "type": "string",
            "optional": true,
            "implicit": true
        },
        {
            "name": "spinner.country_code",
            "type": "string",
            "optional": true,
            "implicit": true
        },
        {
            "name": "spinner.currency_code",
            "type": "string",
            "optional": true,
            "implicit": true
        },
        {
            "name": "spinner.date_of_birth",
            "type": "date",
            "optional": true,
            "implicit": true
        },
        {
            "name": "spinner.description",
            "type": "string",
            "optional": true,
            "implicit": true
        },
        {
            "name": "spinner.display_name",
            "type": "string",
            "optional": true,
            "implicit": true
        },
        {
            "name": "spinner.email",
            "type": "string",
            "optional": true,
            "implicit": true
        },
        {
            "name": "spinner.first_name",
            "type": "string",
            "optional": true,
            "implicit": true
        },
        {
            "name": "spinner.fullname",
            "type": "string",
            "optional": true,
            "implicit": true
        },
        {
            "name": "spinner.gender",
            "type": "string",
            "optional": true,
            "implicit": true
        },
        {
            "name": "spinner.id",
            "type": "integer",
            "optional": true,
            "implicit": true
        },
        {
            "name": "spinner.language_code",
            "type": "string",
            "optional": true,
            "implicit": true
        },
        {
            "name": "spinner.last_activity",
            "type": "date",
            "optional": true,
            "implicit": true
        },
        {
            "name": "spinner.last_name",
            "type": "string",
            "optional": true,
            "implicit": true
        },
        {
            "name": "spinner.last_updated",
            "type": "date",
            "optional": true,
            "implicit": true
        },
        {
            "name": "spinner.member_since",
            "type": "date",
            "optional": true,
            "implicit": true
        },
        {
            "name": "spinner.mobile_number",
            "type": "string",
            "optional": true,
            "implicit": true
        },
        {
            "name": "spinner.parents",
            "type": "list",
            "optional": true,
            "implicit": true
        },
        {
            "name": "spinner.password",
            "type": "string",
            "optional": true,
            "implicit": true
        },
        {
            "name": "spinner.postal_code",
            "type": "string",
            "optional": true,
            "implicit": true
        },
        {
            "name": "spinner.state",
            "type": "string",
            "optional": true,
            "implicit": true
        },
        {
            "name": "spinner.tags",
            "type": "list",
            "optional": true,
            "implicit": true
        },
        {
            "name": "spinner.template",
            "type": "string",
            "optional": true,
            "implicit": true
        },
        {
            "name": "spinner.timezone_code",
            "type": "string",
            "optional": true,
            "implicit": true
        },
        {
            "name": "spinner.username",
            "type": "string",
            "optional": true,
            "implicit": true
        },
        {
            "name": "widget",
            "type": "string",
            "optional": false,
            "implicit": false
        },
        {
            "name": "clockwise",
            "type": "boolean",
            "optional": false,
            "implicit": false
        }
    ],
    "tags": [
        "widget",
        "rotation"
    ]
}
```

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=Rule_Engine_Triggers).