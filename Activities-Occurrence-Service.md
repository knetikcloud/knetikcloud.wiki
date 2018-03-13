<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/activities
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Activities
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates


Activity Occurrences are instances of a group of users participating in an [Activity](https://github.com/knetikcloud/knetikcloud/wiki/Activities-Service) (e.g. playing a game). 

<blockquote>

**URI:** /activity-occurrences

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** None

**Prerequisites:** [Activity](https://github.com/knetikcloud/knetikcloud/wiki/Activities-Service)

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Activity Occurrence Breakdown](#activity_occurrence_breakdown)
* [Basic Examples](#basic_examples)
  * [Creating an occurrence](#creating_an_occurrence)
  * [Listing occurrences](#listing_occurrences)
  * [Joining an occurrence](#joining_an_occurrence)
  * [Setting Player Status](#setting_player_status)
  * [Setting Occurrence Status](#setting_occurrence_status)
  * [Reporting Results](#reporting_results)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="activity_occurrence_breakdown"></a>Activity Occurrence Breakdown

When users get together to play in an activity, this is an "Activity Occurrence". Based on the setup of the Activity and the app, there are a number of ways that an occurrence can be created and run. Calls made with a token that has the permission "ACTIVITIES_ADMIN" have extra allowances. For instance, they can fill in the users list with the users that will be playing and can also set the status as desired to skip to the normal flow. Users with the permission "ACTIVITIES_USER" are restricted to not add other users directly to their occurrence and those other players must choose to join the game directly.

The general flow of the start of a game that is user lead (as opposed to managed by a trusted system with ACTIVITIES_ADMIN) is that the host creates an occurrence, sets the settings and sets the status to OPEN (can be done all in the initial call). Users find the occurrence on a list and join it. Those users confirm they are ok with the settings and set their status to "ready". If the settings are changed, the statuses revert allowing the players to see the change and re-accept it. The host sets the occurrence status to LAUNCHING to begin the game, either notifying players via websockets or allowing players to occasionally get the occurrence to check if the status has changed. This flow can be altered or shortened to cover additional cases like Play-by-Email, private games, play and send a challenge, and more.

The actual play of a game is then handled differently depending on the design of the game. Various core settings on the activity can allow or disallow the various aspects of the following example flows to prevent users from playing in unintended ways. See the list [Here](https://github.com/knetikcloud/knetikcloud/wiki/Activities).

At the end of the game results are reported. This creates a [Leaderboard](https://github.com/knetikcloud/knetikcloud/wiki/Leaderboard-Service) for the occurrence, sets the occurrence status to FINISHED, and gives out rewards if configured.

If the activity specifies one or more "entitlement" options, the occurrence must select one of those (unless overridden by admin privilege or Campaign/Challenge) as the requirement for entry. The host player and all users must have that item in their [Inventory](https://github.com/knetikcloud/knetikcloud/wiki/Inventory-Service) to play. If the item has a zero price sku, it may be added automatically on entry into the occurrence. Otherwise ownership of the item will be checked upon joining the occurrence, and consumed (if the item is Consumable) at launch.

## <a name="basic_examples"></a>Basic Examples

We will be creating an occurrence as the user "redwidgetuser1", then joining it as "redwidgetuser2", accepting the settings, and launching the game. An authenticated game server will then begin the game and later report the results. This covers a basic flow for a common approach.

### <a name="creating_an_occurrence"></a>Creating an Occurrence

The host player, "redwidgetuser1" in this case, makes the call to create the occurrence and is automatically added as a player.

[API Documentation](Activities/createActivityOccurrence)

`POST [YOUR_URL]/activity-occurrences`

request body:

```javascript
{
  "activity_id": 1,
  "core_settings": {
    "boot_in_play": false,
    "custom_launch_address": null,
    "host_status_control": false,
    "join_in_play": false,
    "leave_in_play": false,
    "min_players": 2,
    "max_players": 4,
    "non_host_status_control": false,
    "results_trust": "none"
  },
  "host": null,
  "settings": [
    {
      "key": "difficulty",
      "value": "easy"
    }
  ],
  "simulated": false,
  "status": "OPEN",
  "users": [
  ]
}
```

response:

```javascript
{
    "id": 5,
    "activity_id": 1,
    "event_id": null,
    "challenge_activity_id": null,
    "created_date": 1519316384,
    "start_date": null,
    "updated_date": 1519316384,
    "status": "OPEN",
    "core_settings": {
        "join_in_play": false,
        "leave_in_play": false,
        "boot_in_play": false,
        "min_players": 2,
        "max_players": 4,
        "results_trust": "none",
        "custom_launch_address": null,
        "host_status_control": false,
        "non_host_status_control": false
    },
    "settings": [
        {
            "key": "difficulty",
            "key_name": "Difficulty Level",
            "value": "easy",
            "value_name": "easy"
        }
    ],
    "reward_status": "pending",
    "users": [
        {
            "id": 3,
            "user": {
                "id": 3,
                "display_name": "Red Widget User 1",
                "avatar_url": null,
                "username": "redwidgetuser1"
            },
            "joined_date": 1519316384,
            "left_date": null,
            "status": "present",
            "host": true,
            "metric": null
        }
    ],
    "entitlement": null,
    "simulated": false,
    "bans": [],
    "host": null
}
```

### <a name="listing_occurrences"></a>Listing Occurrences

Users can then list the open games for the activity to find one to join.

[API Documentation](Activities/listActivityOccurrences)

`GET [YOUR_URL]/activity-occurrences?filter_activity=1&filter_status=OPEN&size=10&page=1`

response:

```javascript
{
    "content": [
        {
            "id": 5,
            "activity_id": 1,
            "event_id": null,
            "challenge_activity_id": null,
            "created_date": 1519316442,
            "start_date": null,
            "updated_date": 1519316442,
            "status": "OPEN",
            "core_settings": {
                "join_in_play": false,
                "leave_in_play": false,
                "boot_in_play": false,
                "min_players": 4,
                "max_players": 2,
                "results_trust": "none",
                "custom_launch_address": null,
                "host_status_control": false,
                "non_host_status_control": false
            },
            "settings": [
                {
                    "key": "difficulty",
                    "key_name": "Difficulty Level",
                    "value": "easy",
                    "value_name": "easy"
                }
            ],
            "reward_status": "pending",
            "users": [
                {
                    "id": 4,
                    "user": {
                        "id": 3,
                        "display_name": "Red Widget User 1",
                        "avatar_url": null,
                        "username": "redwidgetuser1"
                    },
                    "joined_date": 1519316442,
                    "left_date": null,
                    "status": "present",
                    "host": true,
                    "metric": null
                }
            ],
            "entitlement": null,
            "simulated": false,
            "bans": [],
            "host": null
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

### <a name="joining_an_occurrence"></a>Joining an Occurrence

A user, "redwidgetuser2" in this case, chooses to join the game. If adding oneself (ACTIVITIES_ADMIN permission required to add others) the request body is optional.

[API Documentation](Activities/addUser)

`POST [YOUR_URL]/activity-occurrences/5/users`

response:

```javascript
{
    "user": {
        "id": 4,
        "display_name": "Red Widget User 2",
        "avatar_url": null,
        "username": "redwidgetuser2"
    },
    "joined_date": 1519318791,
    "left_date": null,
    "status": "present",
    "host": false,
    "metric": null
}
```

### <a name="setting_player_status"></a>Setting Player Status

The player reviews the settings and if they approve makes a call to indicate they are ready to play.

[API Documentation](Activities/setUserStatus)

`PUT [YOUR_URL]/activity-occurrences/5/users/me/status`

request body:

```javascript
"ready"
```

response:

```javascript
{
    "id": 6,
    "user": {
        "id": 4,
        "display_name": "Red Widget User 2",
        "avatar_url": null,
        "username": "redwidgetuser2"
    },
    "joined_date": 1519318791,
    "left_date": null,
    "status": "ready",
    "host": false,
    "metric": null
}
```

### <a name="setting_occurrence_status"></a>Setting Occurrence Status

The host player, "redwidgetuser1" again, decides it's time to play and sets the occurrence status to LAUNCHING. The players would see that the status has changed and connect to the server. The server would then use this endpoint to set the status to PLAYING once all players have connected (or ABANDONED if too few players actually connect, etc).

[API Documentation](Activities/updateActivityOccurrenceStatus)

`PUT [YOUR_URL]/activity-occurrences/5/status`

request body:

```javascript
{
    "value": "LAUNCHING"
}
```

### <a name="reporting_results"></a>Reporting Results

When the game is over, the server calls to end the occurrence and report player scores.

[API Documentation](Activities/setActivityOccurrenceResults)

`POST [YOUR_URL]/activity-occurrences/5/results`

request body:

```javascript
{
  "users": [
    {
      "score": 10,
      "user_id": 3
    },
    {
      "score": 11,
      "user_id": 4
    }
  ]
}
```

response:

```javascript
{
    "users": [
        {
            "rank": 2,
            "user": {
                "id": 3,
                "display_name": "Red Widget User 1",
                "avatar_url": null,
                "username": "redwidgetuser1"
            },
            "score": 10,
            "updated_date": 1519333078,
            "item_rewards": null,
            "currency_rewards": null,
            "tags": null,
            "ties": 1
        },
        {
            "rank": 1,
            "user": {
                "id": 4,
                "display_name": "Red Widget User 2",
                "avatar_url": null,
                "username": "redwidgetuser2"
            },
            "score": 11,
            "updated_date": 1519333078,
            "item_rewards": null,
            "currency_rewards": null,
            "tags": null,
            "ties": 1
        }
    ]
}
```