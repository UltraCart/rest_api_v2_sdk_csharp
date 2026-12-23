
# com.ultracart.admin.v2.Model.AutoOrderItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AddOns** | [**List&lt;AutoOrderAddonItem&gt;**](AutoOrderAddonItem.md) | Array of addon objects instructing which items to add to auto order and how many times they should be added. | [optional] 
**ArbitraryItemId** | **string** | Arbitrary item id that should be rebilled instead of the normal schedule | [optional] 
**ArbitraryPercentageDiscount** | **decimal** | An arbitrary percentage discount to provide on future rebills | [optional] 
**ArbitraryQuantity** | **decimal** | Quantity to rebill.  When set, every rebill uses this quantity instead of original_quantity.  Set this field to change the quantity on an active auto order; the merchant auto order editor updates this same field.  Each rebill charges the unit price multiplied by this quantity. | [optional] 
**ArbitraryScheduleDays** | **int** | The number of days to rebill if the frequency is set to an arbitrary number of days | [optional] 
**ArbitraryUnitCost** | **decimal** | Arbitrary unit cost that rebills of this item should occur at.  This is a price per unit.  Each rebill charges it multiplied by the rebill quantity (arbitrary_quantity, or original_quantity when arbitrary_quantity is null). | [optional] 
**ArbitraryUnitCostRemainingOrders** | **int** | The number of rebills to give the arbitrary unit cost on before reverting to normal pricing. | [optional] 
**AutoOrderItemOid** | **int** | Primary key of AutoOrderItem | [optional] 
**CalculatedNextShipmentDts** | **string** | Calculated Date/time that this item is scheduled to rebill.  Will be null if no more shipments are going to occur on this item | [optional] 
**CancelDts** | **string** | Date/time this item was cancelled (companion to cancel_reason).  On update, null leaves the existing value unchanged; pass an empty string to clear it. | [optional] 
**CancelReason** | **string** | Reason this item was cancelled, captured when the item was cancelled by the customer or merchant.  On update, null leaves the existing value unchanged; pass an empty string to clear it. | [optional] 
**FirstOrderDts** | **string** | Date/time of the first order of this item.  Null if item added to auto order and has not been rebilled yet. | [optional] 
**Frequency** | **string** | Frequency of the rebill if not a fixed schedule | [optional] 
**FutureSchedules** | [**List&lt;AutoOrderItemFutureSchedule&gt;**](AutoOrderItemFutureSchedule.md) | The future rebill schedule for this item up to the next ten rebills | [optional] 
**LastOrderDts** | **string** | Date/time of the last order of this item | [optional] 
**LifeTimeValue** | **decimal** | The life time value of this item including the original purchase | [optional] 
**NextItemId** | **string** | Calculated next item id | [optional] 
**NextPreshipmentNoticeDts** | **string** | The date/time of when the next pre-shipment notice should be sent | [optional] 
**NextShipmentDts** | **string** | Date/time that this item is scheduled to rebill | [optional] 
**NoOrderAfterDts** | **string** | Date/time after which no additional rebills of this item should occur.  A future value means the item is scheduled to end; a value now or in the past means it has ended (calculated_next_shipment_dts is then null).  On update this field is always written from the request, so send the current value back to keep it, or null to withdraw a scheduled cancellation (fires auto_order_item_reactivate). | [optional] 
**NumberOfRebills** | **int** | The number of times this item has rebilled | [optional] 
**Options** | [**List&lt;AutoOrderItemOption&gt;**](AutoOrderItemOption.md) | Options associated with this item | [optional] 
**OriginalItemId** | **string** | The original item id purchased.  This item controls scheduling.  If you wish to modify a schedule, for example, from monthly to yearly, change this item from your monthly item to your yearly item, and then change the next_shipment_dts to your desired date. | [optional] 
**OriginalQuantity** | **decimal** | The quantity purchased on the original order.  Rebills use this quantity only when arbitrary_quantity is null.  To change the quantity on future rebills, set arbitrary_quantity instead. | [optional] 
**Paused** | **bool** | True if paused.  This field is an object instead of a primitive for backwards compatibility. | [optional] 
**PaypalPayerId** | **string** | The PayPal Payer ID tied to this item | [optional] 
**PaypalRecurringPaymentProfileId** | **string** | The PayPal Profile ID tied to this item | [optional] 
**PreshipmentNoticeSent** | **bool** | True if the preshipment notice associated with the next rebill has been sent | [optional] 
**Properties** | [**List&lt;AutoOrderProperty&gt;**](AutoOrderProperty.md) | Array of property objects | [optional] 
**RebillValue** | **decimal** | The value of the rebills of this item | [optional] 
**RemainingRepeatCount** | **int** | Legacy field.  Rebills no longer stop when this reaches zero.  To end an item after a number of rebills, set no_order_after_dts to a time after the last rebill you want (see future_schedules). | [optional] 
**SimpleSchedule** | [**AutoOrderItemSimpleSchedule**](AutoOrderItemSimpleSchedule.md) |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

