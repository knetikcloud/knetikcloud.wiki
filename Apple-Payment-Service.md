<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/payment/provider/apple/receipt
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Payments_Apple
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates


Process payments made through Apple in-app purchases.

<blockquote>

**URI:** /payment/provider/apple/receipts

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** None

**Prerequisites:** [Invoices](https://github.com/knetikcloud/knetikcloud/wiki/Invoice-Service)

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Apple Payment Breakdown](#apple_payment_breakdown)
* [Basic Examples](#basic_examples)
  * [Making an apple payment](#making_an_apple_payment)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="apple_payment_breakdown"></a>Apple Payment Breakdown

Users can pay for [Invoices](https://github.com/knetikcloud/knetikcloud/wiki/Invoice-Service) in the system using Apple In-App Purchase when on iOS. First set up your account with apple and set the KnetikCloud [Config](https://github.com/knetikcloud/knetikcloud/wiki/Config-Service) "payments.Apple.verify_url" to the Apple's receipt verification url.

Follow the integration steps from Apple currently listed [here](https://developer.apple.com/library/content/releasenotes/General/ValidateAppStoreReceipt/Introduction.html#//apple_ref/doc/uid/TP40010573-CH105-SW1). Create an item in both KnetikCloud and Apple's store where the Apple Product Id matches the KnetikCloud SKU. Then when the purchase in Apple's store is completed successfully and send the receipt data to the verifyAppleReceipt endpoint in KnetikCloud. You will need to provide an invoice for the matching item. This invoice can be created ahead of time to verify purchase is allowed, or created once the payment has been made.

Apple in-app purchases cannot be stored as saved payment methods, nor follow the authorize and capture flow. The apple payment model and endpoint are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Payments_Apple).

## <a name="basic_examples"></a>Basic Examples

### <a name="creating_an_apple_payment"></a>Creating a Apple Payment

[API Documentation](Payments_Apple/verifyAppleReceipt)

`POST [YOUR_URL]/payment/provider/apple/receipts`

request body:

```javascript
{
  "receipt": "THE ENCRYPTED RECEIPT DATA FROM APPLE",
  "transaction_id": "THE TRANSACTION ID FROM APPLE",
  "invoice_id": 5
}
```
