
# com.ultracart.admin.v2.Model.SfvbContentTranslationBatchResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Applied** | **bool** | True after an apply. | [optional] 
**Change** | **int** | Rows that would be stored, from a dry run. | [optional] 
**Deferred** | **int** | Rows the apply ran out of time for.  Nothing about them changed; send them again as a new batch. | [optional] 
**Error** | **int** | Rows that could not be stored, after an apply. | [optional] 
**Fields** | **List&lt;string&gt;** | The fields of the rows that would be stored, or were. | [optional] 
**Invalid** | **int** | Rows refused by the checks. | [optional] 
**Languages** | **List&lt;string&gt;** | The languages of the rows that would be stored, or were. | [optional] 
**NotFound** | **int** | Rows naming a blog post or page that does not exist on this storefront. | [optional] 
**PlanHash** | **string** | The hash of the rows answered as change, with their current_sha256.  Apply exactly those rows with this hash. | [optional] 
**Rows** | [**List&lt;SfvbContentTranslationBatchRowResult&gt;**](SfvbContentTranslationBatchRowResult.md) | One result per row, in request order. | [optional] 
**SkippedHand** | **int** | Rows left alone because a hand translation is already there. | [optional] 
**Stale** | **int** | Rows skipped because the translation changed since the dry run. | [optional] 
**SubjectCount** | **int** | Distinct blog posts or pages with at least one row that would be stored, or was. | [optional] 
**Total** | **int** | Rows checked. | [optional] 
**Updated** | **int** | Rows stored, after an apply. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

