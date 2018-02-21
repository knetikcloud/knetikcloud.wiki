<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/bre/variable-types
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Rule_Engine_Variables
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates


Variable types ensure that data within the [Rule Engine](https://github.com/knetikcloud/knetikcloud/wiki/Rule-Engine) is mapped apropriately.

<blockquote>

**URI:** /bre/variable-types

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** None

**Prerequisites:** None

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Variables Breakdown](#variables_breakdown)
* [Basic Examples](#basic_examples)
  * [Listing variable types](#listing_variable_types)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="variables_breakdown"></a>Variables Breakdown

The data in [Triggers](https://github.com/knetikcloud/knetikcloud/wiki/Rule-Engine-Triggers), the parameters for [Actions](https://github.com/knetikcloud/knetikcloud/wiki/Rule-Engine-Actions), the returns from operations and more are all typed. There are a few base types (integer, string, boolean, etc) and many specialized types that extend them (user, invoice, etc). When building a [Rule](https://github.com/knetikcloud/knetikcloud/wiki/Rule-Engine-Rules), types must match up to ensure that when an action needs a user it doesn't instead get an article.

A few of these types are marked as "enumerable", like user, indicating they come from a set endpoint and can be listed. They also tend to have additional sub-properties available, such as user.username. The variable type model and endpoints for retrieval are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Rule_Engine_Variables). These endpoints are mainly for informational use to populate listings, but are provided for the curious. In general, one need only use the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) to work with rules and triggers, and the types will be listed there.

## <a name="basic_examples"></a>Basic Examples

### <a name="listing_variable_types"></a>Listing  Variable Types

[API Documentation](Rule_Engine_Variables/getBREVariableTypes)

`GET [YOUR_URL]/bre/variable-types`

response:

```javascript
[
    {
        "name": "date",
        "base": "date",
        "enumerable": false
    },
    {
        "name": "country",
        "base": "string",
        "enumerable": false
    },
...
]
```

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=Rule_Engine_Variables).