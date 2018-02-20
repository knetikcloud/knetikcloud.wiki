<!---
This is a template for service pages. Be sure to replace the following placeholders:
REPLACE_URI
REPLACE_SWAGGER_REF
REPLACE_CAPITALIZED_NAME
REPLACE_UNCAPITALIZED_NAME
REPLACE_SWAGGER_CREATE_REF
ADMIN_LOCATION

-->
<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/subscriptions
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Store_Subscriptions
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates

The Subscription Service allows you to charge a user on a set schedule.

<blockquote>

**URI:** /subscriptions

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** [Additional Properties][additional_properties], [Templates][templates]

**Prerequisites:** None

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Subscription Breakdown](#subscription_breakdown)
* [Basic Examples](#basic_examples)
  * [Creating a subscription](#creating_a_subscription)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="subscription_breakdown"></a>Subscription Breakdown

When a user purchases a subscription, you can trigger the purchase to reward the user items and/or give them permissions to access new areas of your site.  The reverse can happen when they cancel or stop paying their subscription.  

The subscription model and endpoints for subscription retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Store_Subscriptions).

You can also perform subscription management in the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under ADMIN_LOCATION.

## <a name="basic_examples"></a>Basic Examples

### <a name="creating_a_subscription"></a>Creating a Subscription

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Store_Subscriptions/createSubscription)

`POST [YOUR_URL]/subscriptions`

request body:

```javascript
{
	"name": "RedWidget Subscription 1",
	"plans": [{
		"currency_code": "USD",
		"published": true,
		"consolidated": true,
		"billing_cycle_unit": "month",
		"billing_cycle_length": 1,
		"name": "Subscription Plan 1",
		"recurring_fee": 5,
		"initial_fee": 1,
		"reactivation_fee": 1.5,
		"late_payment_fee": 2
	}],
	"short_description": "This is our first subscription.",
	"unique_key": "redwidget_subscription_1",
	"vendor_id": 2
}
```

response:

```javascript
{
	"id": 9,
	"consolidation_day_of_month": null,
	"plans": [{
		"id": "2f426cd0-415e-40f4-b53a-8732d9272d99",
		"name": "Subscription Plan 1",
		"published": true,
		"consolidated": true,
		"currency_code": "USD",
		"start_date": null,
		"end_date": null,
		"initial_fee": 1.00,
		"first_billing_cycle_length": null,
		"first_billing_cycle_unit": null,
		"max_cycles": null,
		"migrate_to_plan": null,
		"recurring_fee": 5.00,
		"billing_cycle_length": 1,
		"billing_cycle_unit": "month",
		"min_cycles": null,
		"reactivation_fee": 1.50,
		"late_payment_fee": 2.00,
		"grace_period": 10,
		"max_bill_attempts": 3,
		"locked": false,
		"initial_sku": "REDWIDGET-SUBSCRIPTI-INITIAL-QKJQKS",
		"recurring_sku": "REDWIDGET-SUBSCRIPTI-RECURRING-MFHSTN",
		"reactivation_sku": "REDWIDGET-SUBSCRIPTI-REACTIVATION-ZYFGEI",
		"late_payment_sku": "REDWIDGET-SUBSCRIPTI-LATE-HMSWWZ",
		"additional_properties": {}
	}],
	"availability": null,
	"name": "RedWidget Subscription 1",
	"short_description": "This is our first subscription.",
	"long_description": null,
	"sort": 500,
	"created_date": 1519136132,
	"updated_date": 1519136132,
	"unique_key": "redwidget_subscription_1",
	"template": null,
	"geo_policy_type": null,
	"geo_country_list": [],
	"vendor_id": 2,
	"displayable": true,
	"store_start": null,
	"store_end": null,
	"tags": [],
	"category": null,
	"behaviors": [{
		"type_hint": "fulfillable",
		"type_name": "inventory",
		"description": "Allows an item to be fulfilled from a given fulfillment type"
	}],
	"additional_properties": {
		"_thumbnail": {
			"type": "image",
			"url": "",
			"description": null,
			"file_type": null,
			"crc": null
		}
	}
}
```

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=Store_Subscriptions).