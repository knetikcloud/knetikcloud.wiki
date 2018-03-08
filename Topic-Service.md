<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/messaging/topics
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Messaging_Topics
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates

The Topic Service allows a user to see what topics they are currently in, and enable/disable topic messages.

<blockquote>

**URI:** /messaging/topics

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** None

**Prerequisites:** None

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Topic Breakdown](#topic_breakdown)
* [Basic Examples](#basic_examples)
  * [Getting Topics](#getting_topics)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="topic_breakdown"></a>Topic Breakdown

When a user is part of certain services, such as groups, they will be registered to a topic for that group.  Messages then sent to this group will be directed to anyone registered to this topic.  The topic service is mainly internal, you can only view topics and enable/disable messaging for yourself.

There is also a TOPICS_ADMIN permission, but that is used by other services internally.  You will not be able to replicate its functionality.

The topic model and endpoints for topic retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Messaging_Topics).

## <a name="basic_examples"></a>Basic Examples

### <a name="getting_topics"></a>Getting topics

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Messaging_Topics/getUserTopics)

In this example, we have already [created a group](https://github.com/knetikcloud/knetikcloud/wiki/Group-Service) and added a member and admin to the group.

We will now login as admin and then check the topics for this user with their user ID (which is user ID 1).

`GET [YOUR_URL]/users/{user_id}/topics`

response:

```javascript
{
    "content": [
        {
            "id": "group-blue-team",
            "display_name": "group-blue-team",
            "tags": [],
            "locked": false,
            "user_count": 2,
            "created_date": 1518811547,
            "updated_date": 1520537731
        }
    ],
    "total_pages": 1,
    "last": true,
    "total_elements": 1,
    "sort": null,
    "first": true,
    "number_of_elements": 1,
    "size": 25,
    "number": 0
}
```

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=Messaging_Topics).