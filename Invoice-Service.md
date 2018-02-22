<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/invoices
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=REPLACE_SWAGGER_REF
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates

The Invoice Service lets you create an invoice for a shopping cart of physical or virtual items. 

<blockquote>

**URI:** /invoices

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** None

**Prerequisites:** [Shopping Cart Service](https://github.com/knetikcloud/knetikcloud/wiki/Shopping-Cart-Service)

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Invoice Breakdown](#invoice_breakdown)
* [Basic Examples](#basic_examples)
  * [Creating an invoice](#creating_an_invoice)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="invoice_breakdown"></a>Invoice Breakdown

An invoice is a list of items selected, with a statement of the sum due for these items.  Once an invoice is created for a shopping cart, it can then be be used with a [payment method](https://github.com/knetikcloud/knetikcloud/wiki/Payments-Service) to complete the purchase.  Once the total sum is zero, the items will be rewarded to the user.

The invoice model and endpoints for invoice retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Invoices).

You can also perform basic invoice management in the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under Store > Orders.

## <a name="basic_examples"></a>Basic Examples

### <a name="creating_an_invoice"></a>Creating an Invoice

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Invoices/createInvoice)

Note: Generating an invoice requires a [cart GUID](https://github.com/knetikcloud/knetikcloud/wiki/Shopping-Cart-Service).  In this example, we have a cart with 2 purchases of the same item.  

`POST [YOUR_URL]/invoices`

request body:

```javascript
{
  "cart_guid": "5a8f19e219b9627a2ff02818"
}
```

response:

```javascript
[
    {
        "sort": 0,
        "created_date": 1519330276,
        "updated_date": 1519330276,
        "user": {
            "id": 1,
            "display_name": "admin",
            "avatar_url": null,
            "username": "admin"
        },
        "remaining_balance": 10.4,
        "phone": null,
        "name_prefix": null,
        "items": [
            {
                "id": 1,
                "item_id": 2,
                "invoice_id": 1,
                "sku": "blue_gear",
                "qty": 2,
                "item_name": "Gear",
                "type_hint": "item",
                "sku_description": "This is a blue gear.",
                "current_fulfillment_status": "unfulfilled",
                "total_price": 10.4,
                "original_total_price": 10.4,
                "unit_price": 5.2,
                "system_price": 5.2,
                "original_unit_price": 5.2,
                "bundle_sku": null,
                "sale_name": null
            }
        ],
        "id": 1,
        "vendor_id": 2,
        "vendor_name": "RedWidget",
        "parent_invoice_id": null,
        "current_payment_status": "new",
        "cart_id": "5a8f19e219b9627a2ff02818",
        "subtotal": 10.4,
        "fed_tax": 0,
        "state_tax": 0,
        "shipping": 0,
        "discount": 0,
        "grand_total": 10.4,
        "currency": "USD",
        "shipping_full_name": null,
        "email": null,
        "shipping_address1": null,
        "shipping_address2": null,
        "shipping_state_name": null,
        "shipping_city_name": null,
        "shipping_postal_code": null,
        "shipping_country_name": null,
        "billing_full_name": "Default Admin",
        "billing_address1": null,
        "billing_address2": null,
        "billing_state_name": null,
        "billing_city_name": null,
        "billing_postal_code": null,
        "billing_country_name": null,
        "current_fulfillment_status": "unfulfilled",
        "invoice_number": "KN-1-0",
        "phone_number": null,
        "order_notes": null,
        "external_ref": null,
        "payment_method_id": null
    }
]
```

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=Invoices).