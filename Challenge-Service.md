<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/challenges
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Campaigns_Challenges
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates


The Challenge Service is a schedule of [activities](https://github.com/knetikcloud/knetikcloud/wiki/Activity-Service) to be played as part of a [campaign](https://github.com/knetikcloud/knetikcloud/wiki/Campaign-Service).

<blockquote>

**URI:** /challenges

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** [Additional Properties][additional_properties], [Templates][templates]

**Prerequisites:** [Activities](https://github.com/knetikcloud/knetikcloud/wiki/Activity-Service), [Campaigns](https://github.com/knetikcloud/knetikcloud/wiki/Campaign-Service)

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Challenge Breakdown](#challenge_breakdown)
  * [Challenge Event Breakdown](#challenge_event_breakdown)
* [Basic Examples](#basic_examples)
  * [Creating a Challenge](#creating_a_challenge)
  * [Add activity](#add_activity)
  * [Listing Events](#listing_events)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="challenge_breakdown"></a>Challenge Breakdown

A challenge defines the rewards and leaderboard strategy for a set of activities that will be played as part of a [campaign](https://github.com/knetikcloud/knetikcloud/wiki/Campaign-Service) (which is required before the challenge will actually run). Activities are then added to the challenge to be played separate from normal play with different possibly pre-defined settings, entitlement requirement, and more. [Activity Occurrences](https://github.com/knetikcloud/knetikcloud/wiki/Activities-Occurrence-Service) can be created for challenges that do not repeat as soon as the start date is reached.

Challenges are typically created in the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under Gamification > Challenges. They can also be retrieved and managed by the api if needed, and are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Campaigns_Challenges).

### <a name="challenge_event_breakdown"></a>Challenge Event Breakdown

Challenges that have a repeat schedule will spawn Events each time they are scheduled to begin, typically 2 hours in advance. [Activity Occurrences](https://github.com/knetikcloud/knetikcloud/wiki/Activities-Occurrence-Service) can then be created for that event. When the event ends, rewards will be given out after a short delay to allow time for ongoing occurrences to complete.

## <a name="basic_examples"></a>Basic Examples

### <a name="creating_a_challenge"></a>Creating a Challenge

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Campaigns_Challenges/createChallenge)

`POST [YOUR_URL]/challenges`

request body:

```javascript
{
	"name": "RedWidget Challenge 1",
	"reward_set": null,
	"leaderboard_strategy": "TOP_SCORE"
}
```

response:

```javascript
{
	"created_date": 1519145408,
	"updated_date": 1519145408,
	"id": 1,
	"name": "RedWidget Challenge 1",
	"short_description": "",
	"long_description": "",
	"campaign_id": null,
	"copy_of": null,
	"start_date": null,
	"end_date": null,
	"schedule": null,
	"activities": 0,
	"reward_set": null,
	"reward_lag_minutes": 0,
	"next_event_date": null,
	"leaderboard_strategy": "TOP_SCORE",
	"template": null,
	"additional_properties": {}
}
```

### <a name="add_activity"></a>Add Activity

Add an activity to a challenge. Also typically managed through the admin when creating a challenge. Activities within a challenge are set up similar to Occurrences in that they specify which settings to use. However, one can skip a setting to allow the final occurrences to choose. One can also give an entitlement that is not listed for the activity to add special requirements or buy-in.

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Campaigns_Challenges/createChallengeActivity)

`POST [YOUR_URL]/challenges/1/activities`

request body:

```javascript
{
  "activity_id": 1,
  "core_settings": {
  },
  "entitlement": {
    "item_id": 11
  },
  "reward_set": {
    "id": "1",
    "name": "Basic Prize"
  },
  "settings": [
    {
      "key": "difficulty",
      "key_name": "Difficulty",
      "value": "easy",
      "value_name": "Easy"
    }
  ]
}
```

response:

```javascript
{
    "id": 1,
    "activity_id": 1,
    "challenge_id": 1,
    "core_settings": {
        "join_in_play": null,
        "leave_in_play": null,
        "boot_in_play": null,
        "min_players": null,
        "max_players": null,
        "results_trust": null,
        "custom_launch_address": null,
        "custom_launch_address_allowed": null,
        "host_status_control": null,
        "host_option": null
    },
    "settings": [
        {
            "key": "difficulty",
            "key_name": "Difficulty",
            "value": "easy",
            "value_name": "Easy"
        }
    ],
    "reward_set": {
        "created_date": 1520966051,
        "updated_date": 1520966051,
        "id": 1,
        "name": "Basic Prize",
        "short_description": "Prizes for winners",
        "long_description": "<p>Twenty tokens and a Gear for the winner and one Gear for second place</p>\n",
        "unique_key": null,
        "item_rewards": [
            {
                "min_rank": 1,
                "max_rank": 2,
                "item_id": 2,
                "item_name": "Gear",
                "quantity": 1
            }
        ],
        "currency_rewards": [
            {
                "min_rank": 1,
                "max_rank": 1,
                "currency_code": "TOKEN",
                "currency_name": "Red Widget Tokens",
                "value": 20,
                "percent": false
            }
        ],
        "max_placing": 2
    },
    "entitlement": {
        "item_id": 11,
        "name": "Gadget 1",
        "sku": null,
        "price": null,
        "currency_code": null
    },
    "template": null,
    "additional_properties": {}
}
```

### <a name="listing_events"></a>Listing Events

When the time for a repeating challenge is within the next two hours an event will be created. The event remains afterwards, though occurrences can only be created against events that are within their actual target time range. This example will list the events currently running, if the unix timestamp (in seconds) in the url is "now".

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Campaigns_Challenges/getChallengeEvents)

`GET [YOUR_URL]/challenges/events?filter_start_date=GOE,1521058553&filter_end_date=LT,1521058553`

response:

```javascript
{
  "content": [
    {
      "challenge_id": 1,
      "end_date": 1521081353,
      "id": 1,
      "reward_status": "pending",
      "start_date": 1521080649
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

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=Campaigns_Challenges).