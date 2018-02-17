<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/store/sales
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Store_Sales
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates

The Store Sale Service allows you to define sale prices for individual items, tagged items, or vendors. 

<blockquote>

**URI:** /store/sales

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** [Additional Properties][additional_properties], [Templates][templates]

**Prerequisites:** None

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Store Sale Breakdown](#store_sale_breakdown)
* [Basic Examples](#basic_examples)
  * [Creating a Store Sale](#creating_a_store_sale)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="store_sale_breakdown"></a>Store Sale Breakdown

Sales are given a start and end time in which an item, specific tagged items, or even a vendor's entire collection can be discounted.  

The store sale model and endpoints for store sale retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Store_Sales).

You can also perform store sale management in the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under Store > Sales.

## <a name="basic_examples"></a>Basic Examples

### <a name="creating_a_store_sale"></a>Creating a Store Sale

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Store_Sales/createCatalogSale)

In this example we discount item 2 (gear) at 3% off if purchased between 1518757200 (Feb 16th) and 1519189200 (Feb 21st)

`POST [YOUR_URL]/store/sales`

request body:

```javascript
{
	"currency_code": "USD",
	"discount_value": 0.03,
	"discount_type": "percentage",
	"item": 2,
	"name": "Gear Sale",
	"sale_end_date": 1519189200,
	"sale_start_date": 1518757200,
	"type": "item",
	"short_description": "This is a sale for a gear."
}
```

response:

```javascript
{
    "id": 3,
    "name": "Gear Sale",
    "short_description": "This is a sale for a gear.",
    "long_description": null,
    "item": 2,
    "vendor": null,
    "tag": null,
    "discount_value": 0.03,
    "discount_type": "percentage",
    "currency_code": "USD",
    "sale_start_date": 1518757200,
    "sale_end_date": 1519189200
}
```

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=Store_Sales).