<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/articles
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Content_Articles
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[category_service]: https://github.com/knetikcloud/knetikcloud/wiki/Category-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates

Articles are mainly text content. They can be news posts, information, terms of service, blog posts or any other use desired. They can be augmented with images and other data as needed. 

<blockquote>

**URI:** /articles

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** [Additional Properties][additional_properties], [Templates][templates]

**Prerequisites:** [Categories][category_service]

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Article Breakdown](#article_breakdown)
* [Basic Examples](#basic_examples)
  * [Creating an article](#creating_a_article)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="article_breakdown"></a>Article Breakdown

Articles consist mainly of a title and a body, both of which are text. They also support templates and additional properties which makes them much more flexible (see [Additional Properties][additional_properties] and [Templates][templates]). Articles are typically created and managed via the admin panel and retrieved via the API, but the full management CRUD is available for any programmatic management needs.

The article model and endpoints are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=/Content/Articles).

You can also perform article management in the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under Content > Articles.

## <a name="basic_examples"></a>Basic Examples

### <a name="creating_a_article"></a>Creating an article

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=/Content/Articles/createArticle)

`POST [YOUR_URL]/articles`

request body:

```javascript
{
  "active": true,
  "title": "Terms of Service",
  "body": "<p>Play <b>nice</b></p>",
  "category": {
    "id": "5a8708ce19b9624a3334fa73"
  },
  "tags": [
    "tos", "basic"
  ]
}
```

response:

```javascript
{
    "created_date": 1518806028,
    "updated_date": 1518806028,
    "id": "5a87240c19b9624a3334fa88",
    "category": {
        "name": "Information",
        "active": true,
        "id": "5a8708ce19b9624a3334fa73"
    },
    "tags": [
        "tos",
        "basic"
    ],
    "title": "Terms of Service",
    "active": true,
    "body": "<p>Play <b>nice</b></p>",
    "template": null,
    "additional_properties": {}
}
```

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=Content_Articles).