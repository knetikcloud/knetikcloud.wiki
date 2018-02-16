<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/media/polls
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Content_Polls
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates


Polls allow user feedback or light engagment.

<blockquote>

**URI:** /media/polls

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** [Additional Properties][additional_properties], [Templates][templates]

**Prerequisites:** [Categories](https://github.com/knetikcloud/knetikcloud/wiki/Category-Service)

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Poll Breakdown](#poll_breakdown)
* [Basic Examples](#basic_examples)
  * [Creating a poll](#creating_a_poll)
  * [Responding to a poll](#responding_to_a_poll)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="poll_breakdown"></a>Poll Breakdown

Polls consist of a question and some set of possible answers, in addition to a category. They also support templates and additional properties which makes them much more flexible (see [Additional Properties][additional_properties] and [Templates][templates]). Videos can be created and managed both via the admin panel and the API, depending on the needs of your app.

The question has a type of TEXT, IMAGE, VIDEO, or AUDIO. The text field holds the text, url or other form of link to the question. Answers have a key to use for reference and a text to display. Users can respond to the poll via the api. The count of how many users have selected the answer is filled in automatically as responses are received.

When creating via admin, an image, audio or video file may be uploaded and the url filled in automatically. To create programmatically you can fill in a url of an existing media or use the [Amazon Web Service: S3](https://github.com/knetikcloud/knetikcloud/wiki/Amazon-S3) to upload your file. The url may be an internal reference of some type if an actual url is not needed for your use-case.

The poll model and endpoints for poll retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Content_Polls).

You can also perform poll management in the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under Content > Polls.

## <a name="basic_examples"></a>Basic Examples

### <a name="creating_a_poll"></a>Creating a Poll

[API Documentation](Content_Polls/createPoll)

`POST [YOUR_URL]/media/polls`

request body:

```javascript
{
  "active": false,
  "text": "Are fish Wet?",
  "type": "TEXT",
  "answers": [
    {
      "key": "yes",
      "text": "Yes, they are underwater"
    },
    {
      "key": "no",
      "text": "No, you need to first be dry to get wet"
    }
  ],
  "category": {
    "id": "5a8708ce19b9624a3334fa73"
  },
  "tags": [
    "fun", "quick"
  ]
}
```

response:

```javascript
{
    "created_date": 1518815004,
    "updated_date": 1518815004,
    "id": "5a87471c68406912c011a80d",
    "category": {
        "name": "Information",
        "active": true,
        "id": "5a8708ce19b9624a3334fa73"
    },
    "tags": [
        "quick",
        "fun"
    ],
    "text": "Are fish Wet?",
    "active": true,
    "type": "TEXT",
    "template": null,
    "additional_properties": {},
    "answers": [
        {
            "key": "yes",
            "text": "Yes, they are underwater",
            "count": 0
        },
        {
            "key": "no",
            "text": "No, you need to first be dry to get wet",
            "count": 0
        }
    ]
}
```

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=Content_Polls).

### <a name="responding_to_a_poll"></a>Responding to a Poll

Users respond to a poll simply with the key of the answer they wish to give. The answer will be recorded based on the user from the [auth token](https://github.com/knetikcloud/knetikcloud/wiki/Authentication) sent with the call. Each user can respond only once to each poll.

[API Documentation](Content_Polls/answerPoll)

`POST [YOUR_URL]/media/polls/5a87471c68406912c011a80d/response`

request body:

```javascript
{
  "value": "yes"
}
```

response:

```javascript
{
    "id": "5a87485f19b9624a3334facb",
    "poll_id": "5a87471c68406912c011a80d",
    "user": {
        "id": 1,
        "display_name": "admin",
        "avatar_url": null,
        "username": "admin"
    },
    "answer": "yes",
    "answered_date": 1518815327
}
```
