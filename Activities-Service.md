<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/activities
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Activities
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates


Activities are things that users can do together, most often Games. 

<blockquote>

**URI:** /activities

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** [Additional Properties][additional_properties], [Templates][templates]

**Prerequisites:** None

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Activity Breakdown](#activity_breakdown)
* [Basic Examples](#basic_examples)
  * [Creating an activity](#creating_an_activity)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="activity_breakdown"></a>Activity Breakdown

An Activity defines a thing, such as a game, that users can do. It includes a list of "settings" that are available and can be defined based on the needs of the app, typically things like "difficulty" or "Turn Length". One also can select one or more "entitlement" options. These are items that may be available in the store or not, and indicate optional requirements for entry. Finally, there is an option for choosing a [Reward Set](https://github.com/knetikcloud/knetikcloud/wiki/Reward-Service) to give users currency or items after each time they play, based on their results.

You can create and manage activities in the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under Gamification > Activities. The activity model and endpoints for activity retrieval and management are also described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Activities).

When users get together to play in an activity, this is an [Activity Occurrence](https://github.com/knetikcloud/knetikcloud/wiki/Activities-Occurrence-Service).

## <a name="basic_examples"></a>Basic Examples

### <a name="creating_an_activity"></a>Creating an Activity

[API Documentation](Activities/createActivity)

`POST [YOUR_URL]/activities`

request body:

```javascript
{
    "name":"Widget Spinner",
    "short_description": "Spin widgets in combat",
    "long_description": "It's like battle tops, but not quite",
    "type": "game"
}
```

response:

```javascript
{
    "created_date": 1519238802,
    "updated_date": 1519238802,
    "id": 1,
    "name": "Widget Spinner",
    "short_description": "Spin widgets in combat",
    "long_description": "It's like battle tops, but not quite",
    "type": "game",
    "unique_key": null,
    "launch": null,
    "simulated": false,
    "template": false,
    "core_settings": {
        "join_in_play": false,
        "leave_in_play": false,
        "boot_in_play": false,
        "min_players": null,
        "max_players": null,
        "results_trust": "none",
        "custom_launch_address_allowed": false,
        "host_status_control": false,
        "host_option": "player"
    },
    "settings": [],
    "reward_set": null,
    "entitlements": null,
    "template_id": null,
    "additional_properties": {},
    "leaderboard_strategy": null
}
```

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=Activities).