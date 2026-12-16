
# com.ultracart.admin.v2.Model.SfvbContentTranslationBatchRow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BlogPostOid** | **int** | The blog post, on the batch for blog posts. | [optional] 
**CurrentSha256** | **string** | The current_sha256 the dry run answered for this row.  Required to apply. | [optional] 
**Field** | **string** | For a blog post title, body or excerpt.  For a page title, description, or the word attribute, a colon and a page attribute&#39;s name, for a text or HTML page attribute.  A page attribute&#39;s translation shows only where the template renders it with getAttributeI18N. | [optional] 
**Language** | **string** | The language code.  To apply, send the code the dry run answered. | [optional] 
**Path** | **string** | The page path, such as /shop/, on the batch for pages. | [optional] 
**Text** | **string** | The hand translation.  Must not be empty. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

