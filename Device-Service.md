<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/devices
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Devices
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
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
  * [Managing device users](#managing_deice_users)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="device_breakdown"></a>Device Breakdown

What constitutes a device?  Any physical object that can be uniquely ID'd can be considered a device in our system.  The best use case, in our opinion, is an object under the umbrella of IoT(Internet of Things).  The device model and endpoint for device creation can be described [here](https://sandbox.knetikcloud.com/api.html?ref=Devices/createDevice).  Many fields are optional so you have the freedom to define what a device is to you. 

You can also perform device management in the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under IoT > Devices.

## <a name="basic_examples"></a>Basic Examples

### <a name="creating_a_user"></a>Creating a Device

Let's first create a device in the Admin Panel.  Select IoT > Devices.

![](insert image 1)

Fill out the information relevant to your device.  The only thing required is an ID, everything else is optional.  For this example we'll also include a display name, make, and model.

![](insert image 2)

Head back to the main list to see your new device.

![](insert image 3)

From the admin panel you will be able to edit and delete your devices as well.

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=Devices).

### <a name="managing_device_users"></a>Managing Device Users

We will now add a user to our device.  For assistance in creating a user, please reference the [user service](user_service) guide.  

[THIS SECTION WAITING ON AN ADMIN FIX]



