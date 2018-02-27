<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/configs
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Configs
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates

The config service holds the global configurable settings of KnetikCloud as well as lets you create your own global settings to reference.

<blockquote>

**URI:** /configs

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** [Additional Properties][additional_properties], [Templates][templates]

**Prerequisites:** None

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Config Breakdown](#config_breakdown)
* [Basic Examples](#basic_examples)
  * [Creating a Config](#creating_a_config)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="config_breakdown"></a>Config Breakdown

Configs hold the global settings for each service as well as overall settings for all services.  Common use cases are configuring your keys for a payment method, using an AWS S3 bucket, changing email/texting strategies, defining what must be unique about a user, and much more.

The config model and endpoints for config retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Configs).

You can also perform config management in the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under Settings > Settings.

## <a name="basic_examples"></a>Basic Examples

### <a name="creating_a_config"></a>Creating a Config

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Configs/createConfig)

`POST [YOUR_URL]/configs`

request body:

```javascript
{
  "description": "This is a link to my favorite search engine.",
  "name": "favorite_search_engine",
  "public_read": true,
  "value": "https://www.google.com/"
}
```

response:

```javascript
{
    "name": "favorite_search_engine",
    "value": "https://www.google.com/",
    "description": "This is a link to my favorite search engine.",
    "public_read": true
}
```

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=Configs).