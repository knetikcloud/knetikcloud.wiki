<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/carts
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Store_Shopping_Carts
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates

The Shopping Cart Service allows you to add physical/virtual items to a cart for purchase.

<blockquote>

**URI:** /carts

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** None

**Prerequisites:** None

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Shopping Cart Breakdown](#shopping cart_breakdown)
* [Basic Examples](#basic_examples)
  * [Creating a Shopping Cart](#creating_a_shopping cart)
  * [Adding Items to a Shopping Cart](#adding_items_to_a_shopping cart)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="shopping cart_breakdown"></a>Shopping Cart Breakdown

A shopping cart is much like a physical shopping cart at a grocery store; it's your running collection of items until you are ready to purchase them.  Note that a cart supports one currency only; if you create a cart that supports USD (US Dollars), all the items in your cart must be purchasable in USD.

The shopping cart model and endpoints for shopping cart retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Store_Shopping_Carts).

## <a name="basic_examples"></a>Basic Examples

### <a name="creating_a_shopping cart"></a>Creating a Shopping Cart

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Store_Shopping_Carts/createCart)

Creating a cart returns a shopping cart GUID.  You can then use this GUID to add items to your cart and create an [invoice](https://github.com/knetikcloud/knetikcloud/wiki/Invoice-Service).

`POST [YOUR_URL]/carts?currency_code=USD`

response:

```javascript
"5a8f19e219b9627a2ff02818"
```

### <a name="adding_items_to_a_shopping cart"></a>Adding Items to a Shopping Cart

In this example, we have already created a store item with a SKU of "blue_gear" and are using the cart GUID we created in the previous example.  We are adding two blue gears to the cart.

`POST [YOUR_URL]/carts/5a8f19e219b9627a2ff02818/items`

request body:

```javascript
{
  "catalog_sku": "blue_gear",
  "quantity": 2
}
```

response:

`200 OK`

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=Store_Shopping_Carts).