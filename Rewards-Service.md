<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/rewards
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Campaigns_Rewards
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates


Reward Sets let you give out prizes to participants in an [Activity](https://github.com/knetikcloud/knetikcloud/wiki/Activities) or [Challenge](https://github.com/knetikcloud/knetikcloud/wiki/Challenge-Service).

<blockquote>

**URI:** /rewards

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** None

**Prerequisites:** None

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Reward Breakdown](#reward_breakdown)
* [Basic Examples](#basic_examples)
  * [Creating a Reward Set](#creating_a_reward)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="reward_breakdown"></a>Reward Breakdown

Reward sets are typically defined through the  [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under Gamification > Reward Schemas. They are then referenced when creating an [Activity](https://github.com/knetikcloud/knetikcloud/wiki/Activities) or [Challenge](https://github.com/knetikcloud/knetikcloud/wiki/Challenge-Service).

If added to an Activity, users will be given rewards at the end of the game based on their scores within that occurrence. If added to a Challenge, the rewards are distributed when each event ends.

The rewards that can be given are [Store Items](https://github.com/knetikcloud/knetikcloud/wiki/Store-Service), [Entitlement Items](https://github.com/knetikcloud/knetikcloud/wiki/Entitlement-Service) and [Wallet Currency](https://github.com/knetikcloud/knetikcloud/wiki/Wallet-Service). One can list the rewards to give and the min and max rank to give them to (with rank "1" being the user with the highest score). Rewards can overlap and each user in the overlap will get all the rewards the intersect.

If users are allowed to tie, currency rewards for the places they came in will be summed and divided. Item rewards will not be split. Percentage based Currency rewards are only valid for Activity rewards (not Challenge) and is calculated based on the price of the first SKU on the Store Item used as the entitlement for the Occurrence times the number of players in the final leaderboard.

The reward model and endpoints for reward retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Campaigns_Rewards).

## <a name="basic_examples"></a>Basic Examples

### <a name="creating_a_reward"></a>Creating a Reward

[API Documentation](Campaigns_Rewards/createRewardSet)

`POST [YOUR_URL]/rewards`

request body:

```javascript
{
  "name": "Basic Prize",
  "long_description": "Twenty tokens and a Gear for the winner and one Gear for second place",
  "short_description": "Prizes for winners",
  "unique_key": "basic_prize",
  "currency_rewards": [
    {
      "currency_code": "TOKEN",
      "max_rank": 1,
      "min_rank": 1,
      "percent": false,
      "value": 20
    }
  ],
  "item_rewards": [
    {
      "item_id": 2,
      "min_rank": 1,
      "max_rank": 2,
      "quantity": 1
    }
  ]
}
```

response:

```javascript
{
    "created_date": 1520972099,
    "updated_date": 1520972099,
    "id": 2,
    "name": "Basic Prize",
    "short_description": "Prizes for winners",
    "long_description": "Twenty tokens and a Gear for the winner and one Gear for second place",
    "unique_key": "basic_prize",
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
}
```

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=Campaigns_Rewards).