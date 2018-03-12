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
  * [Sending a Websocket Message](#sending_a_websocket_message)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="message_breakdown"></a>Message Breakdown

The Message Service allows you to send messages to users in a variety of formats.

* **Email**: Emails.  Supported types are **mandrill** and **smtp**.  These can be configured in the [Config Service][config_service] under "messaging.email.strategy".
* **SMS**: Text message to phones.  Supported types are **twilio** and **sns**.  These can be configured in the [Config Service][config_service] under "messaging.sms.strategy".
* **Push**: Push notification to [devices](https://github.com/knetikcloud/knetikcloud/wiki/Device-Service) set up with an endpoint ARN.  Supported types are **sns**.  These can be configured in the [Config Service][config_service] under "messaging.push.strategy".
* **Websockets**: Websocket messages.  Please check the [websocket guide](https://github.com/knetikcloud/knetikcloud/wiki/Websockets) for setup.

The message model and endpoints for message retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Messaging).

## <a name="basic_examples"></a>Basic Examples

### <a name="sending_a_raw_email"></a>Sending a Raw Email

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Messaging/sendRawEmail)

`POST [YOUR_URL]/messaging/raw-email`

request body:

```javascript
{
  "body": "Testing! This is <b>bold</b>.",
  "html": true,
  "recipients": [
    3, 4
  ],
  "subject": "Test Email"
}
```

response (in an email to user's 3 and 4):

<pre>
Testing! This is <b>bold</b>.
</pre>

### <a name="sending_a_raw_push_notification"></a>Sending a Raw Push Notification

Note: Users must have the "mobile_number" field filled in and it must be in [E.164](https://en.wikipedia.org/wiki/E.164) format.

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Messaging/sendRawPush)

`POST [YOUR_URL]/messaging/raw-push`

request body:

```javascript
{
  "recipients": [
    3,4
  ],
  "text": "testing!"
}
```

response (in websocket for user 4):

```javascript
{"test":"testing","_type":"custom_type"}
```

### <a name="sending_a_raw_websocket_message"></a>Sending a Raw SMS

Note: Users must have the "mobile_number" field filled in and it must be in [E.164](https://en.wikipedia.org/wiki/E.164) format.

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Messaging/sendRawSMS)

`POST [YOUR_URL]/messaging/raw-sms`

request body:

```javascript
{
  "recipients": [
    3, 4
  ],
  "text": "test!"
}
```

response (in a text message to user's 3 and 4 mobile phones):

```javascript
"test!"
```

### <a name="sending_a_websocket_message"></a>Sending a Websocket Message

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Messaging/sendWebsocket)

`POST [YOUR_URL]/messaging/websocket-message`

request body:

```javascript
{
  "content": {"test":"testing"},
  "message_type": "custom_type",
  "recipients": [
    1,4,5
  ]
}
```

response (in websocket for user 4):

```javascript
{"test":"testing","_type":"custom_type"}
```

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=Messaging).