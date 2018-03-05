<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/payment/provider/google/payments
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Payments_Google
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates


Process payments made through Google In-App Purchase.

<blockquote>

**URI:** /payment/provider/google/payments

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** None

**Prerequisites:** [Invoices](https://github.com/knetikcloud/knetikcloud/wiki/Invoice-Service)

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Google Payment Breakdown](#google_payment_breakdown)
* [Basic Examples](#basic_examples)
  * [Making a google payment](#making_a_google_payment)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="google_payment_breakdown"></a>Google Payment Breakdown

Users can pay for [Invoices](https://github.com/knetikcloud/knetikcloud/wiki/Invoice-Service) in the system using Google In-App Purchase when on Android. First set up your account with google and set the KnetikCloud [Config](https://github.com/knetikcloud/knetikcloud/wiki/Config-Service) "payments.Google.public_key" to the public key you have for google.

Follow the integration steps from Google currently listed [here](https://developer.android.com/google/play/billing/billing_integrate.html). Create an item at the price of what you are selling. When making the "getBuyIntent" request, include the developerPayload as the id of the Invoice to be paid (as a string). Then when the purchase is completed successfully, send the purchase data to the handleGooglePayment endpoint in KnetikCloud (received in the onActivityResult method in the example in google's integration doc). See Below.

Google payments cannot be stored as saved payment methods, nor follow the authorize and capture flow. The google payment model and endpoint are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Payments_Google).

## <a name="basic_examples"></a>Basic Examples

### <a name="creating_a_google_payment"></a>Creating a Google Payment

[API Documentation](Payments_Google/handleGooglePayment)

`POST [YOUR_URL]/payment/provider/google/payments`

request body:

```javascript
{
  "json_payload": "THE PURCHASE DATA FROM GOOGLE",
  "signature": "THE DATA SIGNATURE FROM GOOGLE"
}
```

