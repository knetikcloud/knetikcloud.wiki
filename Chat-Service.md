<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/chat
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Chat
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates


The Chat service allows users to send messages to one another and groups they are in.

<blockquote>

**URI:** /chat

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** None

**Prerequisites:** None

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Chat Breakdown](#chat_breakdown)
* [Basic Examples](#basic_examples)
  * [Sending Chat](#sending_chat)
  * [Listing Threads](#listing_threads)
  * [Getting Messages](#getting_messages)
  * [Acknowledge Messages](#acknowledge_messages)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="chat_breakdown"></a>Chat Breakdown

The chat system allows users to communicate with each other and with groups of users they are in. Messages are delivered in real time through [Websockets](https://github.com/knetikcloud/knetikcloud/wiki/Websockets) and can also be picked up after the fact through the api. Once read, an optional "read_count" flag can be updated to indicate which messages in each thread a user has already seen.

Chat can be sent to individual users or to [Topics](https://github.com/knetikcloud/knetikcloud/wiki/Topic-Service). The Chat service provides some direct messaging endpoints, but the [User Service](https://github.com/knetikcloud/knetikcloud/wiki/User-Service) and [Group Service](https://github.com/knetikcloud/knetikcloud/wiki/Group-Service) also provide convenient chat endpoints.

The "content" of a chat message is a json object that can be filled and formatted according to ones own needs. Simple chat may only add a single text property while other cases might include data about color, icons, etc. The "message_type" field can be used for type hinting if dealing with more than one kind of chat message in your system (the "_type" on the websocket will be "ChatMessageResource").

The chat model and endpoints for chat retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Chat).

## <a name="basic_examples"></a>Basic Examples

### <a name="sending_chat"></a>Sending a Chat

Send a chat message. The "recipient_type" can be "user" or "topic". The "recipient" will then be the user's id or the topic's id. The User and Group endpoints also provide a convenience version that will fill in the recipient based on the path (/users/ID/messages and /users/groups/UNIQUE_NAME/messages respectively).

[API Documentation](Chat/sendChatMessage)

`POST [YOUR_URL]/chat/messages`

request body:

```javascript
{
  "content": {
    "message": "Hello World!"
  },
  "message_type": "basic",
  "recipient_id": "4",
  "recipient_type": "user"
}
```

response:

```javascript
{
    "content": {
        "message": "Hello World!"
    },
    "message_type": "basic",
    "id": "5aaab90187980c1380a97a6e",
    "thread_id": "5aaab90187980c1380a97a6b",
    "recipient_type": "user",
    "sender_id": 1,
    "recipient_id": "4",
    "edited": false,
    "created_date": 1521137921,
    "updated_date": 1521137921
}
```

websocket:

```javascript
{
   "content":{
      "message":"Hello World!"
   },
   "message_type":"basic",
   "id":"5aaab96287980c1380a97a72",
   "thread_id":"5aaab96287980c1380a97a70",
   "recipient_type":"user",
   "sender_id":1,
   "recipient_id":"1",
   "edited":false,
   "created_date":1521138018,
   "updated_date":1521138018,
   "_type":"ChatMessageResource"
}
```


### <a name="listing_threads"></a>Listing Threads

Users will have a Thread for each user and group that they are involved in a conversation with.

[API Documentation](Chat/getChatThreads)

`GET [YOUR_URL]/chat/threads`

response:

```javascript
{
    "content": [
        {
            "thread_id": "5aaabc4d19b9627110a2f73b",
            "user_id": 1,
            "read_count": 0,
            "thread": {
                "id": "5aaabc4d19b9627110a2f73b",
                "recipient_type": "user",
                "recipient_id": "4",
                "subject": null,
                "count": 1,
                "active_users": 1,
                "created_date": 1521138765,
                "updated_date": 1521138765
            },
            "created_date": 1521138765,
            "updated_date": 1521138765
        }
    ],
    "total_elements": 1,
    "last": true,
    "total_pages": 1,
    "sort": null,
    "first": true,
    "number_of_elements": 1,
    "size": 25,
    "number": 0
}
```


### <a name="getting_messages"></a>Getting Messages

When logging back in to the system or switching over to a previously inactive chat room, users can retrieve the messages that had previously been sent whether they received them from their websocket or not. Messages the user sent themselves is included as well to portray the entire conversion.

Messages are received for a specific thread and can be referenced by the thread id, or by using paths specific to the user or topic (/chat/users/ID/messages or /chat/topics/ID/messages respectively).

[API Documentation](Chat/getThreadMessages)

`GET [YOUR_URL]/chat/threads/5aaabc4d19b9627110a2f73b/messages`

response:

```javascript
{
    "content": [
        {
            "content": {
                "message": "Hello World!"
            },
            "message_type": "basic",
            "id": "5aaabc4d19b9627110a2f73e",
            "thread_id": "5aaabc4d19b9627110a2f73b",
            "recipient_type": "user",
            "sender_id": 1,
            "recipient_id": "4",
            "edited": false,
            "created_date": 1521138765,
            "updated_date": 1521138765
        }
    ],
    "total_elements": 1,
    "last": true,
    "total_pages": 1,
    "sort": [
        {
            "direction": "DESC",
            "property": "createdDate",
            "ignore_case": false,
            "null_handling": "NATIVE",
            "descending": true,
            "ascending": false
        }
    ],
    "first": true,
    "number_of_elements": 1,
    "size": 25,
    "number": 0
}
```


### <a name="acknowledge_messages"></a>Acknowledge Messages

Once a message has been read and possibly acknowledged in whatever way is desired by your app, you can update the "read_count" on the thread. This count does not affect the system and is made available for display purposes; It can be ignored if unneeded. Note the new value you PUT replaces the old.

[API Documentation](Chat/acknowledgeChatMessage)

`PUT [YOUR_URL]/chat/threads/5aaabc4d19b9627110a2f73b/acknowledge`

request body:

```javascript
{
  "value": 1
}
```