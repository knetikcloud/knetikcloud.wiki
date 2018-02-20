<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/store/bundles
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Store_Bundles
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates

The Store Bundle Service allows you to group items together as one item. 

<blockquote>

**URI:** /store/bundles

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** [Additional Properties][additional_properties], [Templates][templates]

**Prerequisites:** None

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Store Bundle Breakdown](#store_bundle_breakdown)
* [Basic Examples](#basic_examples)
  * [Creating a Store Bundle](#creating_a_store_bundle)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="store_bundle_breakdown"></a>Store Bundle Breakdown

By setting up bundle items, the store owner can apply discounts for rewarded customers for purchasing a block of items.

The store bundle model and endpoints for store bundle retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Store_Bundles).

You can also perform store bundle management in the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under Store > Bundles.

## <a name="basic_examples"></a>Basic Examples

### <a name="creating_a_store_bundle"></a>Creating a Store Bundle

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Store_Bundles/createBundleItem)

`POST [YOUR_URL]/store/bundles`

request body:

```javascript
{
	"behaviors": [],
	"bundled_skus": [
        {
            "sku": "yellow_gear",
            "quantity": 1,
            "price_override": 3.33
        },
        {
            "sku": "blue_gear",
            "quantity": 1,
            "price_override": 5.2
        }
    ],
	"displayable": true,
	"geo_country_list": [],
	"name": "Gear Bundle",
	"shipping_tier": 0,
	"skus": [{
		"sku": "gear_bundle",
		"published": true,
		"original_price": 8.53,
		"currency_code": "USD",
		"description": "<p>This is a gear bundle.</p>\n"
	}],
	"tags": [],
	"unique_key": "gear_bundle",
	"type_hint": "bundle_item",
	"vendor_id": 2
}
```

response:

```javascript
{
    "id": 7,
    "name": "Gear Bundle",
    "short_description": "",
    "long_description": "",
    "sort": 500,
    "created_date": 1518848830,
    "updated_date": 1518848830,
    "type_hint": "bundle_item",
    "unique_key": "gear_bundle",
    "behaviors": [],
    "tags": [],
    "category": null,
    "template": null,
    "additional_properties": {
        "_thumbnail": {
            "type": "image",
            "url": "",
            "description": null,
            "file_type": null,
            "crc": null
        }
    },
    "geo_policy_type": null,
    "geo_country_list": [],
    "skus": [
        {
            "sku": "gear_bundle",
            "original_price": 8.53,
            "price": 8.53,
            "sale_name": null,
            "sale_id": null,
            "description": "<p>This is a gear bundle.</p>\n",
            "inventory": null,
            "currency_code": "USD",
            "min_inventory_threshold": null,
            "start_date": null,
            "stop_date": null,
            "published": true,
            "additional_properties": {},
            "not_displayable": false,
            "not_available": false
        }
    ],
    "shipping_tier": 0,
    "vendor_id": 2,
    "displayable": true,
    "store_start": null,
    "store_end": null,
    "bundled_skus": [
        {
            "sku": "yellow_gear",
            "quantity": 1,
            "price_override": 3.33
        },
        {
            "sku": "blue_gear",
            "quantity": 1,
            "price_override": 5.2
        }
    ]
}
```

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=Store_Bundles).