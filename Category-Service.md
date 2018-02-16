<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/categories
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Categories
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates


Categories are referenced by various other types in the system to help with organizing your content.

<blockquote>

**URI:** /categories

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** [Additional Properties][additional_properties], [Templates][templates]

**Prerequisites:** None

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Category Breakdown](#category_breakdown)
* [Basic Examples](#basic_examples)
  * [Creating a category](#creating_a_category)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="category_breakdown"></a>Category Breakdown

Categories consist simply of a name, id and active flag. They also support templates and additional properties which makes them much more flexible (see [Additional Properties][additional_properties] and [Templates][templates]). Categories are typically created and managed via the admin panel and can be retrieved via the API, but the full management CRUD is available for any programmatic management needs. Their main use is in being referenced by other resources and allowing for filtering to retrieve only the relevent data you need.

The category model and endpoints for category retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Categories).

You can also perform category management in the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under Content > Categories.

## <a name="basic_examples"></a>Basic Examples

### <a name="creating_a_category"></a>Creating a Category

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Categories/createCategory)

`POST [YOUR_URL]/categories`

request body:

```javascript
{
  "name": "Information",
  "active": true
}
```

response:

```javascript
{
    "id": "5a8708ce19b9624a3334fa73",
    "name": "Information",
    "template": null,
    "additional_properties": {},
    "active": true
}
```

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=Categories).