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
* [Setup](#setup)
  * [Email - Mailchimp](#email_mailchimp)
  * [Email - SMTP](#email_smtp)
  * [SMS - SNS](#sms_sns)
  * [SMS - Twilio](#sms_twilio)
  * [Push - SNS](#push_sns)
  * [Websocket](#websocket)
* [Basic Examples](#basic_examples)
  * [Sending a Message](#sending_a_message)
  * [Sending a Raw Email](#sending_a_raw_email)
  * [Sending a Raw Push Notification](#sending_a_raw_push_notification)
  * [Sending a Raw SMS](#sending_a_raw_sms)
  * [Sending a Websocket Message](#sending_a_websocket_message)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="message_breakdown"></a>Message Breakdown

Messaging covers a number of different delivery methods, and some can be configured with different providers. See the sections below for the types of messages you wish to send. The messaging endpoints then let you send messages to your users individually or to [Groups](https://github.com/knetikcloud/knetikcloud/wiki/Group-Service) via "topic". See [Topic Service](https://github.com/knetikcloud/knetikcloud/wiki/Topic-Service) for some further details on message broadcast. The Message Service allows you to send messages to users in a variety of formats.

* **Email**: Emails.  Supported types are **mandrill** and **smtp**.
* **SMS**: Text message to phones.  Supported types are **twilio** and **sns**.
* **Push**: Push notification to [devices](https://github.com/knetikcloud/knetikcloud/wiki/Device-Service) set up with an endpoint ARN.  Supported types are **sns**.
* **Websockets**: Websocket messages.  Please check the [websocket guide](https://github.com/knetikcloud/knetikcloud/wiki/Websockets) for setup.

The message model and endpoints for message retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Messaging). Messages can also be sent automatically via the [Rules Engine](https://github.com/knetikcloud/knetikcloud/wiki/Rule-Engine) which will go through the messaging service and thus requires the same set up listed here.


## <a name="basic_examples"></a>Setup

### <a name="email_mailchimp"></a>Email - Mailchimp

To use Mailchimp to send email, first visit their [site](https://mailchimp.com/). They provide email services that KnetikCloud will synchronize with. You will also want to add their "Mandrill" service. Once set up with Mailchimp, go to the "Account" section in the drop down in the top right. Then select the "Extras" tab and choose "API keys". Create a key and fill in the following [Settings](https://github.com/knetikcloud/knetikcloud/wiki/Config-Service):
* messaging.MailChimp.api_key - An API Key from Mailchimp to allow KnetikCloud access to manage lists and send email.
* messaging.strategies.mandrill.api_key - An api key from Mandrill to allow KnetikCloud to send email.
* messaging.MailChimp.user_id - The id of a KnetikCloud user that has been set up with a profile that contains all address information that Mailchimp will later require as the sender's information. "address", "city", "country_code", "state", "postal_code", "mobile_number", "email", "display_name" and "language_code"
* messaging.topics.email.strategy - Set to "mailchimp" to indicate Mailchimp should be used for broadcast (topic) emails.
* messaging.email.strategy - Set to "mandrill" to indicate Mandrill should be used for single user email.

Once set up you can now send email via KnetikCloud services and Rules Engine. Mailchimp lists will be created and users added automatically. Care should be taken not to disturb these managed resources. If sending templated messages to individual users, the templates will be created in Mandrill and the template_id sent should match the slug of the template in Mandrill. Templated broadcast messages are covered via [Notifications](https://github.com/knetikcloud/knetikcloud/wiki/Notification-Service) only.


### <a name="email_smtp"></a>Email - SMTP

SMTP is supported as a simple email option with some limited use, mainly for testing. It does not support templates (except through Notifications) and cannot be used for broadcasting to topics. To use SMTP to send email, find your SMTP information and fill in the following [Settings](https://github.com/knetikcloud/knetikcloud/wiki/Config-Service):
* email.host - The host address.
* email.port - The SMTP port.
* email.user - The SMTP username.
* email.password - The SMTP user's password.
* email.ssl - Whether to use SSL.
* email.out_address - The email address of the "sender".
* messaging.email.strategy - Set to "smtp" to indicate SMTP should be used for single user email.


### <a name="sms_sns"></a>SMS - SNS

SNS (Amazon's Simple Notification Service) can be used to send broadcast SMS text messages to topics. It cannot be used to send single user text messages. Fill in the following [Settings](https://github.com/knetikcloud/knetikcloud/wiki/Config-Service):
* messaging.topics.sms.strategy - Set to "sns" to indicate SNS should be used for broadcast (topic) SMS.


### <a name="sms_twilio"></a>SMS Twilio

Twilio can be used to send single user text messages. First visit their [site](https://twilio.com/) and create an account. Once set up with Twilio, go to the "Settings" section on the left and in the "General" section get your API Credentials and fill in the following [Settings](https://github.com/knetikcloud/knetikcloud/wiki/Config-Service):
* messaging.strategies.twilio.sid - The account sid in Twilio.
* messaging.strategies.twilio.auth_token - The auth token in Twilio.
* messaging.email.strategy - Set to "twilio" to indicate Twilio should be used for single user sms.


### <a name="push_sns"></a>Push - SNS

SNS (Amazon's Simple Notification Service) can be used to send push notifications to mobile apps. Fill in the following [Settings](https://github.com/knetikcloud/knetikcloud/wiki/Config-Service):
* messaging.topics.push.strategy - Set to "sns" to indicate SNS should be used for single user push notifications (SNS is always used for multi user push notifications).
* messaging.push.ios.certificate_pem - The certificate pem for your iOS application.
* messaging.push.ios.private_key_pem - The private key pem from your iOS application.
* messaging.push.android.legacy_server_key - A legacy server key for your Android application.

In order to connect an app on a users phone to their account, see the [Device Service](https://github.com/knetikcloud/knetikcloud/wiki/Device-Service) for how to add the device to the system and flag the owner. In particular, set the following on each device:
* notification_platform - Either APNS for iOS devices or GCM for Android.
* authorization - The authorization code the app on the actual device gets.

Details on setting up GCM for android can be found [here](https://developers.google.com/cloud-messaging/android/client). Note that SNS does not support FCM.

Details for setting up APNS for iOS can be found [here](https://developer.apple.com/library/content/documentation/NetworkingInternet/Conceptual/RemoteNotificationsPG/HandlingRemoteNotifications.html#//apple_ref/doc/uid/TP40008194-CH6-SW1).


### <a name="websocket"></a>Websocket

Messages can also be delivered via websocket and requires no specific setup. See [Websockets](https://github.com/knetikcloud/knetikcloud/wiki/Websockets) for details.


## <a name="basic_examples"></a>Basic Examples


### <a name="sending_a_message"></a>Sending a Message

The standard way to send a message allows you to specify a target and multiple formats for different delivery channels. Only those channels that you send content will receive the message, provided they are also configured as mentioned above. The "recipient_type" can be either "user" for a single user or "topic" for multiple users. The "recipient" is then either a user's id or a topic's id. The pattern for a group's topic id is "group-UNIQUE_NAME".

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Messaging/sendMessage)

`POST [YOUR_URL]/messaging/message`

request body:

```javascript
{
  "content": {
    "email": "Raw email body",
    "push": "Raw push notification text",
    "sms": "Raw sms text message",
    "templated_email": {
      "external_template_id": "mandrill-template-id",
      "template_data": {
        "custom_keys": "custom data"
      }
    },
    "websocket": {
        "custom_keys": "custom data"
    }
  },
  "recipient": "3",
  "recipient_type": "user",
  "subject": "Raw email subject line",
  "type": "type hint for websocket"
}
```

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