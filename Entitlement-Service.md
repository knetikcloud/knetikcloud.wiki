<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/entitlements
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Users_Inventory
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates


The Entitlement Service lets you create an item that isn't purchaseable. 

<blockquote>

**URI:** /entitlements

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** [Additional Properties][additional_properties], [Templates][templates]

**Prerequisites:** None

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [REPLACE_CAPITALIZED_NAME Breakdown](#entitlement_breakdown)
* [Basic Examples](#basic_examples)
  * [Creating a Entitlement](#creating_an_entitlement)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="entitlement_breakdown"></a>Entitlement Breakdown

An entitlement item is an item that a user may only earn and not purchase.  If you want to reward a user with a special item based on something they accomplish within the system (increased a level, won a game, etc) and you don't want this reward to be bought, you'll want to use an entitlement item.

The entitlement model and endpoints for entitlement retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Users_Inventory).

You can also perform REPLACE_UNCAPITALIZED_NAME management in the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under Objects > Entitlements.

## <a name="basic_examples"></a>Basic Examples

### <a name="creating_an_entitlement"></a>Creating an Entitlement Item

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Users_Inventory/createEntitlementItem)

`POST [YOUR_URL]/entitlements`

request body:

```javascript
{
	"behaviors": [],
	"name": "Gadget 1",
	"shipping_tier": 0,
	"unique_key": "gadget_1",
	"type_hint": "entitlement",
	"properties": {
		"_thumbnail": {
			"type": "image",
			"url": ""
		}
	}
}
```

response:

```javascript
{
	"id": 11,
	"name": "Gadget 1",
	"short_description": "",
	"long_description": "",
	"sort": 500,
	"created_date": 1519143171,
	"updated_date": 1519143171,
	"type_hint": "entitlement",
	"unique_key": "gadget_1",
	"behaviors": [],
	"tags": [],
	"category": null,
	"template": null,
	"additional_properties": {}
}
```

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=Users_Inventory).