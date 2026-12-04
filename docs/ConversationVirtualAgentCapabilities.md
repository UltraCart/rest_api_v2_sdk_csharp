
# com.ultracart.admin.v2.Model.ConversationVirtualAgentCapabilities

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccessCustomCollections** | **bool** | Permission flag to allow this Agent to search the merchant&#39;s custom Typesense collections. | [optional] 
**AccessStorefrontAndItem** | **bool** | Permission flag to allow this Agent access to the storefront and item information. | [optional] 
**CancelSubscription** | **bool** |  | [optional] 
**CustomCollectionOids** | **List&lt;int&gt;** | The custom collections this Agent is allowed to search.  Empty means none, even when access_custom_collections is true. | [optional] 
**CustomCollections** | [**List&lt;ConversationVirtualAgentCapabilityCustomCollection&gt;**](ConversationVirtualAgentCapabilityCustomCollection.md) | Read only.  All of the merchant&#39;s custom collections, to populate the selection list for custom_collection_oids.  Changes here are ignored. | [optional] 
**DelaySubscription** | **bool** |  | [optional] 
**GenerateCoupon** | **bool** | Permission flag to allow this Agent to generate coupons based upon the agent prompt instructions | [optional] 
**HoldImminentRebill** | **bool** | Permission flag to allow this Agent, when handling a Zoho Desk ticket that asks to cancel or skip, to hold subscription items that would rebill before staff have had one full business day with the ticket. | [optional] 
**LookupOrderInformation** | **bool** |  | [optional] 
**LookupSubscriptionInformation** | **bool** |  | [optional] 
**OpenSupportTicket** | **bool** |  | [optional] 
**OpenSupportTicketChannel** | **string** | Channel to use to open the support ticket | [optional] 
**OpenSupportTicketChannelEmail** | **string** | Email to send support ticket to | [optional] 
**OpenSupportTicketZohoDeskDepartmentId** | **string** | Department ID to open a Zoho Desk ticket for | [optional] 
**PauseSubscription** | **bool** |  | [optional] 
**ResumeSubscription** | **bool** |  | [optional] 
**TransferChatToLiveAgent** | **bool** |  | [optional] 
**UpdateSubscriptionCreditCard** | **bool** |  | [optional] 
**ZohoDeskAvailable** | **bool** | True if Zoho Desk is connected to UltraCart | [optional] 
**ZohoDeskDepartments** | [**List&lt;ConversationVirtualAgentCapabilityZohoDeskDepartment&gt;**](ConversationVirtualAgentCapabilityZohoDeskDepartment.md) | Array of Zoho Desk Department if zoho desk is connected to UltraCart | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

