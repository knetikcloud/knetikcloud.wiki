<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/users/USER_ID/wallets
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Payments_Wallets
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates


Wallets hold currency for users to spend.  

<blockquote>

**URI:** /users/USER_ID/wallets

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** None

**Prerequisites:** [Currencies](https://github.com/knetikcloud/knetikcloud/wiki/Currencies-Service)

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Wallet Breakdown](#wallet_breakdown)
* [Basic Examples](#basic_examples)
  * [Viewing balances](#viewing_balances)
  * [Selling currency](#selling_currency)
  * [Altering a wallet](#altering_a_wallet)
  * [Awarding currency](#awarding_currency)
  * [Spending currency](#spending_currency)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="wallet_breakdown"></a>Wallet Breakdown

Each user can have a wallet for the system default currency, as well as one for each Virtual Currency. Money can be added to the wallets in a number of ways, and decreased/spent as well.

The wallet model and endpoints for wallet retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Payments_Wallets).

You can also perform wallet management in the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under Users > Users.

## <a name="basic_examples"></a>Basic Examples

### <a name="viewing_balances"></a>Viewing Balances

A user or admin can retrieve the balances of their wallets via the API. Other endpoints allow retrieving a single wallet by currency, transaction information or wallets for all users. Note that wallets that have never been touched may be omitted from the list.

[API Documentation](Payments_Wallets/getUserWallets)

`GET [YOUR_URL]/users/3/wallets`

response:

```javascript
[
    {
        "id": 1,
        "balance": 0,
        "currency_name": "Gold",
        "code": "GOL",
        "user_id": 3
    },
    {
        "id": 2,
        "balance": 0,
        "currency_name": "Silver",
        "code": "SIL",
        "user_id": 3
    },
    {
        "id": 10,
        "balance": 4.8,
        "currency_name": "US Dollar",
        "code": "USD",
        "user_id": 3
    }
]
```

### <a name="selling_currency"></a>Selling currency

To "sell" currency to your users, create one or more [Store Item](https://github.com/knetikcloud/knetikcloud/wiki/Store-Service) and set their price on the SKU (does not need to match the amount or currency type they will get in their wallet). Add the "Fulfillable" behavior with the type of "wallet" and the "Spendable" behavior with the currency type and amount that will be given. Remember that you are limited to only the currency you have set as a default, and any virtual currencies you have created.

Users can then purchase this item as normal and once paid it will be fulfilled by adding the currency configured in the Spendable behavior to their wallet.

### <a name="altering_a_wallet"></a>Altering a Wallet

Admins can directly alter the contents of user wallets if given "WALLETS_ADMIN" permission via the user's details in the Admin Panel. Additionally, funds can be added or removed via the API with that same permission (negative delta to remove). The "reason" field allows for explaining the reason for the change and may appear later in transaction information. The "type" field is loose but can be used to filter transactions later. The return is the transaction, which will be negative for funds gained by the user and positive for their "payments", while "balance" will give the final result balance.

[API Documentation](Payments_Wallets/updateWalletBalance)

`POST [YOUR_URL]/users/3/wallets/USD/balance`

request body:

```javascript
{
  "delta": 10,
  "reason": "Tip for a cool guy",
  "type": "tip"
}
```

response:

```javascript
{
    "id": 4,
    "invoice_id": null,
    "type": "tip",
    "value": -10,
    "details": "Tip for a cool guy",
    "create_date": 1520278990,
    "currency_code": "USD",
    "type_hint": "wallet_transaction",
    "transaction_id": null,
    "response": null,
    "is_refunded": false,
    "source": "digital",
    "successful": true,
    "wallet_id": 10,
    "balance": 10,
    "user": {
        "id": 3,
        "display_name": "Red Widget User 1",
        "avatar_url": null,
        "username": "redwidgetuser1"
    }
}
```

### <a name="awarding_currency"></a>Awarding Currency

Users can also be given currency for their wallet by internal automated systems. Specifically, see [Rewards](https://github.com/knetikcloud/knetikcloud/wiki/Rewards-Service) for a simple way to award user that win games. Also, see the [Rules Engine](https://github.com/knetikcloud/knetikcloud/wiki/Rule-Engine) to build highly customizable rules that can give currency in a wide range of situations.

### <a name="spending_currency"></a>Spending Currency

Users can spend their currency to pay for [Invoices](https://github.com/knetikcloud/knetikcloud/wiki/Invoice-Service) via the [Payment Service](https://github.com/knetikcloud/knetikcloud/wiki/Payment-Service). There is a standard Payment Method shared by all users for "wallet" payments. See the payment service for details on how to use it.