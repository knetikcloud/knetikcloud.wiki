An approach to creating and running an [Activity Occurrence](https://github.com/knetikcloud/knetikcloud/wiki/Activities-Occurrence-Service). This flow relies on a dedicated and trusted game server(s) making calls with ACTIVITIES_ADMIN permission once the game starts. Regular users can make the calls leading up to that point. As the actual game is run on a trusted server, the actual play of the game can be secured and the results trusted. The key difference with this flow is that the players are not all excepted to be connected at the same time. Rather, they connect to take their turn and then leave.

## Table of Contents 
* [Overview](#overview)
  * [General Flow](#general_flow)
  * [Setup and Settings](#setup_and_settings)
  * [Flow Diagram](#flow_diagram)
* [Example Calls](#example_calls)
  * [Creating an occurrence](#creating_an_occurrence)
  * [Listing occurrences](#listing_occurrences)
  * [Joining an occurrence](#joining_an_occurrence)
  * [Setting Player Status](#setting_player_status)
  * [Launching the Game](#launching_the_game)
  * [Beginning the Game](#beginning_the_game)
  * [Reporting Results](#reporting_results)

## <a name="overview"></a>Overview

### <a name="general_flow"></a>General Flow

We will be creating an occurrence as the user "redwidgetuser1", then finding it and join as "redwidgetuser2" and "redwidgetuser3" and "redwidgetuser4". Each will mark themselves ready as they join and Redwidgetuser4 will be the last to join and will launch the game. An authenticated game server will then begin the game and later report the results. This flow lends itself to a list of open games and users to come back and take their turns as needed.

### <a name="setup_and_settings"></a>Setup and Settings

* Create a private [Client Access Key](https://github.com/knetikcloud/knetikcloud/wiki/Client-Service) that has a [Role](https://github.com/knetikcloud/knetikcloud/wiki/Role-Service) with the ACTIVITIES_ADMIN [Permission](https://github.com/knetikcloud/knetikcloud/wiki/Permission-Service) at a minimum.
* The trusted server will need to get [Authenticated](https://github.com/knetikcloud/knetikcloud/wiki/Authentication) using that client using the client_credentials grant type, and handle token expiration gracefully by re-authenticating.
* Create an [Activity](https://github.com/knetikcloud/knetikcloud/wiki/Activities-Service) with appropriate settings. In addition to setting up game specific needs (min/max players. join_in_play, custom settings, etc) set these as follows to prevent deviation from this flow (if more than one flow is supported, or some deviations are intended, set settings here to allow for the loosest of those):
  * results_trust: "none". This will prevent regular users from reporting their own results so only the trusted server can.
  * custom_launch_address_allowed: false. This will prevent the host from injecting their own game server address.
  * host_status_control: false. This will prevent the host from changing the game status after it launches.
  * non_host_status_control: true. This will allow the players other than the host to also set the game status before it launches. This way the last player can begin immediately instead of waiting for the host to log back in and start the game off (which is an alternate possibility if desired).
  * host_option: "player". This will allow users to start their own games as host, but require them to also be a participant in the game.

### <a name="flow_diagram"></a>Flow Diagram

![Activity Trusted Server Flow](https://github.com/knetikcloud/knetikcloud/blob/master/images/activities/Activity-Play-By-Email-Flow.png?raw=true)

## <a name="example_calls"></a>Example Calls

The following calls simulate the flow described above. Each could be called in sequence as described, though some might be called multiple times in practice if more than 1 player joins the game or settings are changed repeatedly, etc.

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
    "non_host_status_control": true,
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
        "non_host_status_control": true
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
                "min_players": 2,
                "max_players": 4,
                "results_trust": "none",
                "custom_launch_address": null,
                "host_status_control": false,
                "non_host_status_control": true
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

A user, "redwidgetuser2" in this case, chooses to join the game. If adding oneself (ACTIVITIES_ADMIN permission required to add others) the request body is optional. "redwidgetuser3" and "redwidgetuser4" join in this way as well.

[API Documentation](Activities/addUser)

`POST [YOUR_URL]/activity-occurrences/5/users`

response:

```javascript
{
    "user": {
        "id": 5,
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

Each player also indicates they are ready to play as they join.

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
        "id": 5,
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


### <a name="launching_the_game"></a>Launching the Game

The last player, "redwidgetuser4", sees the game is ready to go and sets the occurrence status to LAUNCHING.

[API Documentation](Activities/updateActivityOccurrenceStatus)

`PUT [YOUR_URL]/activity-occurrences/5/status`

request body:

```javascript
{
    "value": "LAUNCHING"
}
```

### <a name="beginning_the_game"></a>Beginning the Game

The server would then use their admin level token and that same endpoint to set the status to PLAYING. The players can now connect to the server as needed to take their turns.

[API Documentation](Activities/updateActivityOccurrenceStatus)

`PUT [YOUR_URL]/activity-occurrences/5/status`

request body:

```javascript
{
    "value": "PLAYING"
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