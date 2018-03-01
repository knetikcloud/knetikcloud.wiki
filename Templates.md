<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/REPLACE_URI
[swagger_api]: https://sandbox.knetikcloud.com/api.html
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates

Templates allow you to define requirements for a resource's additional properties.  Most resources in KnetikCloud allow for templates.

<blockquote>

**URI:** /[supported_service]/templates

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** None

**Prerequisites:** [Additional Properties](additional_properties)

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Template Breakdown](#template_breakdown)
* [Basic Examples](#basic_examples)
  * [Creating a template](#creating_a_template)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="template_breakdown"></a>Template Breakdown

Templates let you define a number of properties that must be defined in your resource's additional properties IF your resource uses the template.  This is especially useful in admin, as it will auto-populate all the fields you need to fill in if you are creating resources from the admin panel(and we always encourage that!).

The template models and endpoints for template retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html) for the services that support templates.

You can also perform template management in the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under Settings > Templates.

## <a name="basic_examples"></a>Basic Examples

In this example, we will create a template for a group, and force groups with this template to define their favorite animal.

### <a name="creating_a_template"></a>Creating a Template

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Users_Groups/createGroupTemplate)

`POST [YOUR_URL]/users/groups/templates`

request body:

```javascript
{
	"name": "group_template_1",
	"properties": [{
		"name": "favorite_animal",
		"type": "text",
		"required": true,
		"max_length": 30
	}],
	"type_hint": "group"
}
```

response:

```javascript
{
	"created_date": 1519884718,
	"updated_date": 1519884718,
	"id": "5a9799ae6840697b84e73d46",
	"name": "group_template_1",
	"properties": [{
		"name": "favorite_animal",
		"type": "text",
		"required": true,
		"description": null,
		"friendly_name": null,
		"options_url": null,
		"option_label_path": null,
		"option_value_path": null,
		"max_length": 30,
		"field_list": {
			"property_type": "text",
			"property_fields": [{
				"name": "value",
				"type": "string",
				"description": "The value",
				"required": false,
				"valid_values": null,
				"inner_type": null,
				"inner_type_fields": null
			}, {
				"name": "type",
				"type": "string",
				"description": "The type of the property. Used for polymorphic type recognition and thus must match an expected type with additional properties.",
				"required": true,
				"valid_values": null,
				"inner_type": null,
				"inner_type_fields": null
			}],
			"property_definition_fields": [{
				"name": "max_length",
				"type": "integer",
				"description": "If provided, the maximum length of the text",
				"required": false,
				"valid_values": null,
				"inner_type": null,
				"inner_type_fields": null
			}, {
				"name": "name",
				"type": "string",
				"description": "The name of the property",
				"required": true,
				"valid_values": null,
				"inner_type": null,
				"inner_type_fields": null
			}, {
				"name": "type",
				"type": "string",
				"description": "The type of the property. Used for polymorphic type recognition and thus must match an expected type with additional properties.",
				"required": true,
				"valid_values": null,
				"inner_type": null,
				"inner_type_fields": null
			}, {
				"name": "required",
				"type": "boolean",
				"description": "Whether the property is required",
				"required": true,
				"valid_values": null,
				"inner_type": null,
				"inner_type_fields": null
			}, {
				"name": "description",
				"type": "string",
				"description": "The description of the property",
				"required": false,
				"valid_values": null,
				"inner_type": null,
				"inner_type_fields": null
			}, {
				"name": "friendly_name",
				"type": "string",
				"description": "The friendly front-facing name of the property",
				"required": false,
				"valid_values": null,
				"inner_type": null,
				"inner_type_fields": null
			}, {
				"name": "options_url",
				"type": "string",
				"description": "URL of service containing the property options (assumed JSON array)",
				"required": false,
				"valid_values": null,
				"inner_type": null,
				"inner_type_fields": null
			}, {
				"name": "option_label_path",
				"type": "string",
				"description": "The JSON path to the option label",
				"required": false,
				"valid_values": null,
				"inner_type": null,
				"inner_type_fields": null
			}, {
				"name": "option_value_path",
				"type": "string",
				"description": "The JSON path to the option value",
				"required": false,
				"valid_values": null,
				"inner_type": null,
				"inner_type_fields": null
			}]
		}
	}],
	"allow_additional": true
}
```

Note the **id** value here, that is how we will assign templates to resources.

Now, if we try to create a group with that template and ignore that additional property...

`POST [YOUR_URL]/users/groups/template`

request body:

```javascript
{
	"template": "5a9799ae6840697b84e73d46",
	"additional_properties": {},
	"unique_name": "orange_team",
	"name": "Orange Team",
	"status": "open"
}
```

response:

```javascript
{
	"code": 511,
	"result": [{
		"message": "The template is missing a property: favorite_animal",
		"field": null,
		"details": null
	}],
	"request_id": "1519885348195-8731"
}
```

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html).