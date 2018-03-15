<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/amazon/s3/signedposturl
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Amazon_Web_Services_S3
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates


Allow users to upload files.  

<blockquote>

**URI:** /amazon/s3/signedposturl

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** [Additional Properties][additional_properties], [Templates][templates]

**Prerequisites:** None

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [URL Breakdown](#url_breakdown)
* [Basic Examples](#basic_examples)
  * [Getting a URL](#getting_a_url)
  * [File Upload](#file_upload)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="url_breakdown"></a>URL Breakdown

KnetikCloud provides a secure way to allow users to upload files using Amazon's S3 for storage and hosting. To allow upload, give users the S3_USER [Permission](https://github.com/knetikcloud/knetikcloud/wiki/Permission-Service). They can then call a KnetikCloud endpoint to retrieve an upload url to send the file. The S3 account is created and handled by KnetikCloud so no further setup is need.

The url model and endpoints for url retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Amazon_Web_Services_S3).

## <a name="basic_examples"></a>Basic Examples

### <a name="getting_a_url"></a>Getting a URL

Call to get an upload url. Filename and content type specified with query parameters. The result object include the url to PUT the object to which comes with a time limit for security. As such, it should be requested when ready to upload. The cdn_url can be used to then retrieve the file after the upload.

[API Documentation](Amazon_Web_Services_S3/getSignedS3URL)

`GET [YOUR_URL]/amazon/s3/signedposturl?filename=kitsune.png&content_type=image/png`

response:

```javascript
{
    "id": 13,
    "action": "PUT",
    "filename": "kitsune.png",
    "url": "https://knetikcloud-sandbox.s3.amazonaws.com/redwidget-widgetone/upload/1d87e74a-e7f8-4e4a-ae28-c7e0fdc55fd1.png?X-Amz-Security-Token=LONG_TOKEN_STRING&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Date=20180315T193729Z&X-Amz-SignedHeaders=content-type%3Bhost&X-Amz-Expires=299&X-Amz-Credential=ASIAIDA4SKJX2SSKQV6A%2F20180315%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Signature=4fa4e4ec27c88bb93ac2ccfee9841f217736680dbee4c87bcbbce3b62bec9b51",
    "cdn_url": "https://s3.amazonaws.com/knetikcloud-sandbox/redwidget-widgetone/upload/1d87e74a-e7f8-4e4a-ae28-c7e0fdc55fd1.png",
    "user_id": 1,
    "object_key": "redwidget-widgetone/upload/1d87e74a-e7f8-4e4a-ae28-c7e0fdc55fd1.png",
    "created_date": 1521142649
}
```


### <a name="file_upload"></a>File Upload

Once you have an upload url you can either use Amazon's SDK to do the upload, or make a PUT to that address to upload the file data. If sending directly, one must also specify the Content-Type header with the same type provided in the query parameter used to get the url.

`PUT https://knetikcloud-sandbox.s3.amazonaws.com/redwidget-widgetone/upload/1d87e74a-e7f8-4e4a-ae28-c7e0fdc55fd1.png?X-Amz-Security-Token=LONG_TOKEN_STRING&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Date=20180315T193729Z&X-Amz-SignedHeaders=content-type%3Bhost&X-Amz-Expires=299&X-Amz-Credential=ASIAIDA4SKJX2SSKQV6A%2F20180315%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Signature=4fa4e4ec27c88bb93ac2ccfee9841f217736680dbee4c87bcbbce3b62bec9b51`

request headers:
`Content-Type: image/png`

request body: 
Raw file content blob.