<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/messaging/templates
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Messaging
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates


String templates for use in [Notifications](https://github.com/knetikcloud/knetikcloud/wiki/Notification-Service) or external needs.

<blockquote>

**URI:** /messaging/templates

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** None

**Prerequisites:** None

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Template Breakdown](#template_breakdown)
* [Basic Examples](#basic_examples)
  * [Creating a template](#creating_a_template)
  * [Compiling a template](#compiling_a_template)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="template_breakdown"></a>Template Breakdown

A message template is a named string in [Apache Velocity](http://velocity.apache.org/engine/1.7/user-guide.html) format. Is used by [Notifications](https://github.com/knetikcloud/knetikcloud/wiki/Notification-Service) to format the outgoing messages. Can also be used to compile a string directly.

The template model and endpoints for template retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Messaging).

## <a name="basic_examples"></a>Basic Examples

### <a name="creating_a_template"></a>Creating a Template

[API Documentation](Messaging/createMessageTemplate)

`POST [YOUR_URL]/messaging/templates`

request body:

```javascript
{
  "id": "hello_world",
  "content": "Hello $name and welcome!",
  "name": "Hello World",
  "tags": [
    "hello", "intro"
  ]
}
```

response:

```javascript
{
    "id": "hello_world",
    "name": "Hello World",
    "content": "Hello $name and welcome!",
    "tags": [
        "intro",
        "hello"
    ]
}
```

### <a name="compiling_a_template"></a>Compiling a Template

The compile endpoint lets you compile one or more messages from templates. The response has a property for each template with the id as the key and the compiled messages as the value.

[API Documentation](Messaging/compileMessageTemplate)

`POST [YOUR_URL]/messaging/templates/compilations`

request body:

```javascript
{
  "ids": [
    "hello_world"
  ],
  "data": {
    "name": "Bob"
  }
}
```

response:

```javascript
{
    "hello_world": "Hello Bob and welcome!"
}
```

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=Messaging).