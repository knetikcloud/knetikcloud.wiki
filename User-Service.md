<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/users
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Users
[additional_properties]: https://github.com/stoutfiles/testwiki/wiki/Additional-Properties
[templates]: https://github.com/stoutfiles/testwiki/wiki/Templates

This is the most important module in the KnetikCloud eco-system. A lot of different modules leverage it to associate resources with authenticated users, although not strictly required. It provides a lot of powerful features needed in most online games and applications.

<blockquote>

**URI:** /users

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** [Additional Properties][additional_properties], [Templates][templates]

**Prerequisites:** None

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Registration](#registration)
  * [Default vs Custom Role](#default_vs_custom_role)
  * [Linking your own users](#linking_your_own_users)
* [Basic Examples](#basic_examples)
  * [Creating a user](#creating_a_user)
    * [Using Admin UI](#creating_a_user_admin)
    * [Using the API](#creating_a_user_api)
  * [Password Change](#password_change)
    * [Using Admin UI](#password_change_admin)
    * [Using the API](#password_change_api)
* [Advanced Examples](#advanced_examples)
  * [User Messages](#user_messages)
  * [Password Reset](#password_reset)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="registration"></a>Registration

For users to be authenticated and access protected endpoints, they must first be registered in the system. If you already have your own user management system, you will still need to create user accounts in KnetikCloud and pair them with your own, as described in the next section.

You can register users by calling the POST /users endpoint. This is one of the few POST endpoints that are actually public and cannot be blocked at the time of writing. This means users can call this endpoint directly from the client (browser for example) without requiring any credential of any sort.

The user resource is pretty self explanatory, and supports additional properties to augment the default ones. There is only a minimun information required, only the necessary properties to enable authentication and uniquely identify accounts

### <a name="default_vs_custom_role"></a>Default vs Custom Role

By default, the system provides a rule to automatically assign ROLE_USER to newly created users. This can be overwritten by updating the BRE rule in the control panel and specifying your own ROLE. The rule can also be disabled to allow for account verification for example. In this case you will need to create an additional rule to assign the desired role with your own conditions.

You can also assign a role directly in the control panel. Admin users by default will need to register as regular users, and be upgraded by a peer. This could be automated by building a custom rule that look for a secret key in one of the user's additional properties.

### <a name="linking_your_own_users"></a>Linking your own users

If you manage your own users, you will be required to declare them to KnetikCloud if you want them to do anything useful in our system. The easiest way to do this is to register the users with KnetikCloud at the same time as you're registering them in your system and copy the KnetikCloud user ID in your own database for future reference.

## <a name="basic_examples"></a>Basic Examples

### <a name="creating_a_user"></a>Creating a user

#### <a name="creating_a_user_admin"></a>Using Admin UI

Select the User Service under Users > Users.

![Navigation Users](https://github.com/knetikcloud/knetikcloud/blob/master/images/user-service/us1.png)

Currently we have one user we can see, admin (which is who we are logged in as.)  Let's create another.  In the upper right corner, click the "Add New ->" button to begin adding a new user.

The following fields are required to create a new user: username, email, and password.  In this example I fill out these three (hiding my email and password) and give the user a display name as well.

![User Creation](https://github.com/knetikcloud/knetikcloud/blob/master/images/user-service/us2.png)

Scroll down to the bottom right corner and click "Save and Close".  We will then return to the previous user list and see our new user.

![User Added](https://github.com/knetikcloud/knetikcloud/blob/master/images/user-service/us3.png)

#### <a name="creating_a_user_api"></a>Using the API

Note that users can't be deleted, so we will be making a second user after following the Admin UI example above.  We are making a call to the POST [/users](https://sandbox.knetikcloud.com/api.html?ref=Users/createUser) endpoint.

`POST [YOUR_URL]/users`

request body: (the password and email that was submitted has been replaced with "****" since this is not public information.  Please replace these fields with a password and email you have control over if you are following this example on your domain.

```javascript
{
            "username": "redwidgetuser2",
	    "password": "****",
            "display_name": "Red Widget User 2",
            "email": "****"
}
```
response: (the email address has again been replaced here)

```javascript
{
    "id": 4,
    "username": "redwidgetuser2",
    "display_name": "Red Widget User 2",
    "avatar_url": null,
    "email": "redwidgetuser2@mailinator.com",
    "fullname": null,
    "member_since": 1518757541,
    "last_updated": 1518757541,
    "last_activity": null,
    "country_code": "USA",
    "timezone_code": null,
    "currency_code": "USD",
    "language_code": null,
    "template": null,
    "additional_properties": null,
    "mobile_number": null,
    "first_name": null,
    "last_name": null,
    "gender": null,
    "address": null,
    "address2": null,
    "city": null,
    "state": null,
    "postal_code": null,
    "description": null,
    "date_of_birth": null,
    "password": "*****",
    "tags": [],
    "parents": [],
    "children": []
}
```

### <a name="password_change"></a>Password Change

#### <a name="password_change_admin"></a>Using Admin UI

Go to Users > Users and click on the user you'd like to change the password for.  In this example, we are selecting **redwidgetuser2**.

![User redwidgetuser2](https://github.com/knetikcloud/knetikcloud/blob/master/images/user-service/us4.png)

Select the "Change Password" button.  From here, enter the new password twice, and click "Update".

![Password Update](https://github.com/knetikcloud/knetikcloud/blob/master/images/user-service/us5.png)

#### <a name="password_change_api"></a>Using the API

We will making a PUT call to the [/users/{id}/password endpoint](https://sandbox.knetikcloud.com/api.html?ref=Users/setPassword).  The id of our user is 4.

`PUT [YOUR_URL]/users/4/password`

request body:

```javascript
{
  "value": "nd8der9f3gfn"
}
```

## <a name="advanced_examples"></a>Advanced Examples

### <a name="user_messages"></a>User Messages

Example coming soon!

### <a name="user_messages"></a>Password Reset

Example coming soon!

