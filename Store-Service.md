<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/store/items
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Store
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates

The Store Service lets you create physical/virtual items to display and sell.

<blockquote>

**URI:** /store/items

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** [Additional Properties][additional_properties], [Templates][templates]

**Prerequisites:** None

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Store Item Breakdown](#store_item_breakdown)
* [Basic Examples](#basic_examples)
  * [Creating a Store Item](#creating_a_store_item)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="store_item_breakdown"></a>Store Item Breakdown

Store items are physical or virtual items you create to sell to customers with real or virtual money.  Items are assigned a vendor, at least one SKU, a currency, an amount, and a price.

The store item model and endpoints for store item retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Store).

You can also perform store item management in the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under Store > Items.

## <a name="basic_examples"></a>Basic Examples

### <a name="creating_a_store_item"></a>Creating a Store Item

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Store/createStoreItem)

In this example, we will create a store item (gear) with two different versions of it, a yellow gear and a blue gear, both with different costs per item and inventory amount.  We are currently using a different vendor than the default vendor of Knetik.  You can (and should) [create your own vendor](https://github.com/knetikcloud/knetikcloud/wiki/Vendor-Service).

`POST [YOUR_URL]/store/items`

request body:

```javascript
{
  "name": "Gear",
  "short_description": "This is a gear.",
  "unique_key": "gear",
  "displayable": true,
  "type_hint": "item",
  "skus": [
    {
      "currency_code": "USD",
      "description": "This is a yellow gear.",
      "inventory": 15,
      "original_price": 3.33,
      "published": true,
      "sku": "yellow_gear"
    },
    {
      "currency_code": "USD",
      "description": "This is a blue gear.",
      "inventory": 10,
      "original_price": 5.20,
      "published": true,
      "sku": "blue_gear"
    }
  ],
  "vendor_id": 2
}
```

response:

```javascript
{
    "id": 2,
    "name": "Gear",
    "short_description": "This is a gear.",
    "long_description": "",
    "sort": 500,
    "created_date": 1518841966,
    "updated_date": 1518841966,
    "type_hint": "item",
    "unique_key": "gear",
    "behaviors": [],
    "tags": [],
    "category": null,
    "template": null,
    "additional_properties": {},
    "geo_policy_type": null,
    "geo_country_list": [],
    "skus": [
        {
            "sku": "yellow_gear",
            "original_price": 3.33,
            "price": 3.33,
            "sale_name": null,
            "sale_id": null,
            "description": "This is a yellow gear.",
            "inventory": 15,
            "currency_code": "USD",
            "min_inventory_threshold": null,
            "start_date": null,
            "stop_date": null,
            "published": true,
            "additional_properties": {},
            "not_displayable": false,
            "not_available": false
        },
        {
            "sku": "blue_gear",
            "original_price": 5.2,
            "price": 5.2,
            "sale_name": null,
            "sale_id": null,
            "description": "This is a blue gear.",
            "inventory": 10,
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
    "store_end": null
}
```

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=Store).