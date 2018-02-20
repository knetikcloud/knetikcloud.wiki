<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/vendors
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Store_Vendors
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates

The Store Vendor Service allows you to define multiple sellers for your storefront. 

<blockquote>

**URI:** /vendors

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** [Additional Properties][additional_properties], [Templates][templates]

**Prerequisites:** None

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Vendor Breakdown](#vendor_breakdown)
* [Basic Examples](#basic_examples)
  * [Creating a Vendor](#creating_a_vendor)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="vendor_breakdown"></a>Vendor Breakdown

When creating a store, you are welcome to use the default vendor we have supplied for you, "knetik".  However, we advise you to create your own vendor for your company.  If you are a middleman allowing others to create their own storefronts, then you would use this service to create vendors for each seller.

The vendor model and endpoints for vendor retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Store_Vendors).

You can also perform vendor management in the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under Store > Vendors.

## <a name="basic_examples"></a>Basic Examples

### <a name="creating_a_vendor"></a>Creating a Vendor

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Store_Vendors/createVendor)

`POST [YOUR_URL]/vendors`

request body:

```javascript
{
  "name": "BlueGizmo",
  "active": true
}
```

response:

```javascript
{
    "id": 4,
    "name": "BlueGizmo",
    "active": true,
    "url": null,
    "sales_email": null,
    "support_email": null,
    "primary_contact_name": null,
    "primary_contact_phone": null,
    "primary_contact_email": null,
    "description": null,
    "image_url": null,
    "create_date": 1518808361,
    "update_date": 1518808361,
    "manual_approval": false,
    "template": null,
    "additional_properties": null
}
```

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=REPLACE_SWAGGER_REF).