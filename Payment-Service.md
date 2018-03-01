<!---
This is a template for service pages. Be sure to replace the following placeholders:
payment
Payments
Payment
payment
Payments/getPaymentMethods
Users > Users

-->
<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/payment
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Payments
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates


The Payment service allows users to pay for [Invoices](https://github.com/knetikcloud/knetikcloud/wiki/Invoice-Service), as well as store payment details for reuse in the future.

<blockquote>

**URI:** /payment

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** None

**Prerequisites:** [Invoices](https://github.com/knetikcloud/knetikcloud/wiki/Invoice-Service)

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Payment Breakdown](#payment_breakdown)
* [Basic Examples](#basic_examples)
  * [Listing payment methods](#listing_payment_methods)
  * [Using a saved payment method](#using_payment_method)
  * [Authorizing payment](#authorizing_payment)
  * [Capturing payment](#capturing_payment)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="payment_breakdown"></a>Payment Breakdown

Once a user has an invoice, they can pay for it using the provider(s) that you have configured. KnetikCloud has integrated with a number of payment providers to allow users to make payments to your app. View the section for the specific provider(s) you wish to use (PayPal, Stripe, etc) for details on how to set up the account and make provider specific calls. 

There are 4 main ways to handle payment.

1. One-off Payment. Details for how to make such a payment is handled by the provider-specific documentation sections. In general one either calls a provider-specific endpoint to begin the process or (with admin privilege) sets the invoice status to "processing". Then the user is prompted for payment info either by a form that submits to the provider or by redirection to the provider's system. After manual completion of that process, a second call to a provider specific endpoint may be needed to finalize the payment.

2. Saved Payment Method. The user can enter payment info or an external payment account and link it for easy re-use. Payments from the user's [Wallet](https://github.com/knetikcloud/knetikcloud/wiki/Wallet-Service) are also handled in this way as a default method available to all. The payment method model and endpoints for retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Payments). Please see the provider specific section for how to store the method as specific requirements differ, and some have an endpoint that handles the details for you. You can also perform payment method management in the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under Users > Users in the "Payment Methods" section of each user.

3. Authorize and Capture. In this flow one sets up an invoice and authorizes payment with the provider and later captures the payment to finish the process. This allows for a delay between verifying the payment is good and actually going through with it. Note that not all providers support the authorize/capture flow; Please see specific providers for details. Note that if the invoice is in the "new" status when authorized, then the status will become "pending_approval" (see #4 below).

4. Manual Approval. This is more of an extension or specific case for authorize and capture. If the [Vendor](https://github.com/knetikcloud/knetikcloud/wiki/Vendor-Service) for the invoice has enabled manual_approval, then direct payment will be blocked and an authorize must be done instead.  Once the authorization is made and the invoice is in the "pending_approval" status, an admin must manually approve the invoice by setting the status to "approved" (or "canceled" if unacceptable), typically via the Admin Panel. A default [Rule](https://github.com/knetikcloud/knetikcloud/wiki/Rule-Engine-Rules) "Capture Payment When Approved" will automatically then trigger the capture to complete payment.

If payment succeeds by any of these methods, invoice status will be changed to "paid" and if it fails to "payment failed".  These status changes may be delayed depending on the payment provider, so a successful call may still later result in a failed payment. The [Rule Engine](https://github.com/knetikcloud/knetikcloud/wiki/Rule-Engine) can be used to take action when the status changes. See [Fulfillment](https://github.com/knetikcloud/knetikcloud/wiki/Fulfillment) for details on what happens after a successful payment. The status may also change to "expired" if left incomplete for too long. See the "invoice.new_expiration_hours" and "invoice.processing_expiration_hours" configs to adjust the expiration time.

## <a name="basic_examples"></a>Basic Examples

### <a name="listing_payment_methods"></a>Listing payment methods

If the user is might pay with a saved payment method, you can retrieve a list to allow for selection. Shared methods (typically only "wallet") will also appear. Please see the page for the specific payment provider you are using for how to create a payment method with them.

[API Documentation](Payments/getPaymentMethods)

`GET [YOUR_URL]/users/3/payment-methods`

response:

```javascript
[
    {
        "expiration_month": null,
        "expiration_year": null,
        "expiration_date": null,
        "last4": null,
        "sort": 500,
        "unique_key": null,
        "id": 2,
        "name": "Wallet",
        "created_date": 1486399054,
        "updated_date": 1486399054,
        "user_id": null,
        "token": null,
        "payment_method_type": {
            "id": 2,
            "name": "Wallet",
            "invoice_processing_hours": null,
            "supports_rebill": true,
            "supports_refunds": true,
            "supports_capture": false,
            "supports_partial": true
        },
        "payment_type": "card",
        "disabled": false,
        "verified": true,
        "default": false
    }
]
```

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=Payments).

### <a name="using_payment_method"></a>Using a saved payment method

The user makes the call to initiate payment. If calling as an admin on a user's behalf, add a "user" property to the request with the target user's id. The call should be made while the invoice status is "new" and it will be changed to "processing" while the payment is being worked on. The example below uses the standard "wallet" payment method to make a payment from stored currency in the user's [wallet](https://github.com/knetikcloud/knetikcloud/wiki/Wallet-Service).

[API Documentation](Invoices/payInvoice)

`POST [YOUR_URL]/invoices/3/payments`

request body:

```javascript
{
  "payment_method": 2
}
```

### <a name="authorizing_payment"></a>Authorizing payment

Authorizing a payment is done while the invoice is in either the "new" status (and will be moved to "pending_approval") or "processing" (and will be left as such). The provider is contacted to authorize the payment and may return errors if the details are bad or funding not available. The "details" field has different requirements based on the specific provider and only some providers support it at all. The example below is for Stripe.

[API Documentation](Payments/getPaymentMethods)

`POST [YOUR_URL]/payment/authorizations`

request body:

```javascript
{
  "invoice": 3,
  "payment_type": {
    "id": 1
  },
  "details": {
    "token": "ABCDEFG"
  }
}
```

response:

```javascript
{
  "id": 1,
  "invoice": 3,
  "payment_type": {
    "id": 1,
    "name": "Stripe"
  },
  "details": {
    "token": "ABCDEFG",
    "charge_id": "HIJKLMNOP"
  },
  "created": 1519928840,
  "captured": false
}
```


### <a name="capturing_payment"></a>Capturing payment

Payment can then be captured by a call with PAYMENTS_ADMIN permission (or the admin approval flow described above). No body is needed for the request, nor returned for a successful result.

[API Documentation](Payments/paymentCapture)

`POST [YOUR_URL]/payment/authorizations/1/capture`