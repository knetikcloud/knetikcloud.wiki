<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/metrics
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Gamification_Metrics
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates


Metrics are the scores users get in [Activity Occurrences](https://github.com/knetikcloud/knetikcloud/wiki/Activities-Occurrence-Service).

<blockquote>

**URI:** /metrics

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** [Additional Properties][additional_properties], [Templates][templates]

**Prerequisites:** None

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Metric Breakdown](#metric_breakdown)
* [Basic Examples](#basic_examples)
  * [Recording a metric](#recording_a_metric)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="metric_breakdown"></a>Metric Breakdown

Most of the time the results of an [Activity Occurrence](https://github.com/knetikcloud/knetikcloud/wiki/Activities-Occurrence-Service) are reported in full to the service directly as the game ends. However, one can use the Metrics service to report a player's score without ending the game. To do so, the caller must have permission to post results from the game. Later the game can be ended by setting the status to FINISHED and the metrics previously posted will form the final score. Note however that using the /results endpoint on the occurrence will overwrite all metrics posted.

The metric model and endpoint for posting are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Gamification_Metrics).

## <a name="basic_examples"></a>Basic Examples

### <a name="recording_a_metric"></a>Recording a Metric

[API Documentation](Gamification_Metrics/addMetric)

`POST [YOUR_URL]/metrics`

request body:

```javascript
{
  "activity_occurence_id": 3,
  "tags": [
    "fast", "easy"
  ],
  "user_id": 3,
  "value": 20
}
```