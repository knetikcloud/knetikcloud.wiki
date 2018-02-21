<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/bre/expressions
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Rule_Engine_Expressions
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates


Expressions map and manipulate data within the [Rule Engine](https://github.com/knetikcloud/knetikcloud/wiki/Rule-Engine).

<blockquote>

**URI:** /bre/expressions

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** [Additional Properties][additional_properties], [Templates][templates]

**Prerequisites:** None

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Expression Breakdown](#expression_breakdown)
* [Basic Examples](#basic_examples)
  * [Listing expressions](#listing_expressions)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="expression_breakdown"></a>Expression Breakdown

When building a [Rule](https://github.com/knetikcloud/knetikcloud/wiki/Rule-Engine-Rules), one uses expressions to build an optional condition and to map data for actions. There are a number of different expression types that provide data, like "constant" and "parameter", and some that take data in from expressions to return a different value, like the various operations or globals with their scopes. When creating a rule in the  [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel), the various expression types will be available for selection and use and need not be managed directly.

The expression type model and endpoints for retrieval are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Rule_Engine_Expressions). These endpoints are mainly for informational use to populate listings, but are provided for the curious. In general, one need only use the Admin Panel to work with rules and the expressions will be listed there.
## <a name="basic_examples"></a>Basic Examples

### <a name="listing_expressions"></a>Listing Expressions

[API Documentation](Rule_Engine_Expressions/getBREExpressions)

`GET [YOUR_URL]/bre/expressions`

response:

```javascript
[
    {
        "type": "global",
        "global_def_id": null,
        "scopes": null,
        "definition": "An expression that resolves to a variable shared by the entire engine. Globals are useful to keep track of data between events, and a number of operations are provided to manipulate and use them. Globals are scoped, which means their value can be tied to a specific context. For example, a global variable scoped to a user can be bound to the user ID provided in the event trigger. In that case there will be one copy of the variable per user. Very useful to increment counters for example."
    },
    {
        "type": "parameter",
        "of": null,
        "value": null,
        "definition": "An expression that resolves to a value of the event/trigger property at runtime. You must provide the expected type of the data in the 'of' field. the 'value' field is the name of the property to resolve to. (Ex: {value: 'owner', 'of: 'user'} will extract the value of the 'owner' field in the event, and it's a user type"
    },
...
]
```