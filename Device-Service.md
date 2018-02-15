<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/devices
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Devices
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
  * [Managing device users](#password_reset)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="device_breakdown"></a>Device Breakdown

What constitutes a device?  Any physical object that can be uniquely ID'd can be considered a device in our system.  The best use case, in our opinion, is an object under the umbrella of IoT(Internet of Things).  The device model and endpoint for device creation can be described [here](https://sandbox.knetikcloud.com/api.html?ref=Devices/createDevice).  Many fields are optional 

You can also perform device management in the Admin Panel under IoT > Devices.

## <a name="basic_examples"></a>Basic Examples

### <a name="creating_a_user"></a>Creating a device

orem ipsum dolor sit amet, consectetur adipiscing elit. Suspendisse et augue sed est pellentesque fringilla quis eu est. Pellentesque et velit et velit ultricies viverra. Nulla egestas viverra aliquet. Etiam non ex risus. Phasellus ultrices felis tortor, sed dictum risus consectetur a. Nulla facilisi. Nunc commodo dolor non ligula venenatis pretium non ut dui. Orci varius natoque penatibus et magnis dis parturient montes, nascetur ridiculus mus. Pellentesque sapien ipsum, hendrerit et laoreet eget, pharetra non nisi. Ut vel ante ornare, molestie est sit amet, pellentesque nunc.

Maecenas ac mattis libero, ac tempus risus. Fusce dolor urna, tempor vehicula blandit placerat, placerat vitae justo. Maecenas condimentum tincidunt leo et sagittis. Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas. Pellentesque luctus turpis quis orci condimentum, et egestas erat suscipit. Etiam at feugiat libero, eu commodo ante. Mauris vitae arcu imperdiet justo faucibus viverra. Donec consequat convallis massa quis lobortis. Donec porttitor dolor id suscipit rutrum. Sed interdum tristique urna eu varius. Integer et ultrices mi. Maecenas tempus mi ultricies augue porttitor placerat. Vestibulum a libero et mi rhoncus bibendum at aliquam lacus.

In gravida augue lectus, ac condimentum felis sollicitudin vitae. Sed dolor augue, euismod sit amet hendrerit maximus, sagittis sed quam. Sed suscipit urna eget mauris tristique, ut rhoncus sapien fringilla. Sed tristique ut lacus non consectetur. Mauris nulla lectus, porta sed convallis et, luctus vel sapien. Maecenas aliquam elementum leo, et feugiat massa. Donec non elit vel magna vehicula convallis. Vestibulum ante ipsum primis in faucibus orci luctus et ultrices posuere cubilia Curae; Fusce et velit sed ante commodo iaculis eget non dui. Cras consequat vestibulum mollis. Donec egestas urna vitae egestas mollis. Aliquam vel quam id sapien rutrum placerat. Nunc at auctor dolor, eu volutpat lorem.

Vivamus tempus sem non lectus vulputate, et pellentesque enim bibendum. Etiam aliquet, libero sed molestie cursus, dui magna porta dui, consectetur mollis nisl elit nec velit. Suspendisse facilisis sem pharetra felis convallis gravida. Donec sit amet purus non dolor placerat blandit. Sed id elementum lacus. Etiam eu dolor nisl. Vestibulum ante ipsum primis in faucibus orci luctus et ultrices posuere cubilia Curae; Morbi fermentum cursus tristique. Nullam rutrum felis lacinia, ornare velit eget, rhoncus justo.

Duis hendrerit id risus quis accumsan. Etiam ornare diam metus, a blandit ligula lobortis at. Praesent molestie diam ac dui dictum gravida. Morbi fringilla eros sit amet augue molestie lacinia. Phasellus metus nibh, iaculis sit amet bibendum a, gravida vitae arcu. Mauris gravida orci erat, vel convallis est blandit et. Mauris eget erat mollis, pulvinar velit eu, consequat leo. Integer laoreet id urna et porttitor. Ut accumsan mattis nunc et mattis. Etiam eleifend metus eget cursus tincidunt.

### <a name="password_reset"></a>Password Reset

orem ipsum dolor sit amet, consectetur adipiscing elit. Suspendisse et augue sed est pellentesque fringilla quis eu est. Pellentesque et velit et velit ultricies viverra. Nulla egestas viverra aliquet. Etiam non ex risus. Phasellus ultrices felis tortor, sed dictum risus consectetur a. Nulla facilisi. Nunc commodo dolor non ligula venenatis pretium non ut dui. Orci varius natoque penatibus et magnis dis parturient montes, nascetur ridiculus mus. Pellentesque sapien ipsum, hendrerit et laoreet eget, pharetra non nisi. Ut vel ante ornare, molestie est sit amet, pellentesque nunc.

Maecenas ac mattis libero, ac tempus risus. Fusce dolor urna, tempor vehicula blandit placerat, placerat vitae justo. Maecenas condimentum tincidunt leo et sagittis. Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas. Pellentesque luctus turpis quis orci condimentum, et egestas erat suscipit. Etiam at feugiat libero, eu commodo ante. Mauris vitae arcu imperdiet justo faucibus viverra. Donec consequat convallis massa quis lobortis. Donec porttitor dolor id suscipit rutrum. Sed interdum tristique urna eu varius. Integer et ultrices mi. Maecenas tempus mi ultricies augue porttitor placerat. Vestibulum a libero et mi rhoncus bibendum at aliquam lacus.

In gravida augue lectus, ac condimentum felis sollicitudin vitae. Sed dolor augue, euismod sit amet hendrerit maximus, sagittis sed quam. Sed suscipit urna eget mauris tristique, ut rhoncus sapien fringilla. Sed tristique ut lacus non consectetur. Mauris nulla lectus, porta sed convallis et, luctus vel sapien. Maecenas aliquam elementum leo, et feugiat massa. Donec non elit vel magna vehicula convallis. Vestibulum ante ipsum primis in faucibus orci luctus et ultrices posuere cubilia Curae; Fusce et velit sed ante commodo iaculis eget non dui. Cras consequat vestibulum mollis. Donec egestas urna vitae egestas mollis. Aliquam vel quam id sapien rutrum placerat. Nunc at auctor dolor, eu volutpat lorem.

Vivamus tempus sem non lectus vulputate, et pellentesque enim bibendum. Etiam aliquet, libero sed molestie cursus, dui magna porta dui, consectetur mollis nisl elit nec velit. Suspendisse facilisis sem pharetra felis convallis gravida. Donec sit amet purus non dolor placerat blandit. Sed id elementum lacus. Etiam eu dolor nisl. Vestibulum ante ipsum primis in faucibus orci luctus et ultrices posuere cubilia Curae; Morbi fermentum cursus tristique. Nullam rutrum felis lacinia, ornare velit eget, rhoncus justo.

Duis hendrerit id risus quis accumsan. Etiam ornare diam metus, a blandit ligula lobortis at. Praesent molestie diam ac dui dictum gravida. Morbi fringilla eros sit amet augue molestie lacinia. Phasellus metus nibh, iaculis sit amet bibendum a, gravida vitae arcu. Mauris gravida orci erat, vel convallis est blandit et. Mauris eget erat mollis, pulvinar velit eu, consequat leo. Integer laoreet id urna et porttitor. Ut accumsan mattis nunc et mattis. Etiam eleifend metus eget cursus tincidunt.

## <a name="advanced_examples"></a>Advanced Examples

### <a name="user_messages"></a>User Messages

orem ipsum dolor sit amet, consectetur adipiscing elit. Suspendisse et augue sed est pellentesque fringilla quis eu est. Pellentesque et velit et velit ultricies viverra. Nulla egestas viverra aliquet. Etiam non ex risus. Phasellus ultrices felis tortor, sed dictum risus consectetur a. Nulla facilisi. Nunc commodo dolor non ligula venenatis pretium non ut dui. Orci varius natoque penatibus et magnis dis parturient montes, nascetur ridiculus mus. Pellentesque sapien ipsum, hendrerit et laoreet eget, pharetra non nisi. Ut vel ante ornare, molestie est sit amet, pellentesque nunc.

Maecenas ac mattis libero, ac tempus risus. Fusce dolor urna, tempor vehicula blandit placerat, placerat vitae justo. Maecenas condimentum tincidunt leo et sagittis. Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas. Pellentesque luctus turpis quis orci condimentum, et egestas erat suscipit. Etiam at feugiat libero, eu commodo ante. Mauris vitae arcu imperdiet justo faucibus viverra. Donec consequat convallis massa quis lobortis. Donec porttitor dolor id suscipit rutrum. Sed interdum tristique urna eu varius. Integer et ultrices mi. Maecenas tempus mi ultricies augue porttitor placerat. Vestibulum a libero et mi rhoncus bibendum at aliquam lacus.

In gravida augue lectus, ac condimentum felis sollicitudin vitae. Sed dolor augue, euismod sit amet hendrerit maximus, sagittis sed quam. Sed suscipit urna eget mauris tristique, ut rhoncus sapien fringilla. Sed tristique ut lacus non consectetur. Mauris nulla lectus, porta sed convallis et, luctus vel sapien. Maecenas aliquam elementum leo, et feugiat massa. Donec non elit vel magna vehicula convallis. Vestibulum ante ipsum primis in faucibus orci luctus et ultrices posuere cubilia Curae; Fusce et velit sed ante commodo iaculis eget non dui. Cras consequat vestibulum mollis. Donec egestas urna vitae egestas mollis. Aliquam vel quam id sapien rutrum placerat. Nunc at auctor dolor, eu volutpat lorem.

Vivamus tempus sem non lectus vulputate, et pellentesque enim bibendum. Etiam aliquet, libero sed molestie cursus, dui magna porta dui, consectetur mollis nisl elit nec velit. Suspendisse facilisis sem pharetra felis convallis gravida. Donec sit amet purus non dolor placerat blandit. Sed id elementum lacus. Etiam eu dolor nisl. Vestibulum ante ipsum primis in faucibus orci luctus et ultrices posuere cubilia Curae; Morbi fermentum cursus tristique. Nullam rutrum felis lacinia, ornare velit eget, rhoncus justo.

Duis hendrerit id risus quis accumsan. Etiam ornare diam metus, a blandit ligula lobortis at. Praesent molestie diam ac dui dictum gravida. Morbi fringilla eros sit amet augue molestie lacinia. Phasellus metus nibh, iaculis sit amet bibendum a, gravida vitae arcu. Mauris gravida orci erat, vel convallis est blandit et. Mauris eget erat mollis, pulvinar velit eu, consequat leo. Integer laoreet id urna et porttitor. Ut accumsan mattis nunc et mattis. Etiam eleifend metus eget cursus tincidunt.