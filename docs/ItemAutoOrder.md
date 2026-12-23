
# com.ultracart.admin.v2.Model.ItemAutoOrder

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AuthFutureAmount** | **decimal** | Amount to try and authorize for the future rebill | [optional] 
**AuthTestAmount** | **decimal** | Amount to try and test authorize | [optional] 
**AutoOrderCancelChargeMinimumBalance** | **bool** | If true, the cost of the cancel item will be the remaining balance of the minimum rebill or lifetime value | [optional] 
**AutoOrderCancelItemId** | **string** | Item id to attempt charging the customer for if they cancel | [optional] 
**AutoOrderCancelItemOid** | **int** | Item object identifier to attempt charging the customer for if they cancel | [optional] 
**AutoOrderCancelMinimumLifeTimeCount** | **int** | The minimum life time count that must be billed in order to not be charged the cancellation item. | [optional] 
**AutoOrderCancelMinimumLifeTimeValue** | **decimal** | The minimum life time value that must be paid in order to not be charged the cancellation item. | [optional] 
**AutoOrderCancelMinimumRebillCount** | **int** | The minimum rebill count that must be billed in order to not be charged the cancellation item. | [optional] 
**AutoOrderCancelMinimumRebillValue** | **decimal** | The minimum rebill value that must be paid in order to not be charged the cancellation item. | [optional] 
**AutoOrderDowngradeItems** | **List&lt;string&gt;** | List of downgrade items presented to customer service representatives, and to customers in My Account when the merchant allows customers to change subscription items | [optional] 
**AutoOrderMyaccountFrequencyDayCounts** | **List&lt;int&gt;** | Day counts (1 to 365, at most 20) a customer may switch this auto-enrolled item to from MyAccount, for example [30, 60, 90].  Requires the advanced auto order settings to be enabled on the account.  Omit to leave unchanged; send an empty array to clear. | [optional] 
**AutoOrderMyaccountFrequencyLastStepOnly** | **bool** | True if the MyAccount frequency change is only offered once the item is on its last auto order step.  If auto_order_myaccount_frequency_schedules or auto_order_myaccount_frequency_day_counts is sent without this property, it is set to false; if none of the three are sent, it is left unchanged. | [optional] 
**AutoOrderMyaccountFrequencySchedules** | **List&lt;string&gt;** | Standard schedules a customer may switch this auto-enrolled item to from MyAccount.  Requires the advanced auto order settings to be enabled on the account.  Omit to leave unchanged; send an empty array to clear. | [optional] 
**AutoOrderPaused** | **bool** | True if the rebill processing of this item is paused | [optional] 
**AutoOrderProhibitExpiringCards** | **int** | Minimum number of months before expiration for the card.  Overrides the account level setting if higher.  Set to zero to disable. | [optional] 
**AutoOrderSchedules** | **List&lt;string&gt;** | The user selectable schedules that are available | [optional] 
**AutoOrderUpgradeItems** | **List&lt;string&gt;** | List of upgrade items presented to customer service representatives, and to customers in My Account when the merchant allows customers to change subscription items | [optional] 
**AutoOrderUpsell** | **bool** | True if this item uses a fixed upsell step schedule | [optional] 
**AutoOrderUpsellNoEasyCancel** | **bool** | Do not send the easy cancel email to the customer | [optional] 
**AutoOrderUpsellOnePerCustomer** | **bool** | Limit the purchase of this item to one per customer | [optional] 
**AutoOrderable** | **bool** | True if this item can be automatically ordered by the customer | [optional] 
**CancelOtherAutoOrders** | **bool** | True if other auto orders for this customer should be canceled when this item is ordered | [optional] 
**FreeShippingAutoOrder** | **bool** | True if the customer should be given free shipping | [optional] 
**RefundOtherAutoOrders** | **bool** | True if other auto orders for this customer should refunded if this item is refunded. | [optional] 
**Steps** | [**List&lt;ItemAutoOrderStep&gt;**](ItemAutoOrderStep.md) | The rebill steps if this auto order is an upsell | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

