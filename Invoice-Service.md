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

## <a name="basic_examples"></a>Basic Examples

### <a name="creating_an_invoice"></a>Creating an Invoice

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Invoices/createInvoice)

Note: Generating an invoice requires a [cart GUID](https://github.com/knetikcloud/knetikcloud/wiki/Shopping-Cart-Service).  

`POST [YOUR_URL]/invoices`

request body:

```javascript
{
  EXAMPLE REQUEST
}
```

response:

```javascript
{
    EXAMPLE RESPONSE
}
```

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=Invoices).