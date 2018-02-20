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


SHORT SUMMARY  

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

MORE DETAILED DESCRIPTION

The subscription model and endpoints for subscription retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Store_Subscriptions).

You can also perform subscription management in the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under ADMIN_LOCATION.

## <a name="basic_examples"></a>Basic Examples

### <a name="creating_a_subscription"></a>Creating a Subscription

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Store_Subscriptions/createSubscription)

`POST [YOUR_URL]/subscriptions`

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

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=Store_Subscriptions).