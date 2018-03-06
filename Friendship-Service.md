<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/users/me/friends
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Users_Friendships
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates


The friendship service allows users to mutually list each other as friends.

<blockquote>

**URI:** /users/me/friends

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** None

**Prerequisites:** None

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Friend Breakdown](#friend_breakdown)
* [Basic Examples](#basic_examples)
  * [Add a friend](#add_a_friend)
  * [Get invites](#get_invites)
  * [Get invite token](#get_invite_token)
  * [Redeem invite token](#redeem_invite_token)
  * [Get friends list](#get_friends_list)
## <a name="general_walkthrough"></a>General Walkthrough

### <a name="friend_breakdown"></a>Friend Breakdown

Users can indicate each other as friends. When the first user adds the friendship, the second user must make the same addition to confirm. Once both have added each other, they will be returned in the friends list and may have additional access to some of each other's information. The second user can also decline the invite if they wish.

A second flow is for a user to give their "friendship token" to other users. Anyone with this token can use it to immediately add the first user as a friend without the confirmation step. This simplifies the flow and allows publishing a link to auto-friend someone or other uses, but removes the safety of confirmation if the token is made public.

The friend model and endpoints for friend retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Users_Friendships).

You can also perform friend management in the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under Users > Users.

## <a name="basic_examples"></a>Basic Examples

### <a name="add_a_friend"></a>Add a friend

A user can invite a friend via this endpoint. This is also the endpoint that the target user can use to accept said invite (changing the user ids in the url). The invite cannot be sent if the other user has already declined a previous invite, though that user can change their mind and confirm the friendship with this endpoint later anyways. note that there is no body for the request nor response, unless there is an error (in which case a non 2xx status will be returned as well).

[API Documentation](Users_Friendships/addFriend)

`POST [YOUR_URL]/users/me/friends/5`


### <a name="get_invites"></a>Get invites

List the users that have invited you to be friends, but that you have not yet responded to.

[API Documentation](Users_Friendships/getInvites)

`GET [YOUR_URL]/users/me/invites`

response:

```javascript
{
    "content": [
        {
            "id": 4,
            "display_name": "Red Widget User 2",
            "avatar_url": null,
            "username": "redwidgetuser2"
        }
    ],
    "last": true,
    "total_pages": 1,
    "total_elements": 1,
    "sort": null,
    "first": true,
    "number_of_elements": 1,
    "size": 25,
    "number": 0
}
```


### <a name="get_invite_token"></a>Get invite token

Get your invite token, which will allow any user that knows it to add you as a friend automatically.

[API Documentation](Users_Friendships/getInviteToken)

`GET [YOUR_URL]/users/me/invite-token`

response:

```javascript
"0b7f0b29-a5a0-40b8-920d-20ba8764224c"
```


### <a name="redeem_invite_token"></a>Redeem invite token

User another user's invite token to add them as a friend without a confirmation step.

[API Documentation](Users_Friendships/redeemFriendshipToken)

`POST [YOUR_URL]/users/me/friends/tokens`

request body:

```javascript
"0b7f0b29-a5a0-40b8-920d-20ba8764224c"
```


### <a name="get_friends_list"></a>Get friends list

[API Documentation](Users_Friendships/getFriends)

`GET [YOUR_URL]/users/me/friends`

response:

```javascript
{
    "content": [
        {
            "id": 5,
            "display_name": "redwidgetuser3",
            "avatar_url": null,
            "username": "redwidgetuser3"
        }
    ],
    "last": true,
    "total_pages": 1,
    "total_elements": 1,
    "sort": null,
    "first": true,
    "number_of_elements": 1,
    "size": 25,
    "number": 0
}
```
