<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/REPLACE_URI
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Util_Maintenance
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates

The Maintenance Service allows you to lock down the KnetikCloud [/oauth/token](https://github.com/knetikcloud/knetikcloud/wiki/Authentication) endpoint while you make front end changes.

<blockquote>

**URI:** /maintenance

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** None

**Prerequisites:** None

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Maintenance Breakdown](#maintenance_breakdown)
* [Basic Examples](#basic_examples)
  * [Set Maintenance Info](#set_maintenance_info)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="maintenance_breakdown"></a>Maintenance Breakdown

By using the maintenance service and setting **access_locked** to true, the access token endpoint will be locked.  Be sure to [clear all existing tokens](https://github.com/knetikcloud/knetikcloud/wiki/Token-Service) as well if you want everyone off the system while it's locked.

The maintenance model and endpoints for maintenance retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Util_Maintenance).

## <a name="basic_examples"></a>Basic Examples

### <a name="set_maintenance_info"></a>Set Maintenance Info

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Util_Maintenance/setMaintenance)

`POST [YOUR_URL]/maintenance`

request body:

```javascript
{
  "access_locked": true,
  "details": {},
  "message": "Down for scheduled maintenance."
}
```

Now, when you call the /oauth/token endpoint...

response:

```javascript
{
	"code": 28,
	"result": [{
		"message": "The service is currently down for maintenance. Please check back later.",
		"field": null,
		"details": {
			"access_locked": true,
			"message": "Down for scheduled maintenance.",
			"details": {}
		}
	}],
	"request_id": "1520307857174-8361"
}
```

You can choose between the default system message, or your own, custom message.

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=Util_Maintenance).