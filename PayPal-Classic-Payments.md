<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/payment/provider/google/payments
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Payments_PayPalClassic
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates


Process payments made through a PayPal account using the "classic" api.

## Table of Contents 
* [Setup](#setup)
* [Single Payment](#single_payment)
  * [Start Single Payment](#start_single_payment)
  * [Finish Single Payment](#finish_single_payment)
* [Saved Payment](#saved_payment)
  * [Start Saved Payment](#start_saved_payment)
  * [Finish Saved Payment](#finish_saved_payment)
* [Authorize](#authorize)

## <a name="setup"></a>Setup

To use PayPal you must first create a PayPal merchant account through their [website](https://paypal.com/) and follow their instructions to be ready for payments. Check on the libraries and SDKs as you will need to integrate the client side of the process. You can also create a PayPal Sandbox setup to test without using real money.

Log into PayPal and go to the Profile button in the top right and select "Profile and Settings". In the "My selling tools" tab selected on the left, select the Update button next to "API access", then "Manage API credentials". The username, password and signature of the credentials will be needed to be added to your KnetikCloud [Configuration](https://github.com/knetikcloud/knetikcloud/wiki/Config-Service) which can be managed in the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under Settings > Settings. Search for "payments.PayPalClassic" and set the 4 values that come up. The "payments.PayPalClassic.url" should point to either "https://api-3t.paypal.com/2.0" or "https://api-3t.sandbox.paypal.com/2.0" depending on if using sandbox to test or not.

Also in the "My selling tools" section of PayPal, click the Update button next to "Instant payment notifications". Here, enable IPN and set the notification URL to "[YOUR_URL]/payment/provider/paypal/classic/notifications". In the KnetikCloud Configurations, set "payments.PayPal.ipn" to either "https://ipnpb.paypal.com/cgi-bin/webscr" or "https://ipnpb.sandbox.paypal.com/cgi-bin/webscr" depending on if using sandbox to test or not.

## <a name="single_payment"></a>Single Payment

### <a name="start_single_payment"></a>Start Single Payment

To make a single one-time payment with PayPal, first create an [Invoice](https://github.com/knetikcloud/knetikcloud/wiki/Invoice-Service) to pay for. Then call the following endpoint to begin payment and receive an express checkout token. Forward the user to https://www.paypal.com/checkoutnow?token=TOKENHERE or https://www.sandbox.paypal.com/checkoutnow?token=TOKENHERE. See PayPal documentation [here](https://developer.paypal.com/docs/classic/express-checkout/ec_initiate_payment/#redirect-the-buyer-to-paypal).

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Payments_PayPalClassic/createPayPalExpressCheckout)

`POST [YOUR_URL]/payment/provider/paypal/classic/checkout/start`

request body:

```javascript
{
  "invoice_id": 3,
  "return_url": "YOUR FRONT END RETURN URL",
  "cancel_url": "YOUR FRONT END CANCEL URL"
}
```

response body:

```javascript
"PAYPAL TOKEN"
```

### <a name="finish_single_payment"></a>Finish Single Payment

Once the user has been forwarded back to the return url, get the "token" and "PayerID" query parameters and pass them to KnetikCloud. You also need to pass the invoice id, which can be carried over as a query parameter in the return_url if needed. Once complete, the invoice status will be updated to "paid" (or "payment failure") when notification is received from PayPal. This notification may be delayed depending on PayPal and the payment details.

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Payments_PayPalClassic/finalizePayPalCheckout)

`POST [YOUR_URL]/payment/provider/paypal/classic/checkout/finish`

request body:

```javascript
{
  "invoice_id": 3,
  "token": "TOKEN FROM PAYPAL",
  "payer_id": "PAYER ID FROM PAYPAL"
}
```


## <a name="saved_payment"></a>Saved Payment

### <a name="start_saved_payment"></a>Start Saved Payment

Creating a reusable saved [Payment Method](https://github.com/knetikcloud/knetikcloud/wiki/Payment-Service) with PayPal is very similar to the single payment above. Call the following endpoint to begin creating the billing agreement and receive an express checkout token. Forward the user to https://www.paypal.com/cgi-bin/webscr?cmd=_express-checkout&token=TOKENHERE or https://www.sandbox.paypal.com/cgi-bin/webscr?cmd=_express-checkout&token=TOKENHERE. See PayPal documentation [here](https://developer.paypal.com/docs/integration/direct/billing-plans-and-agreements/).

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Payments_PayPalClassic/createPayPalBillingAgreementUrl)

`POST [YOUR_URL]/payment/provider/paypal/classic/agreements/start`

request body:

```javascript
{
  "user_id": 4,
  "return_url": "YOUR FRONT END RETURN URL",
  "cancel_url": "YOUR FRONT END CANCEL URL"
}
```

response body:

```javascript
"PAYPAL TOKEN"
```

### <a name="finish_saved_payment"></a>Finish Saved Payment

Once the user has been forwarded back to the return url, get the "token" and "PayerID" query parameters and pass them to KnetikCloud. You may also flag the payment method as the new default and/or include an invoice id to immediately process payment on an invoice. After the call has succeeded, a new [Payment Method](https://github.com/knetikcloud/knetikcloud/wiki/Payment-Service) will be available to use for subscriptions or charge the user without them needing to re-enter information. The id of the method is returned.

[API Documentation](https://sandbox.knetikcloud.com/api.html?ref=Payments_PayPalClassic/finalizePayPalBillingAgreement)

`POST [YOUR_URL]/payment/provider/paypal/classic/agreements/finish`

request body:

```javascript
{
  "user_id": 4,
  "token": "TOKEN FROM PAYPAL",
  "payer_id": "PAYER ID FROM PAYPAL",
  "new_default": true
}
```


response body:

```javascript
7
```