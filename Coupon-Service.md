<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/store/coupons
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Store_Coupons
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates

The Store Coupon Service allows you to add coupons to a purchase for a discount on the overall price.

<blockquote>

**URI:** /store/coupons

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** [Additional Properties][additional_properties], [Templates][templates]

**Prerequisites:** None

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Store Coupon Breakdown](#store_coupon_breakdown)
* [Basic Examples](#basic_examples)
  * [Creating a Store Coupon](#creating_a_store_coupon)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="store_coupon_breakdown"></a>Store Coupon Breakdown

Coupons are discounts on store item purchases.  They can be set to discount a fixed amount or a percentage off, for either an item or for the final total of all cart items.  

The store coupon model and endpoints for store coupon retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Store_Coupons).

You can also perform store coupon management in the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under Store > Coupons.

## <a name="basic_examples"></a>Basic Examples

### <a name="creating_a_store_coupon"></a>Creating a Store Coupon

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Store_Coupons/createCouponItem)

`POST [YOUR_URL]/store/coupons`

request body:

```javascript
{
  "name": "Gear Coupon",
  "short_description": "This is a gear coupon.",
  "type_hint": "coupon_item",
  "unique_key": "gear_10_percent_off",
  "displayable": true,
  "shipping_tier": 0,
  "skus": [
    {
      "currency_code": "USD",
      "description": "This coupon gives you 10% off for all gears.",
      "original_price": 0,
      "published": true,
      "sku": "string"
    }
  ],
  "vendor_id": 2,
  "coupon_type_hint": "coupon_single_item",
  "discount_type": "percentage",
  "discount_value": 0.1,
  "exclusive": false
}
```

response:

```javascript
{
    "id": 5,
    "name": "Gear Coupon",
    "short_description": "This is a gear coupon.",
    "long_description": "",
    "sort": 500,
    "created_date": 1518847620,
    "updated_date": 1518847620,
    "type_hint": "coupon_item",
    "unique_key": "gear_10_percent_off",
    "behaviors": [],
    "tags": [],
    "category": null,
    "template": null,
    "additional_properties": {},
    "geo_policy_type": null,
    "geo_country_list": [],
    "skus": [
        {
            "sku": "string",
            "original_price": 0,
            "price": 0,
            "sale_name": null,
            "sale_id": null,
            "description": "This coupon gives you 10% off for all gears.",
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
    "coupon_type_hint": "coupon_single_item",
    "exclusive": false,
    "self_exclusive": false,
    "discount_value": 0.1,
    "discount_type": "percentage",
    "discount_max": null,
    "discount_min_cart_value": null,
    "max_quantity": null,
    "item_id": null,
    "valid_for_tags": []
}
```

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=Store_Coupons).