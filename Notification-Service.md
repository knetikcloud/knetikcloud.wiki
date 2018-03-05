<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/notifications
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Notifications
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates


Notifications allow the system to send out automated or triggered messages to individuals or groups of users, as well as for users to retrieve notifications.

<blockquote>

**URI:** /notifications

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** None

**Prerequisites:** [Messaging](https://github.com/knetikcloud/knetikcloud/wiki/Messaging-Service), [Message Templates](https://github.com/knetikcloud/knetikcloud/wiki/Messaging-Templates-Service)

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Notifications Breakdown](#notifications_breakdown)
* [Basic Examples](#basic_examples)
  * [Creating a notification type](#creating_a_notification_type)
  * [Send a notification](#send_a_notification)
  * [Get user notifications](#get_user_notifications)
  * [Mark notification read](#mark_notification_read)
  * [Opt-Out](#opt_out)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="notifications_breakdown"></a>Notifications Breakdown

Admins can create and manage "notification types" which define messages that the system may send. Each references one or more [Message Template](https://github.com/knetikcloud/knetikcloud/wiki/Messaging-Templates-Service) for the different message delivery mechanisms, such as email or SMS. The notification object as a whole is also delivered via [Websocket](https://github.com/knetikcloud/knetikcloud/wiki/Websockets). See the [Messaging](https://github.com/knetikcloud/knetikcloud/wiki/Messaging-Service) for details on how to set up and enable different delivery channels.

The notifications model and endpoints for notifications retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Notifications).

## <a name="basic_examples"></a>Basic Examples

### <a name="creating_a_notification_type"></a>Creating a Notification Type

After defining any [Message Templates](https://github.com/knetikcloud/knetikcloud/wiki/Messaging-Templates-Service)  needed, you can create a Notification Type which will package the templates as a distinct message that may be sent out as needed. Include the messaging template(s) for each deliver channel to be used. Specifying the id is optional and a random unique string can be provided, but by specifying you can more easily link an attempt to send the notification to the right messages.

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Notifications/createNotificationType)

`POST [YOUR_URL]/notifications/types`

request body:

```javascript
{
  "id": "new-widget",
  "name": "New widget announcement",
  "email_body_template_external": true,
  "email_body_template_id": "new-widget-email",
  "email_subject_template_id": "new-widget-subject",
  "sms_template_id": "new-widget-sms"
}
```

response:

```javascript
{
  "id": "new-widget",
  "name": "New widget announcement",
  "email_body_template_external": true,
  "email_body_template_id": "new-widget-email",
  "email_subject_template_id": "new-widget-subject",
  "sms_template_id": "new-widget-sms"
  "created_date": 1520282064,
  "updated_date": 1520282064
}
```

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=Notifications).

### <a name="send_a_notification"></a>Send a Notification

Notifications can be broadcast or target a single user when sent. Sending the notification can be done by [Rule](https://github.com/knetikcloud/knetikcloud/wiki/Rule-Engine) or direct API call with NOTIFICATIONS_ADMIN permission. The "data" field hold a json object that will be used to fill in the message templates and the request body as a whole will be sent to websockets, if in use.

The "recipient_type" can be "user" or "topic". The "recipient" will then be the user's id or the topic's id.

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Notifications/sendNotification)

`POST [YOUR_URL]/notifications`

request body:

```javascript
{
  "data": {
    "widget_name": "Sanic",
    "description": "Super fast",
    "color": "blue"
  },
  "notification_type_id": "new-widget",
  "recipient": "string",
  "recipient_type": "user"
}
```

response:

```javascript
{
  "notification_id": "g78gagdf76gs86S",
  "data": {
    "widget_name": "Sanic",
    "description": "Super fast",
    "color": "blue"
  },
  "notification_type_id": "new-widget",
  "recipient": "string",
  "recipient_type": "user",
  "send_date": 1520282801
}
```

### <a name="get_user_notifications"></a>Get User Notifications

Users can retrieve their notifications in the case the original message was missed, or no delivery channels reached them. the example here only fetches "unread" messages. See other examples for how to mark status as read or hidden.

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Notifications/getUserNotifications)

`GET [YOUR_URL]/users/3/notifications?filter_status=pending`

response:

```javascript
{
  "content": [
    {
      "notification_id": "g78gagdf76gs86S",
      "data": {
        "widget_name": "Sanic",
        "description": "Super fast",
        "color": "blue"
      },
      "notification_type_id": "new-widget",
      "recipient": "string",
      "recipient_type": "user",
      "send_date": 1520282801,
      "retrieve_date": 1520285677,
      "status": "pending",
      "user_id": 3
    }
  ],
  "last": true,
  "total_elements": 1,
  "total_pages": 1,
  "sort": null,
  "first": true,
  "number_of_elements": 1,
  "size": 10,
  "number": 0
}
```

### <a name="mark_notification_read"></a>Mark Notification Read

Once a user has read a notification, either after retrieving it from the endpoint or by interacting with the message from other delivery systems, a call can be made to flag the notification as having been seen or to be hidden. This later allows for filtering the notifications retrieved or displaying already seen notifications differently.

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Notifications/createNotificationType)

`PUT [YOUR_URL]/users/3/notifications/g78gagdf76gs86S/status`

request body:

```javascript
{
  "value": "read"
}
```

### <a name="opt_out"></a>Opt-Out

Users can be allowed to disable direct notifications by type. This allows them to Opt-Out of a given type of notification that is being sent by the system going forward, though it will still appear in the notification list when retrieved directly. Note that this only disables direct notifications sent to the one user at a time. See the [Topic Service](https://github.com/knetikcloud/knetikcloud/wiki/Topic-Service) to disable broadcast messages for a user.

A user's notification settings can also be retrieved and listed if needed. See [API documentation](https://sandbox.knetikcloud.com/api.html?ref=Notifications/getUserNotificationInfoList) for details.

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Notifications/silenceDirectNotifications)

`PUT [YOUR_URL]/users/3/notifications/types/new-widget/silenced`

request body:

```javascript
{
  "value": true
}
```
