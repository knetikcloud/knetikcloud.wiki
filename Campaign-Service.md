<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/campaigns
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Campaigns
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates


The Campaign Service is a collection of [challenges](https://github.com/knetikcloud/knetikcloud/wiki/Challenge-Service) with optional overriding properties.

<blockquote>

**URI:** /campaigns

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** [Additional Properties][additional_properties], [Templates][templates]

**Prerequisites:** None

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Campaign Breakdown](#campaign_breakdown)
* [Basic Examples](#basic_examples)
  * [Creating a Campaign](#creating_a_campaign)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="campaign_breakdown"></a>Campaign Breakdown

By grouping your challenges into a campaign, you can easily change their reward set and leaderboard strategy with a quick status change.  Note that your challenges must be in a campaign to run.

The campaign model and endpoints for campaign retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Campaigns).

You can also perform campaign management in the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under Gamifications > Campaigns.

## <a name="basic_examples"></a>Basic Examples

### <a name="creating_a_campaign"></a>Creating a Campaign

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Campaigns/createCampaign)

`POST [YOUR_URL]/campaigns`

request body:

```javascript
{
	"challenges": null,
	"active": true,
	"name": "RedWidget Campaign 1",
	"leaderboard_strategy": "TOP_SCORE",
	"reward_set": null,
	"newChallenges": null
}
```

response:

```javascript
{
	"created_date": 1519146364,
	"updated_date": 1519146364,
	"id": 1,
	"name": "RedWidget Campaign 1",
	"short_description": "",
	"long_description": "",
	"active": true,
	"next_challenge": null,
	"next_challenge_date": null,
	"reward_set": null,
	"reward_status": "pending",
	"leaderboard_strategy": "TOP_SCORE",
	"template": null,
	"additional_properties": {}
}
```

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=Campaigns).