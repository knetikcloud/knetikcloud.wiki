<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/groups
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Users_Groups
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates

The Group Service allows you to define a collection of users for sorting purposes and for messaging/notifications. 

<blockquote>

**URI:** /users/groups

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** [Additional Properties][additional_properties], [Templates][templates]

**Prerequisites:** [User Service][user_service]

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Group Breakdown](#group_breakdown)
* [Basic Examples](#basic_examples)
  * [Creating a Group](#creating_a_group)
  * [Adding Members to a Group](#adding_members_to_a_group)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="group_breakdown"></a>Group Breakdown

The Group Service is perfect if you want to place your users in different teams, organizations, etc.  Coupled with the [Chat Service](https://github.com/knetikcloud/knetikcloud/wiki/Chat-Service) and [Messaging Service](https://github.com/knetikcloud/knetikcloud/wiki/Messaging-Service), you can target specific groups for different notification methods.


The group model and endpoints for group retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Users_Groups).

You can also perform group management in the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under Users > Groups.

## <a name="basic_examples"></a>Basic Examples

### <a name="creating_a_group"></a>Creating a Group

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Users_Groups/createGroup)

`POST [YOUR_URL]/users/groups`

request body:

```javascript
{
            "unique_name": "blue-team",
            "name": "Team Blue",
            "status": "open"
        }
```

response:

```javascript
{
    "unique_name": "blue-team",
    "name": "Team Blue",
    "description": null,
    "message_of_the_day": null,
    "parent": null,
    "status": "open",
    "member_count": 0,
    "sub_member_count": 0,
    "tags": [],
    "template": null,
    "additional_properties": {}
}
```

Note that we created a group with status **open**.  If the status was created or updated to status **closed**, group moderators will not have the ability to edit the group, only administrators with the GROUP_ADMIN permission.

### <a name="adding_members_to_a_group"></a>Adding Members to a Group

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Users_Groups/addMemberToGroup)

In our example, we will be adding members to Blue Team, created in the previous example.

`POST [YOUR_URL]/users/groups/blue-team/members`

request body:

```javascript
{
  "status": "moderator",
  "user": {
    "id": 3
  }
}
```

response:

```javascript
{
    "membership_id": 3,
    "user": {
        "id": 3,
        "display_name": "Red Widget User 1",
        "avatar_url": null,
        "username": "redwidgetuser1"
    },
    "group": {
        "unique_name": "blue-team",
        "name": "Team Blue"
    },
    "id": 3,
    "display_name": "Red Widget User 1",
    "avatar_url": null,
    "username": "redwidgetuser1",
    "template": null,
    "additional_properties": null,
    "order": null,
    "status": "moderator",
    "implicit": false
}
```

Note that we created a member with status **moderator**.  This allows this person to edit the group, which includes the ability to add/remove members.  If you do not want a group member to have this ability, give them a status of **member**.

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=Users_Groups).