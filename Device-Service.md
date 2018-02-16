<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/devices
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Devices
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/stoutfiles/testwiki/wiki/Additional-Properties
[templates]: https://github.com/stoutfiles/testwiki/wiki/Templates

The Device Service keeps track of devices (phones, PCs, TVs, thermostats, etc), and optionally, the users tied to those devices.  

<blockquote>

**URI:** /devices

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** [Additional Properties][additional_properties], [Templates][templates]

**Prerequisites:** None

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Device Breakdown](#device_breakdown)
* [Basic Examples](#basic_examples)
  * [Creating a device](#creating_a_device)
    * [Using Admin UI](#creating_a_device_admin)
    * [Using the API](#creating_a_device_api)
  * [Managing device users](#managing_device_users)
    * [Using Admin UI](#managing_device_users_admin)
    * [Using the API](#managing_device_users_api)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="device_breakdown"></a>Device Breakdown

What constitutes a device?  Any physical object that can be uniquely ID'd can be considered a device in our system.  The best use case, in our opinion, is an object under the umbrella of IoT(Internet of Things).  Many fields are optional so you have the freedom to define what a device is to you. 

The device model and endpoint for device creation can be described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Devices/createDevice).

You can also perform device management in the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under IoT > Devices.

## <a name="basic_examples"></a>Basic Examples

### <a name="creating_a_user"></a>Creating a Device

#### <a name="creating_a_user_admin"></a>Using Admin UI

Let's first create a device in the Admin Panel.  Select IoT > Devices.

![Navigation](https://github.com/knetikcloud/knetikcloud/blob/master/images/device-service/ds1.png)

Fill out the information relevant to your device.  The only thing required is an ID, everything else is optional.  For this example we'll also include a display name, make, and model.

![Device Form](https://github.com/knetikcloud/knetikcloud/blob/master/images/device-service/ds2-1.png)

Head back to the main list to see your new device.

![Device List](https://github.com/knetikcloud/knetikcloud/blob/master/images/device-service/ds3.png)

From the admin panel you will be able to edit and delete your devices as well.

#### <a name="creating_a_user_api"></a>Using the API

`POST [YOUR_URL]/devices`

request body:

```javascript
{
  "id": "home_router_1",
  "make": "Netgear",
  "model": "AC 1200",
  "name": "Home Router 1"
}
```

response:

```javascript
{
    "template": null,
    "id": "home_router_1",
    "owner": {
        "id": 1,
        "display_name": "admin",
        "avatar_url": null,
        "username": "admin"
    },
    "users": null,
    "serial": null,
    "mac_address": null,
    "device_type": null,
    "make": "Netgear",
    "model": "AC 1200",
    "os": null,
    "location": null,
    "name": "Home Router 1",
    "description": null,
    "created_date": 1518753314,
    "updated_date": 1518753314,
    "tags": [],
    "additional_properties": null
}
```

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=Devices).

### <a name="managing_device_users"></a>Managing Device Users

We will now add a user to our device.  For assistance in creating a user, please reference the [User Service](user_service) guide.  

#### <a name="managing_device_users_admin"></a>Using Admin UI

This is not currently supported by the Admin UI.  Coming soon!

#### <a name="managing_device_users_api"></a>Using the REST API

Inspecting the device created in the last example, **home_router_1**:

`GET [YOUR_URL]/devices/home_router_1`

response:

```javascript
{
    "template": null,
    "id": "home_router_1",
    "owner": {
        "id": 1,
        "display_name": "admin",
        "avatar_url": null,
        "username": "admin"
    },
    "users": null,
    "serial": null,
    "mac_address": null,
    "device_type": "null",
    "make": "Netgear",
    "model": "AC 1200",
    "os": null,
    "location": null,
    "name": "Home Router 1",
    "description": null,
    "created_date": 1518726808,
    "updated_date": 1518727674,
    "tags": [],
    "additional_properties": null
}
```

Adding a user to the device (in this example, user 3, redwidgetuser1):

`POST [YOUR_URL]/devices/home_router_1`

request body:

```javascript
[{"id": 3}]
```

response:

```javascript
{
    "template": null,
    "id": "home_router_1",
    "owner": {
        "id": 1,
        "display_name": "admin",
        "avatar_url": null,
        "username": "admin"
    },
    "users": [
        {
            "id": 3,
            "display_name": "Red Widget User 1",
            "avatar_url": null,
            "username": "redwidgetuser1"
        }
    ],
    "serial": null,
    "mac_address": null,
    "device_type": "null",
    "make": "Netgear",
    "model": "AC 1200",
    "os": null,
    "location": null,
    "name": "Home Router 1",
    "description": null,
    "created_date": 1518726808,
    "updated_date": 1518727674,
    "tags": [],
    "additional_properties": null
}
```