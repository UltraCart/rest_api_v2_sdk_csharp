
# com.ultracart.admin.v2.Model.SfvbTransactionalSms

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Content** | **string** | The message, with handlebar tokens such as {{orderId}}.  The stock message when none is saved yet. | [optional] 
**ContentIsStock** | **bool** | True when content is the stock message because none is saved.  Turning the text on saves it. | [optional] 
**Enabled** | **bool** | True when the text is sent.  It goes to the order&#39;s phone number (cell, then shipping, then billing). | [optional] 
**MaxLength** | **int** | The longest message allowed, in characters. | [optional] 
**PhoneNumber** | **string** | The Twilio phone number (E.164) it is sent from, or none yet. | [optional] 
**Tokens** | **List&lt;string&gt;** | The handlebar tokens this notification&#39;s message can use. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

