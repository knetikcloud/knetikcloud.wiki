<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/bre/events
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Rule_Engine_Events
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates


Events are occurrences of [Triggers](https://github.com/knetikcloud/knetikcloud/wiki/Rule-Engine-Triggers) with the specific data for the instance.

<blockquote>

**URI:** /bre/events

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** None

**Prerequisites:** None

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Event Breakdown](#event_breakdown)
* [Basic Examples](#basic_examples)
  * [Firing an event](#firing_an_event)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="event_breakdown"></a>Event Breakdown

When the situation described by a trigger occurs (a user logs in, an invoice is created, etc) and event is fired. Events can also be fired manually, which is important for custom triggers. The data in the event must match the parameters described by the trigger (not including implicit parameters which will be filled in based on the [Variable Type](https://github.com/knetikcloud/knetikcloud/wiki/Rule-Engine-Variables)).

The event model and the endpoint for event firing are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Rule_Engine_Events).

## <a name="basic_examples"></a>Basic Examples

### <a name="firing_an_event"></a>Firing an Event

Events are run asyncronously. The response from firing an event is a request id that can later be used to diagnose results.

[API Documentation](Rule_Engine_Events/sendBREEvent)

`POST [YOUR_URL]/bre/events`

request body:

```javascript
{
    "event_name": "widget_spun",
    "params": {
        "spinner": 1,
        "widget": "cog-7",
        "clockwise": true
    }
}
```

response:

```javascript
"1519161779138-8700"
```