<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/users/ID/inventory
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Users_Inventory
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates


A user's inventory holds the [Store Items](https://github.com/knetikcloud/knetikcloud/wiki/Store-Service) and [Entitlement Items](https://github.com/knetikcloud/knetikcloud/wiki/Entitlement-Service) they have purchased or been awarded.

<blockquote>

**URI:** /users/ID/inventory

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** None

**Prerequisites:**  [Store Items](https://github.com/knetikcloud/knetikcloud/wiki/Store-Service), [Entitlement Items](https://github.com/knetikcloud/knetikcloud/wiki/Entitlement-Service)

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Inventory Breakdown](#inventory_breakdown)
  * [Inventory Behaviors](#inventory_behaviors)
* [Basic Examples](#basic_examples)
  * [Awarding an inventory](#awarding_an_inventory)
  * [Removing inventory](#removing_inventory)
  * [Listing inventory](#listing_inventory)
  * [Using inventory](#using_inventory)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="inventory_breakdown"></a>Inventory Breakdown

When a user purchases an item in the store or has been awarded it in some way, and that item has the "Fulfillable" behavior with type "inventory", that item will be added to the user's inventory. From there, the user is entitled to the item and can gain access through it, such as the entitlement requirement for an [Activity](https://github.com/knetikcloud/knetikcloud/wiki/Activities) or an external system. Various behaviors modify the life cycle of an inventory item, as does the item being a [Subscription](https://github.com/knetikcloud/knetikcloud/wiki/Subscription-(Store)-Service).

The inventory model and endpoints for inventory retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Users_Inventory). You can also perform inventory management in the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under Users > Users.

### <a name="inventory_breakdown"></a>Inventory Breakdown

The following behaviors are directly relevant to user inventory.
* Fulfillable - Fulfillment type must be "inventory" for the item to get into the inventory.
* Consumable - The item can only be used a certain number of times before it is deactivated and a new purchase/award would be needed.
* Time Period Usable - Similar to Consumable but the limit restores over time allowing re-use eventually.
* Expirable - The item will expire a certain amount of time after it is gained.
* Limited Gettable - Can limit how many copies of the same item can be in the inventory. If "active_only" is false, further copies can never be gained, even after the old expire or are used up.
* Time Period Gettable - Similar to Limited Gettable but the limit expires over time allowing re-purchase eventually.


## <a name="basic_examples"></a>Basic Examples

### <a name="awarding_an_inventory"></a>Awarding an Inventory

In addition to gaining inventory through purchase, activity rewards or [Rules](https://github.com/knetikcloud/knetikcloud/wiki/Rule-Engine) items can be added directly to inventories using INVENTORY_ADMIN permission. The item is added to a zero price [Invoice](https://github.com/knetikcloud/knetikcloud/wiki/Invoice-Service) and runs through fulfillment, returning the invoice details from this endpoint. Ensure that Fulfillable behavior is present and set to "inventory". The item's appearance in the inventory may be slightly delayed due to asynchronous fulfillment. The version demonstrated here adds a store item by SKU, but /users/3/entitlements can be used to add an entitlement item by id to the user with id 3 instead.

[API Documentation](Users_Inventory/addItemToUserInventory)

`POST [YOUR_URL]/users/3/inventory`

request body:

```javascript
{
  "sku":"yellow_gear",
  "note":"for demonstration"
}
```

response:

```javascript
{
    "sort": 0,
    "created_date": 1520954589,
    "updated_date": 1520954589,
    "user": {
        "id": 3,
        "display_name": "Red Widget User 1",
        "avatar_url": null,
        "username": "redwidgetuser1"
    },
    "remaining_balance": 0,
    "phone": null,
    "name_prefix": null,
    "items": [],
    "id": 7,
    "vendor_id": 2,
    "vendor_name": "RedWidget",
    "parent_invoice_id": null,
    "current_payment_status": "paid",
    "cart_id": "5aa7ecdd19b96225dac72e3a",
    "subtotal": 0,
    "fed_tax": 0,
    "state_tax": 0,
    "shipping": 0,
    "discount": 0,
    "grand_total": 0,
    "currency": "USD",
    "shipping_full_name": null,
    "email": null,
    "shipping_address1": null,
    "shipping_address2": null,
    "shipping_state_name": null,
    "shipping_city_name": null,
    "shipping_postal_code": null,
    "shipping_country_name": null,
    "billing_full_name": null,
    "billing_address1": null,
    "billing_address2": null,
    "billing_state_name": null,
    "billing_city_name": null,
    "billing_postal_code": null,
    "billing_country_name": null,
    "current_fulfillment_status": "unfulfilled",
    "invoice_number": "KN-7-0",
    "phone_number": null,
    "order_notes": "Admin 1: for demonstration",
    "external_ref": null,
    "payment_method_id": null
}
```


### <a name="removing_inventory"></a>Removing Inventory

The inventory status of "inactive" indicates that the entry has expired, been used up, or otherwise removed from the user.

[API Documentation](Users_Inventory/updateUserInventoryStatus)

`PUT [YOUR_URL]/users/3/inventory/1/status`

request body:

```javascript
"inactive"
```


### <a name="listing_inventory"></a>Listing Inventory

To display a user's owned items, get a list of their inventory. Optional filtering available.

[API Documentation](Users_Inventory/getUserInventories)

`GET [YOUR_URL]/users/3/inventory`

response:

```javascript
{
    "content": [
        {
            "id": 1,
            "item_id": 9,
            "item_name": "RedWidget Subscription 1",
            "item_type_hint": "subscription",
            "user": {
                "id": 3,
                "display_name": "Red Widget User 1",
                "avatar_url": null,
                "username": "redwidgetuser1"
            },
            "invoice_id": 4,
            "status": "active",
            "expires": 1523909716000,
            "created_date": 1520363911,
            "updated_date": 1520363911,
            "behavior_data": null
        }
    ],
    "last": true,
    "total_elements": 1,
    "total_pages": 1,
    "sort": null,
    "first": true,
    "number_of_elements": 1,
    "size": 25,
    "number": 0
}
```


### <a name="using_inventory"></a>Using Inventory

When a user attempts to use the feature granted by an item you can make a call to "use" the item. This will check that the user has the item, grant them a free copy if a zero price SKU is found and not blocked by behaviors, and trigger consumption if Consumable or Time Period Usable, etc. Replace /use with /check and do a GET to make the checks without consuming when verifying if the option is available prior to actually taking action.

A 200 response means success while 403 means the user does not have the item or cannot use it at this time.

[API Documentation](Users_Inventory/useUserEntitlementItem)

`POST [YOUR_URL]/users/3/entitlements/9/use`