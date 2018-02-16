<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/media/artists
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Media_Artists
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates


Artists are individuals or groups that have created media. 

<blockquote>

**URI:** /media/artists

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** [Additional Properties][additional_properties], [Templates][templates]

**Prerequisites:** None

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Artist Breakdown](#artist_breakdown)
* [Basic Examples](#basic_examples)
  * [Creating an artist](#creating_an_artist)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="artist_breakdown"></a>Artist Breakdown

Artist information includes name, description and dates. They also support templates and additional properties which makes them much more flexible (see [Additional Properties][additional_properties] and [Templates][templates]). Artists can be created and managed both via the admin panel and the API, depending on the needs of your app.
Artists can then be referenced by [Videos](https://github.com/knetikcloud/knetikcloud/wiki/Video-Service). Additional information, such as which videos they have contributed to, will be updated automatically.

The artist model and endpoints for artist retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Media_Artists).

You can also perform artist management in the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under Media > Artists.

## <a name="basic_examples"></a>Basic Examples

### <a name="creating_an_artist"></a>Creating an Artist

[API Documentation](Media_Artists/addArtist)

`POST [YOUR_URL]/media/artists`

request body:

```javascript
{
  "name": "Michael Jackson",
  "shortDescription": "King of Pop",
  "longDescription": "King of Pop, Singer, Producer, Actor!",
  "born": "1970/11/21",
  "died": "2010/12/31"
}
```

response:

```javascript
{
    "created_date": 1518807401,
    "updated_date": 1518807401,
    "id": 1,
    "name": "Michael Jackson",
    "short_description": "King of Pop",
    "long_description": "King of Pop, Singer, Producer, Actor!",
    "born": "1970/11/21",
    "died": "2010/12/31",
    "priority": 100,
    "contributions": [],
    "contribution_count": 0,
    "template": null,
    "additional_properties": {}
}
```

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=Media/Artists).