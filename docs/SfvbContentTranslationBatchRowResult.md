
# com.ultracart.admin.v2.Model.SfvbContentTranslationBatchRowResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BlogPostOid** | **int** | The blog post, on the batch for blog posts. | [optional] 
**CurrentSha256** | **string** | The state of this field and language now.  Send it back to apply. | [optional] 
**CurrentSource** | **string** | What shoppers see now in this language. | [optional] 
**Field** | **string** | The field, normalized. | [optional] 
**Language** | **string** | The language code. | [optional] 
**Message** | **string** | Why a row is invalid, skipped, stale, error or deferred. | [optional] 
**Path** | **string** | The page path, normalized, on the batch for pages. | [optional] 
**Result** | **string** | change from a dry run, updated after an apply, skipped_hand (a hand translation is there and is never overwritten), stale (changed since the dry run), not_found, invalid, error when it could not be stored, or deferred when the apply ran out of time before reaching it (nothing changed, send it again). | [optional] 
**Row** | **int** | The row&#39;s position in the request, from 1. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

