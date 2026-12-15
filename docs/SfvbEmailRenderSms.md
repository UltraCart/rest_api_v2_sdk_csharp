
# com.ultracart.admin.v2.Model.SfvbEmailRenderSms

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Draft** | **bool** | True when sms_content was rendered instead of the saved message. | [optional] 
**EmptyTokens** | **List&lt;string&gt;** | Tokens the message uses that came out empty for this order. | [optional] 
**Encoding** | **string** | GSM-7, or UCS-2 when a character isn&#39;t in the GSM alphabet (fewer characters fit in each message). | [optional] 
**Length** | **int** | Its length in characters. | [optional] 
**Notes** | **List&lt;string&gt;** | What to know about this preview. | [optional] 
**Segments** | **int** | How many messages it is sent as; carriers bill each. | [optional] 
**Text** | **string** | The message with its tokens filled in.  Links are shown in full; a send shortens them. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

