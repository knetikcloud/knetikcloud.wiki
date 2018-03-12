<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/leaderboards
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Gamification_Leaderboards
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates


Leaderboards show high scores for players in activities within different contexts.

<blockquote>

**URI:** /leaderboards

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** None

**Prerequisites:** [Activities](https://github.com/knetikcloud/knetikcloud/wiki/Activities)

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Leaderboard Breakdown](#leaderboard_breakdown)
  * [Leaderboard Context](#leaderboard_context)
  * [Leaderboard Strategy](#leaderboard_strategy)
* [Basic Examples](#basic_examples)
  * [Getting a leaderboard](#getting_a_leaderboard)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="leaderboard_breakdown"></a>Leaderboard Breakdown

Unlike most other resources, leaderboards are not created directly but instead are spawned automatically as a result of [Activities](https://github.com/knetikcloud/knetikcloud/wiki/Activities). They are created and updated in different contexts that combine scores according a selected the strategy, and can also result in distribution of [Rewards](https://github.com/knetikcloud/knetikcloud/wiki/Rewards-Service). The leaderboard model and endpoints for leaderboard retrieval are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Gamification_Leaderboards).


### <a name="leaderboard_context"></a>Leaderboard Context

The "context_type" and "context_id" identify a particular leaderboard.
* activity-occurrence - Leaderboard for a single [Activity Occurrence](https://github.com/knetikcloud/knetikcloud/wiki/Activities-Occurrence-Service). The "context_id" matches the activity occurrence's id. This is the leaderboard for the results of a single game and uses the "TOP_SCORE" strategy (though there shouldn't be multiple scores for a user to combine). The rewards for the occurrence are given out based on these results.
* activity - Leaderboard for an [Activity](https://github.com/knetikcloud/knetikcloud/wiki/Activities-Service). The "context_id" matches the activity's id. This is the leaderboard for the results of all play of a specific game and uses the leaderboard strategy of the activity. As the base activity never ends, there are no rewards for this type of leaderboard.
* campaign - Leaderboard for a [Campaign](https://github.com/knetikcloud/knetikcloud/wiki/Campaign-Service). The "context_id" matches the campaign's id. This is the leaderboard for the results of all play in all challenges within a campaign and uses the leaderboard strategy of the challenge. Rewards may be given out at the end of the campaign.  Consideration should be taken if combining scores from different games.
* challenge - Leaderboard for an [Challenge](https://github.com/knetikcloud/knetikcloud/wiki/Challenge-Service). The "context_id" matches the challenge's id. This is the leaderboard for the results of all play in a challenge and uses the leaderboard strategy of the challenge. Rewards are not given out by the challenge, but can be by the events within.
* event - Leaderboard for an [Challenge Event](https://github.com/knetikcloud/knetikcloud/wiki/Challenge-Event-Service). The "context_id" matches the event's id. This is the leaderboard for the results of all play in a single event from a challenge and uses the leaderboard strategy of the challenge. Rewards may be given out at the end of the event.
* tag - Leaderboard for a tag. The "context_id" matches the tag value. This is the leaderboard for the all results that were reported with the given tag and uses the leaderboard strategy of the activity. This allows flexibility in combining scores by custom filtering. No rewards are given as the tag never completes. Consideration should be taken if combining scores from different games.


### <a name="leaderboard_strategy"></a>Leaderboard Strategy

The strategy defines how to combine multiple scores from the same user within the context. If the strategy is 'null', no leaderboard is created for the context.
* TOP_SCORE - Use the largest numeric score.
* CUMULATED_SCORE - Add scores together.
* LAST_SCORE - Keep only the most recent score.
* AVG_SCORE - Average the new score with the current.


## <a name="basic_examples"></a>Basic Examples

### <a name="getting_a_leaderboard"></a>Getting a Leaderboard

Leaderboards can be retrieved using the context type and id (see "Leaderboard Context" above).

[API Documentation](Gamification_Leaderboards/getLeaderboard)

`GET [YOUR_URL]/leaderboards/activity-occurrence/5`

response:

```javascript
{
    "id": 1,
    "entries": [
        {
            "rank": 1,
            "user": {
                "id": 4,
                "display_name": "Red Widget User 2",
                "avatar_url": null,
                "username": "redwidgetuser2"
            },
            "score": 11,
            "updated_date": 1519333078
        },
        {
            "rank": 2,
            "user": {
                "id": 3,
                "display_name": "Red Widget User 1",
                "avatar_url": null,
                "username": "redwidgetuser1"
            },
            "score": 10,
            "updated_date": 1519333078
        }
    ],
    "strategy": "TOP_SCORE"
}
```
