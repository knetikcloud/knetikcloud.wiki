<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/payment/provider/google/payments
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Payments_Google
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates


Process payments made through a Stripe account.

## Table of Contents 
* [Setup](#setup)
* [Single Payment](#single_payment)
* [Saved Payment](#saved_payment)
* [Authorize](#authorize)

## <a name="setup"></a>Setup

To use Stripe you must first create a Stripe account through their [website](https://stripe.com/) and follow their instructions to be ready for payments. Check on the libraries and SDKs as you will need to integrate the client side of the process.

In the Stripe dashboard when managing API keys and webhooks you can switch on and off the "View test data" switch. The keys and webhooks for testing and live are different, so be sure to set up the ones you intend for your testing and production environments separately. See Stripe's documentation for how to make test purchases with test cards.

Log into Stripe and go to the API option on the left of the dashboard. Here you can get the "Standard API Key" public and private keys. These keys can provide KnetikCloud the access it needs, but if you wish to limit KnetikCloud's access you can create a "restricted API key" instead of using the standard one. If you do so please be sure to provide the access needed for KnetikCloud to function. At a minimum "Read and write" are required on Customers, Charges, Events and Webhooks.

In Stripe under API on the left select Webhooks (only appears after API is selected). Add an endpoint with the url "[YOUR_URL]/payment/provider/stripe/notifications" so that the application will be informed of purchase success and failure.

In the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under Settings > Settings set the [Configuration](https://github.com/knetikcloud/knetikcloud/wiki/Config-Service) called "payments.Stripe.api_key" to the "secret key" from Stripe.

## <a name="single_payment"></a>Single Payment

To make a single one-time payment with Stripe, first create an [Invoice](https://github.com/knetikcloud/knetikcloud/wiki/Invoice-Service) to pay for. Follow Stripe's payment documentation for Step 1 of making a payment "Securely collecting payment information". You can make use of whichever method thy provide that you wish and is compatible with your app and needs such as the Quickstart guide, Stripe.js, a mobile SDK, etc.

Once you have obtained a payment token for Step 2 "Creating a charge to complete the payment", simply send it to KnetikCloud. If an immediate failure is detected, an http error will be returned with details in the body and the invoice status will be updated to "payment failed". Otherwise, the results of the payment may be delayed depending on Stripe and the card issuer/bank/etc. Once a result is provided by the webhook from Stripe, the invoice will be updated to either "paid" or "payment failed".

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Payments_Stripe/payStripeInvoice)

`POST [YOUR_URL]/payment/provider/stripe/payments`

request body:

```javascript
{
  "invoice_id": 3,
  "token": "THE TOKEN FROM STRIPE"
}
```

## <a name="saved_payment"></a>Saved Payment

Creating a reusable saved [Payment Method](https://github.com/knetikcloud/knetikcloud/wiki/Payment-Service) with Stripe is very similar to the single payment above. Follow Stripe's payment documentation for Step 1 of making a payment "Securely collecting payment information". You can make use of whichever method thy provide that you wish and is compatible with your app and needs such as the Quickstart guide, Stripe.js, a mobile SDK, etc.

Once you have obtained a payment token for Step 2 "Creating a charge to complete the payment", send it to KnetikCloud. If an immediate failure is detected, an http error will be returned with details in the body. Otherwise, the payment method will be saved for the user that made the call (or the one specified in the request body if calling as admin) and they will be able to select it to make purchases in the future without re-entering their credit card information. See the [Payment Service](https://github.com/knetikcloud/knetikcloud/wiki/Payment-Service) for details on how to use the new method to pay for an invoice.

The request includes "detail" fields to add information to the stored payment method. KnetikCloud should not be used to store the full card information, but the optional fields allow for you to identify the card to the user, in case they have forgotten which is which.

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Payments_Stripe/createStripePaymentMethod)

`POST [YOUR_URL]/payment/provider/stripe/payment-methods`

request body:

```javascript
{
  "details": {
    "default": true,
    "expiration_date": 1,
    "expiration_month": 2,
    "expiration_year": 34,
    "last4": "1234",
    "sort": 0,
    "verified": true
  },
  "token": "THE TOKEN FROM STRIPE"
}
```

response body:

```javascript
{
  "created_date": 1520015617,
  "default": true,
  "disabled": false,
  "expiration_date": 1,
  "expiration_month": 2,
  "expiration_year": 34,
  "id": 1,
  "last4": "1234",
  "name": "Stripe Account",
  "payment_method_type": {
    "id": 1,
    "invoice_processing_hours": null,
    "name": "Stripe",
    "supports_capture": true,
    "supports_partial": true,
    "supports_rebill": true,
    "supports_refunds": true
  },
  "payment_type": "bank_account",
  "sort": 0,
  "token": "CUSTOMERID:SOURCEID",
  "unique_key": null,
  "updated_date": 1520015617,
  "user_id": 3,
  "verified": true
}
```

## <a name="authorize"></a>Authorize

Stripe supports the authorize and capture described in [Payment Method](https://github.com/knetikcloud/knetikcloud/wiki/Payment-Service). To use it, the details should include a field called "token" with a Stripe token as the value.