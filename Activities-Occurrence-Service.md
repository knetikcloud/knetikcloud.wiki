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

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="activity_occurrence_breakdown"></a>Activity Occurrence Breakdown

When users get together to play in an activity, this is an "Activity Occurrence". Based on the setup of the Activity and the app, there are a number of ways that an occurrence can be created and run. Calls made with a token that has the permission "ACTIVITIES_ADMIN" have extra allowances. For instance, they can fill in the users list with the users that will be playing and can also set the status as desired to skip to the normal flow. Users with the permission "ACTIVITIES_USER" are restricted to not add other users directly to their occurrence and those other players must choose to join the game directly.

The general flow of the start of a game that is user lead (as opposed to managed by a trusted system with ACTIVITIES_ADMIN) is that the host creates an occurrence, sets the settings and sets the status to OPEN (can be done all in the initial call). Users find the occurrence on a list and join it. Those users confirm they are ok with the settings and set their status to "ready". If the settings are changed, the statuses revert allowing the players to see the change and re-accept it. The host sets the occurrence status to LAUNCHING to begin the game, either notifying players via websockets or allowing players to occasionally get the occurrence to check if the status has changed. This flow can be altered or shortened to cover additional cases like Play-by-Email, private games, play and send a challenge, and more.

The actual play of a game is then handled differently depending on the design of the game. Various core settings on the activity can allow or disallow the various aspects of the following example flows to prevent users from playing in unintended ways.
* Trusted game server
  * The players all connect to a trusted game server which sets the game status to PLAYING once they are present.
  * Failure to connect and other cases are handled by the server as desired.
  * At the end of the game the trusted server reports the game results.
* Player host
  * The host set the "custom_launch_address" on the occurrence to their own ip.
  * The players all connect to the host, who verifies their identity
  * which sets the game status to PLAYING once they are present.


## <a name="basic_examples"></a>Basic Examples

### <a name="creating_an_occurrence"></a>Creating an Occurrence

[API Documentation](Activities/createActivityOccurrence)

`POST [YOUR_URL]/activity-occurrences`

request body:

```javascript
{
  EXAMPLE REQUEST
}
```

response:

```javascript
{
    EXAMPLE RESPONSE
}
```
