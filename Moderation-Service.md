<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/moderation/flags
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Media_Moderation
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates


The moderation system allows users to report inappropriate or disallowed content, and for admins to judge and block reported resource.

<blockquote>

**URI:** /moderation/reports

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** None

**Prerequisites:** None

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Moderation Breakdown](#moderation_breakdown)
* [Basic Examples](#basic_examples)
  * [Flag a video](#flag_a_video)
  * [Resolve a report](#resolve_a_report)
## <a name="general_walkthrough"></a>General Walkthrough

### <a name="moderation_breakdown"></a>Moderation Breakdown

Users can flag videos that they find inappropriate. This will immediately filter that video out from the list of videos returned when they get a list going forward. Additionally, a report is created for moderators. Multiple flags on the same video increment a count on the report and the [Rule Engine](https://github.com/knetikcloud/knetikcloud/wiki/Rule-Engine) can be used to set up automatic alerts as desired.

Once there are at least as many flags on a video as the [Config](https://github.com/knetikcloud/knetikcloud/wiki/Config-Service) value "moderation.threshold", admins can then review open reports in the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under Media > Moderation. A given report can be resolved by either banning the video or with marking the report as inaccurate. Regardless of resolution, users that have flagged the video will continue to have it filtered out, but if marked as banned the video will also be removed from the listing for all users (but not for admins).

## <a name="basic_examples"></a>Basic Examples

### <a name="flag_a_video"></a>Flag a Video

Users flag a video by posting a reason (can be boiler plate if desired).

[API Documentation](Media_Videos/addVideoFlag)

`POST [YOUR_URL]/media/videos/1/moderation`

request body:

```javascript
{
  "value": "Scary monsters"
}
```

response:

```javascript
{
    "id": 2,
    "user": {
        "id": 4,
        "display_name": "Red Widget User 2",
        "avatar_url": null,
        "username": "redwidgetuser2"
    },
    "reason": "Scary monsters",
    "context": "video",
    "context_id": "1",
    "created_date": 1519767116,
    "updated_date": 1519767116
}
```

### <a name="resolve_a_report"></a>Resolve a Report

Although typically done through the Admin Panel, reports can be resolved via API as well.

[API Documentation](Media_Moderation/updateModerationReport)

`PUT [YOUR_URL]/media/reports/1`

request body:

```javascript
{
  "reason": "Not really that scary",
  "resolution": "ignored"
}
```
