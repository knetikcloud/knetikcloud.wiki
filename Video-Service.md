<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/media/videos
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Media_Videos
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates


Videos are moving pictures, usually with sound.

<blockquote>

**URI:** /media/videos

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** [Additional Properties][additional_properties], [Templates][templates]

**Prerequisites:** [Categories](https://github.com/knetikcloud/knetikcloud/wiki/Category-Service), [Artists](https://github.com/knetikcloud/knetikcloud/wiki/Artist-Service)

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Video Breakdown](#video_breakdown)
* [Basic Examples](#basic_examples)
  * [Creating a video](#creating_a_video)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="video_breakdown"></a>Video Breakdown

Videos have a number of fields for information, though few are required. The rest are optional information your app can make use of as needed. They also support templates and additional properties which makes them much more flexible (see [Additional Properties][additional_properties] and [Templates][templates]). Videos can be created and managed both via the admin panel and the API, depending on the needs of your app.

When creating via admin, the video file will be uploaded and the url filled in automatically. To create programmatically you can fill in a url of an existing media or use the [Amazon Web Service: S3](https://github.com/knetikcloud/knetikcloud/wiki/Amazon-S3) to upload your file. The url may be an internal reference of some type if an actual url is not needed for your use-case.

The video model and endpoints for video retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Media_Videos).

You can also perform video management in the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under Media > Videos.

## <a name="basic_examples"></a>Basic Examples

### <a name="creating_a_video"></a>Creating a Video

[API Documentation](Media_Videos/addVideo)

`POST [YOUR_URL]/media/videos`

request body:

```javascript
{
  "name": "Thriller",
  "short_description": "Nice jacket",
  "long_description": "Dancing zombies and Vincent Price",
  "author": {
    "id": 1,
    "name": "Michael Jackson"
  },
  "category": {"id":"5a8708ce19b9624a3334fa73"},
  "size": 1234,
  "location": "https://docs.google.com/file/d/0B7g1h4sDEtjuZy1lWDBmTlBwZlk",
  "embed": "<embed>https://media3.giphy.com/media/sIIhZliB2McAo/giphy.gif</embed>",
  "mimeType": "video/mpg4",
  "extension": ".mp4",
  "authored": 1439326816000,
  "width": 400,
  "height": 200,
  "length": 7200
}
```

response:

```javascript
{
    "created_date": 1518809024,
    "updated_date": 1518809024,
    "id": 1,
    "name": "Thriller",
    "short_description": "Nice jacket",
    "long_description": "Dancing zombies and Vincent Price",
    "author": {
        "id": 1,
        "name": "Michael Jackson"
    },
    "size": 1234,
    "location": "https://docs.google.com/file/d/0B7g1h4sDEtjuZy1lWDBmTlBwZlk",
    "thumbnail": null,
    "embed": "<embed>https://media3.giphy.com/media/sIIhZliB2McAo/giphy.gif</embed>",
    "mime_type": null,
    "extension": ".mp4",
    "authored": 1518809024,
    "uploader": null,
    "contributors": null,
    "privacy": "private",
    "width": 400,
    "views": 0,
    "banned": false,
    "comments": null,
    "published": true,
    "active": true,
    "height": 200,
    "length": 7200,
    "tags": [],
    "category": {
        "id": "5a8708ce19b9624a3334fa73",
        "name": "Information"
    },
    "template": null,
    "additional_properties": {},
    "priority": 100
}
```

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=Media_Videos).