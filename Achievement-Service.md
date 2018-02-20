<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/achievements
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Gamification_Achievements
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates


Achievements are a way to track user accomplishments and reward engagement. 

<blockquote>

**URI:** /achievements

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** [Additional Properties][additional_properties], [Templates][templates]

**Prerequisites:** None

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Achievement Breakdown](#achievement_breakdown)
* [Basic Examples](#basic_examples)
  * [Creating an achievement](#creating_an_achievement)
  * [Awarding an achievement](#awarding_an_achievement)
  * [Viewing user achievements](#viewing_user_achievements)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="achievement_breakdown"></a>Achievement Breakdown

Achievements can also be called Trophies, Badges, Awards or whatever suits the needs of your system. They represent an accomplishment a user has made and rewards them, typically with a bit of flair but tangible rewards are possible as well. They also support templates and additional properties which makes their details much more flexible (see [Additional Properties][additional_properties] and [Templates][templates]).

An admin first creates an achievement through the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under Gamification > Achievement. They can set a name, required progress and add any additional details, images, or other data they want. They can also select to "Use an existing trigger" to automatically create a basic [Rule Engine Rule](https://github.com/knetikcloud/knetikcloud/wiki/Rule-Engine-Rules) to award the achievement based on an existing [Rule Engine Trigger](https://github.com/knetikcloud/knetikcloud/wiki/Rule-Engine-Triggers) to the user referenced in that trigger (one progress per event). Otherwise, the achievement will only be awarded by direct api calls or custom rules.

The achievement model and endpoints for achievement retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Gamification_Achievements).

## <a name="basic_examples"></a>Basic Examples

### <a name="creating_an_achievement"></a>Creating an Achievement

[API Documentation](Gamification_Achievements/createAchievement)

`POST [YOUR_URL]/achievements`

request body:

```javascript
{
  "name": "Repeat Customer",
  "description": "Log in five times.",
  "trigger_event_name": "user_login",
  "hidden": false,
  "required_progress": 5,
  "tags": [
    "easy"
  ]
}
```

response:

```javascript
{
    "created_date": 1519134917,
    "updated_date": 1519134917,
    "name": "Repeat Customer",
    "description": "Log in five times.",
    "tags": [
        "easy"
    ],
    "required_progress": 5,
    "hidden": false,
    "template": null,
    "additional_properties": {},
    "rule_id": "90477db7-afef-428b-a5b3-020e20597105",
    "trigger_event_name": "user_login"
}
```

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=Gamification_Achievements).

### <a name="awarding_an_achievement"></a>Awarding an Achievement

When the user accomplishes the achievement requirements, or makes progress towards the award, a call can be made to add progress. Negative values can be used to remove progress and there is another endpoint to directly set the current progress total (achievements already earned are not lost). Note that this specific example, which increments progress towards an achievement which is awarded based on the user_login trigger, is presumably unneeded as progress will be given automatically when the user retrieves an oauth token.

[API Documentation](Gamification_Achievements/incrementAchievementProgress)

`POST [YOUR_URL]/users/1/achievements/Repeat Customer/progress`

request body:

```javascript
{
  "value": 1
}
```

response:

```javascript
{
    "id": "5a8c290d68406912c011a9a8",
    "group_name": "Repeat Customer",
    "user_id": 1,
    "progress": 2,
    "derived": false,
    "achievements": [
        {
            "created_date": 1519134989,
            "updated_date": 1519134989,
            "achievement_name": "Repeat Customer",
            "achieved": false,
            "earned_date": null
        }
    ]
}
```

### <a name="viewing_user_achievements"></a>Viewing User Achievements

Get the list of achievements a user has and/or has made progress towards. You can also retrieve the status/progress towards a specific achievement for a user with another endpoint.

[API Documentation](Gamification_Achievements/getUserAchievementsProgress)

`GET [YOUR_URL]/users/1/achievements?page1&size=10`

response:

```javascript
{
    "content": [
        {
            "id": "5a8c290d68406912c011a9a8",
            "group_name": "Repeat Customer",
            "user_id": 1,
            "progress": 2,
            "derived": false,
            "achievements": [
                {
                    "created_date": 1519134989,
                    "updated_date": 1519134989,
                    "achievement_name": "Repeat Customer",
                    "achieved": false,
                    "earned_date": null
                }
            ]
        }
    ],
    "total_elements": 1,
    "total_pages": 1,
    "last": true,
    "number_of_elements": 1,
    "sort": null,
    "first": true,
    "size": 10,
    "number": 0
}
```
