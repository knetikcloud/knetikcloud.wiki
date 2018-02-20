<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/bre/actions
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Rule_Engine_Actions
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates


Actions are effects that [Rules](https://github.com/knetikcloud/knetikcloud/wiki/Rules-Engine-Rules) can run in response to a [Triggers](https://github.com/knetikcloud/knetikcloud/wiki/Rules-Engine-Triggers).

<blockquote>

**URI:** /bre/rules

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** None

**Prerequisites:** None

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Action  Breakdown](#action_breakdown)
* [Basic Examples](#basic_examples)
  * [Listing actions](#listing_actions)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="action_breakdown"></a>Action Breakdown

Actions are referenced in rule and found within when creating one. New actions cannot be created, but the "Post to URL" action can be used to call to any endpoint in the system or an external server as well.

The action model and endpoints for action retrieval are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Rule_Engine_Actions), in the event one wants to list available actions programmatically.

## <a name="basic_examples"></a>Basic Examples

### <a name="listing_actions"></a>Listing Actions

[API Documentation](Rule_Engine_Actions/getBREActions)

`POST [YOUR_URL]/bre/actions`

response:

```javascript
[
    {
        "name": "Add Item to User Inventory",
        "description": "Adds an item to a user's inventory",
        "variables": [
            {
                "name": "user",
                "type": "user",
                "optional": false
            },
            {
                "name": "item",
                "type": "item",
                "optional": false
            },
            {
                "name": "sku",
                "type": "catalog_sku_text",
                "optional": true
            },
            {
                "name": "quantity",
                "type": "integer",
                "optional": false
            },
            {
                "name": "invoice",
                "type": "invoice",
                "optional": true
            },
            {
                "name": "status",
                "type": "inventory_status",
                "optional": true
            }
        ],
        "category": "wallet",
        "tags": [
            "give",
            "grant"
        ]
    },
    {
        "name": "Increment Achievement Progress",
        "description": "Increments the achievement progress for the user",
        "variables": [
            {
                "name": "user",
                "type": "user",
                "optional": false
            },
            {
                "name": "achievement",
                "type": "achievement",
                "optional": false
            },
            {
                "name": "progress",
                "type": "integer",
                "optional": true
            }
        ],
        "category": "achievement",
        "tags": [
            "give",
            "award",
            "grant",
            "increase"
        ]
    },
...
]
```
