<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/currencies
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Currencies
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates

The Currency Service allows you to create real/virtual currencies for your store.

<blockquote>

**URI:** /currencies

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** None

**Prerequisites:** None

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Currency Breakdown](#currency_breakdown)
* [Basic Examples](#basic_examples)
  * [Creating a Real Currency](#creating_a_real_currency)
  * [Creating a Virtual Currency](#creating_a_virtual_currency)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="currency_breakdown"></a>Currency Breakdown

MORE DETAILED DESCRIPTION

The currency model and endpoints for currency retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Currencies).

You can also perform currency management in the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under Store > Currencies.

## <a name="basic_examples"></a>Basic Examples

### <a name="creating_a_real_currency"></a>Creating a Real Currency

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Currencies/createCurrency)

`POST [YOUR_URL]/currencies`

request body:

```javascript
{
  "active": true,
  "code": "RUS",
  "default_currency": false,
  "factor": 0.02,
  "icon": "rub",
  "name": "Russian Ruble",
  "type": "real"
}
```

response:

```javascript
{
    "code": "RUS",
    "name": "Russian Ruble",
    "factor": 0.02,
    "icon": "rub",
    "created_date": 1519834560,
    "updated_date": 1519834560,
    "active": true,
    "default_currency": false,
    "type": "real"
}
```

### <a name="creating_a_virtual_currency"></a>Creating a Virtual Currency

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Currencies/createCurrency)

`POST [YOUR_URL]/currencies`

request body:

```javascript
{
  "active": true,
  "code": "TOKEN",
  "default_currency": false,
  "factor": 0,
  "icon": "cog btn btn-warning btn-xs",
  "name": "Red Widget Tokens",
  "type": "virtual"
}
```

response:

```javascript
{
    "code": "TOKEN",
    "name": "Red Widget Tokens",
    "factor": 0,
    "icon": "cog btn btn-warning btn-xs",
    "created_date": 1519834273,
    "updated_date": 1519834273,
    "active": true,
    "default_currency": false,
    "type": "virtual"
}
```

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=Currencies).