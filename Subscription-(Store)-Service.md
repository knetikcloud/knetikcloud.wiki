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
  * [Plan Breakdown](#plan_breakdown)
  * [Subscription Design](#subscription_design)
  * [Flow Diagram](#flow_diagram)
* [Basic Examples](#basic_examples)
  * [Creating a subscription](#creating_a_subscription)
  * [Retrieving user subscriptions](#retrieving_user_subscriptions)
  * [Set subscription status](#set_subscription_status)
  * [Update payment info](#update_payment_info)
  * [Change bill date](#change_bill_date)
  * [Change plan](#change_plan)
  * [Override price](#override_price)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="subscription_breakdown"></a>Subscription Breakdown

When a user purchases a subscription, you can trigger the purchase to reward the user items and/or give them permissions to access new areas of your site.  The reverse can happen when they cancel or stop paying their subscription. There are additionally some extra requirements and actions that can be take with subscriptions. Please see the details on this page to ensure that subscriptions in your system work out the way you want them to.

When purchasing a subscription, always add the "initial sku" to the cart. Also ensure that you pay for the subscription using a saved [Payment Method](https://github.com/knetikcloud/knetikcloud/wiki/Payment-Service) to allow for rebill, or at least have a default method.

The following system [Settings](https://github.com/knetikcloud/knetikcloud/wiki/Config-Service) affect subscription behavior:
* "subscriptions.minimum_charge_threshold" - The smallest price for a subscription to be charged. If a subscription charge is less than this amount, it will be added as a "negative credit" to the subscription. This bill will be skipped and the next bill will be charged at normal price plus this extra owed. Most often happens as a result of prorated subscription payments.
* "subscriptions.retry_delay_days" - The number of days to wait before re-trying a recurring subscription charge.
* "subscriptions.pause" - If true, subscription rebilling will be skipped for all users. This may result in users losing their subscriptions if the grace period run out. Once unpaused, subscription charges will happen at the normal time each day.
* "max_suspend_days" - The number of days that a "suspended" subscription will remain suspended before being automatically moved to "stopped" status.

The subscription model and endpoints for subscription retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Store_Subscriptions). You can also perform subscription management in the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under Store > Subscriptions.

User subscription model and endpoints for retrieval and management of a user's subscriptions are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Users_Subscriptions). You can also perform user subscription management in the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under Users > Users.

### <a name="plan_breakdown"></a>Plan Breakdown

Each subscription can have one or more "plans" within it. Each plan describes a schedule for billing and the associated pricing. When checking for entitlement the same store item will be present in the inventory. As such, differing levels of access may be best handled with separate subscriptions. The API documentation and Admin Panel describe the different fields, but here are a few of particular note.

* Published - A plan that is not published cannot be purchased. However, it can be given via administrative action and can continue to rebill users, allowing one to deprecate a plan for legacy users and funnel new subscribes to updated pricing.
* Consolidated - All users on a plan marked as consolidated will be charged on the same day each month (if due that month). That day is determined by the consolidation_day_of_month field on the subscription itself. This allows for users with multiple subs to cost less in processing fees as they are totaled up into a single charge, and also allows for more predictable ongoing behavior. In order to achieve consolidation, a prorated "credit" will be added to the users subscription which will decrease the amount of the first recurring bill (not the initial purchase). This may push the bill below the minimum_charge_threshold (see above).
* Max Cycles - The maximum number of times the subscription will be re-billed. Does not include the initial purchase. The user's subscription will end at the next bill cycle unless a migration plan is set.
* Migrate to Plan - The id of another plan on the same subscription. If set, then when Max Cycles have run out and a new bill is to be done, then the user will be moved to the new plan and be charged its recurring price.
* Grace Period - The maximum number of days after a bill date that a subscription will still be active before being terminated due to non-payment. Covers cases where payment responses are not received, though typically the Max Bill Attempts below will end the subscription before the grace period ends.
* Max Bill Attempts - The maximum number of times in a bill cycle that payment will be attempted. User inventory will be deactivated when the next bill attempt would have occurred.
* Locked - Once any user has purchased the subscription plan it can no longer be altered. If changes are needed one can create a new plan with the intended settings and optionally then move users to that plan. When moving users to the new plan, pricing, bill dates and remaining cycles should be considered.

### <a name="subscription_design"></a>Subscription Design

The way a subscription works can be customized using the plan fields described above, as well as the behaviors added. Consider some of the following:
* Add the "Limited Gettable" behavior to prevent a user from running two subscriptions in parallel. Include the "active_only" flag to allow them to re-subscribe after any current subscription is finished.
* Set up a low initial fee and/or a longer first billing cycle to give an "introductory rate". Such a fee could even be free for a trial period, but beware of users cancelling the subscription before the bill date and then re-subscribing for a fresh free trial. Flag the subscription "availability" as "new subscribers" to prevent anyone from buying the sub a second time. This will include blocking all resubscriptions, so a second subscription item at the regular price will be needed.
* Set up a larger initial fee to cover setup costs (be aware if the user later re-subscribes and the setup is not needed).
* Use Max Cycles and Migrate to Plan to get a similar "introductory rate" setup that involves multiple billings at a lower price, followed by moving to the regular price plan.

### <a name="flow_diagram"></a>Flow Diagram

This diagram shows the typical rebill flow for a subscription, barring user intervention.

![Flow Diagram](https://raw.githubusercontent.com/knetikcloud/knetikcloud/master/images/subscriptions/subscription-flow.png)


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


### <a name="retrieving_user_subscriptions"></a>Retrieving User Subscriptions

One can call to get a list of subscriptions a user has. This is one way to check for a subscription before giving access. One can also use this to show a user their active subscription info and to direct them to subscription modification options instead of the purchase page. Note the "subscription_status" field as stopped subscriptions are listed and can't be resurrected. If all subs are expired, then the purchase page is likely where the user should be headed.

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Users_Subscriptions/getUsersSubscriptionDetails)

`GET [YOUR_URL]/users/3/subscriptions`

response:

```javascript
[
    {
        "inventory_id": 1,
        "item_id": 9,
        "user": {
            "id": 3,
            "display_name": "Red Widget User 1",
            "avatar_url": null,
            "username": "redwidgetuser1"
        },
        "inventory_status": "active",
        "grace_end": 1521231316,
        "subscription_status": 14,
        "bill_date": 1520367316,
        "sku": "REDWIDGET-SUBSCRIPTI-RECURRING-MFHSTN",
        "recurring_price": 5,
        "start_date": 1520363911,
        "payment_method": {
            "expiration_month": null,
            "expiration_year": null,
            "expiration_date": null,
            "last4": null,
            "sort": 500,
            "unique_key": null,
            "id": 2,
            "name": "Wallet",
            "created_date": 1486399054,
            "updated_date": 1486399054,
            "user_id": null,
            "token": null,
            "payment_method_type": {
                "id": 2,
                "name": "Wallet",
                "invoice_processing_hours": null,
                "supports_rebill": true,
                "supports_refunds": true,
                "supports_capture": false,
                "supports_partial": true
            },
            "payment_type": "card",
            "disabled": false,
            "verified": true,
            "default": false
        },
        "credit": 0,
        "credit_log": [],
        "price_override": 3.5,
        "price_override_reason": "Volunteered to help out"
    }
]
```


### <a name="set_subscription_status"></a>Set Subscription Status

The subscription status indicates whether the subscription is ongoing. Important statuses are:
* current - The subscription is running as normal. Users can set this status when in the "canceled" status to continue the subscription, as long as they set it before the current period runs out and the subscription is "stopped".
* canceled - The subscription is still active but will not be renewed at the next bill date, instead moving to "stopped". Users can set this status from "current" to end their subscription.
* payment_failed - The most recent rebill attempt failed. The subscription is still active but is slightly past due and in the grace period awaiting payment retries.
* suspended - The subscription is no longer active due to payment failures and the end of the grace period. The subscription can hang in this state for a number of days based on the "max_suspend_days" setting before moving to "stopped".
* stopped - The end of a subscription. Once stopped a subscription cannot be recovered and a new purchase must be made.

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Users_Subscriptions/setSubscriptionStatus)

`PUT [YOUR_URL]/users/3/subscriptions/1/status`

request body:

```javascript
{
  "value": "canceled"
}
```


### <a name="update_payment_info"></a>Update Payment Info

Update a subscription to use new payment information by creating a [Payment Method](https://github.com/knetikcloud/knetikcloud/wiki/Payment-Service) and setting it as the method to use for the specific subscription. You can also set the method as null and the user's default method will be used, which can then be changed later at the user level instead of per-subscription. A new subscription will use the payment method used to purchase it, if any, and the default otherwise.

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=User_Subscriptions/setSubscriptionPaymentMethod)

`PUT [YOUR_URL]/users/3/subscriptions/1/payment-method`

request body:

```javascript
{
  "value": 2
}
```


### <a name="change_bill_date"></a>Change Bill Date

With the permission USERS_SUBSCRIPTIONS_ADMIN, admins can choose a new date for the next charge to occur. The body is a unix timestamp in seconds. Beware of possible timing issues if adjusting the date as payment is occurring.

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Users_Subscriptions/setSubscriptionBillDate)

`PUT [YOUR_URL]/users/3/subscriptions/1/bill-date`

request body:

```javascript
1520367316
```


### <a name="change_plan"></a>Change Plan

Move a user from one plan to another on the same subscription. Next bill date and remaining cycles will not be altered. When the current cycle for the previous plan runs out the user will be billed at the recurring price of the new plan and given a next bill date based on that plan's cycle. Users can use this to swap from monthly to yearly, etc. Admins can use this to correct mistakes (possibly in combination with setting the next bill date) or forcibly migrate users to a new plan when the old is locked.

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Users_Subscriptions/setUserSubscriptionPlan)

`PUT [YOUR_URL]/users/3/subscriptions/1/plan`

request body:

```javascript
{
  "value": "2f426cd0-415e-40f4-b53a-8732d9272d99"
}
```


### <a name="override_price"></a>Override Price

With the permission USERS_SUBSCRIPTIONS_ADMIN, admins can choose a new recurring price for a user to pay on their subscription. This is the price that will be charged at all subsequent bills for this user. It is not removed if status or plan are changed. It can only be overridden by another call to this endpoint or the subscription as a whole lapsing and then a new one being purchased.

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Users_Subscriptions/setUserSubscriptionPrice)

`PUT [YOUR_URL]/users/3/subscriptions/1/price-override`

request body:

```javascript
{
  "new_price": 3.50,
  "reason": "Volunteered to help out"
}
```
