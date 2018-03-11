<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/messaging
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Messaging
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates

The Message Service allows you to send messages to individual users or topics that users are subscribed to. 

<blockquote>

**URI:** /messaging

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** [Templates][templates]

**Prerequisites:** None

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Messaging Breakdown](#messaging_breakdown)
* [Basic Examples](#basic_examples)
  * [Sending a Raw Email](#sending_a_raw_email)
  * [Sending a Raw Push Notification](#sending_a_raw_push_notification)
  * [Sending a Raw SMS](#sending_a_raw_sms)
  * [Sending a Raw Websocket Message](#sending_a_raw_websocket_message)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="message_breakdown"></a>Message Breakdown

MORE DETAILED DESCRIPTION

The message model and endpoints for message retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Messaging).

## <a name="basic_examples"></a>Basic Examples

### <a name="sending_a_raw_websocket_message"></a>Sending a Raw Websocket Message

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Messaging/sendMessage)

`POST [YOUR_URL]/messaging`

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

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=Messaging).