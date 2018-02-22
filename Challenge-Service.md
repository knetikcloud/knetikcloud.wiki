<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/challenges
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Campaigns_Challenges
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates


The Challenge Service is a collection of [activities](https://github.com/knetikcloud/knetikcloud/wiki/Activity-Service) and define a global reward set and leaderboard strategy for all activities in a challenge.

<blockquote>

**URI:** /challenges

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** [Additional Properties][additional_properties], [Templates][templates]

**Prerequisites:** None

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Challenge Breakdown](#challenge_breakdown)
* [Basic Examples](#basic_examples)
  * [Creating a Challenge](#creating_a_challenge)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="challenge_breakdown"></a>Challenge Breakdown

A challenge defines the rewards and leaderboard strategy for activities.  Note that your challenges must be in a [campaign](https://github.com/knetikcloud/knetikcloud/wiki/Campaign-Service) to run.  

The challenge model and endpoints for challenge retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Campaigns_Challenges).

You can also perform challenge management in the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under Gamification > Challenges.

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

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=Campaigns_Challenges).