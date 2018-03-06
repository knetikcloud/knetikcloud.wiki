<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/search/index/devices
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Search
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates


Use Elasticsearch queries to pull information on various resources in the system.

<blockquote>

**URI:** /search/index/devices

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** None

**Prerequisites:** None

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Search Breakdown](#search_breakdown)
* [Basic Examples](#basic_examples)
  * [Basic search](#basic_search)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="search_breakdown"></a>Search Breakdown

Various resources in the system are cached in Elasticsearch to allow a greater degree of flexibility in querying for the data you want. Users, Devices, Objects and more are cached and can be searched using the Elasticsearch query language. Here is a [quick reference guide](http://elasticsearch-cheatsheet.jolicode.com/).

Due to schema constraints, [additional properties](https://github.com/stoutfiles/testwiki/wiki/Additional-Properties) are not indexed in the main index for each type of resource. However, if the property is listed explicitly in the resources [template](https://github.com/stoutfiles/testwiki/wiki/Templates) it will be included in a duplicate entry under an index for that template.

Some resource types are extended with additional related data. For example, the document for devices includes the user resource embedded within as it appears in its own index. This allows searching on sub details not normally available, like finding devics that belong to users that live in a particular state.

Note that the cache is not 100% real time. A delay of up to 2 seconds after a change has been made can be expected before it's reflected in the cache.

The endpoints for search are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Search). Individual models match the original resource's model with possible additions and the additional property behavior described above.

## <a name="basic_examples"></a>Basic Examples

### <a name="basic_search"></a>Basic Search

Theis basic endpoint allows you to pass an Elasticsearch query and retrieve the raw response. The example below searches the non-template version of devices for all records (the empty object body returns all records). Note the extra details in the "owner" sub-object.

[API Documentation](Search/searchIndex)

`POST [YOUR_URL]/search/index/devices`

request body:

```javascript
{ }
```

response:

```javascript
{
    "took": 72,
    "timed_out": false,
    "_shards": {
        "total": 5,
        "successful": 5,
        "failed": 0
    },
    "hits": {
        "total": 1,
        "max_score": 1,
        "hits": [
            {
                "_index": "redwidget-widgetone--devices",
                "_type": "devices",
                "_id": "home_router_1",
                "_score": 1,
                "_source": {
                    "id": "home_router_1",
                    "owner": {
                        "id": 1,
                        "username": "admin",
                        "email": "admin@knetik.com",
                        "fullname": "Default Admin",
                        "last_activity": 1520352695,
                        "country_code": "USA",
                        "password": "*****",
                        "tags": [],
                        "parents": [],
                        "children": [],
                        "es_metadata_id": "1",
                        "es_metadata_version": 1
                    },
                    "users": [
                        {
                            "id": 3,
                            "display_name": "Red Widget User 1",
                            "username": "redwidgetuser1"
                        }
                    ],
                    "device_type": "null",
                    "make": "Netgear",
                    "model": "AC 1200",
                    "name": "Home Router 1",
                    "created_date": 1518726808,
                    "updated_date": 1519665456,
                    "tags": []
                }
            }
        ]
    }
}
```
