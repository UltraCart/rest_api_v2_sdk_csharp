
# com.ultracart.admin.v2.Model.SfvbContentTranslationsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BlogPostOid** | **int** | The blog post, when reading a blog post. | [optional] 
**CatalogGroupOid** | **int** | The page&#39;s catalog group oid, when reading a page. | [optional] 
**Fields** | [**List&lt;SfvbContentTranslationField&gt;**](SfvbContentTranslationField.md) | A blog post&#39;s title, body and excerpt, or a page&#39;s title, description and each text or HTML attribute with a value. | [optional] 
**HashSha256** | **string** | Over the English and every enabled language of every field, even when one language was asked for.  Send it as If-Match to change a translation. | [optional] 
**Languages** | **List&lt;string&gt;** | The languages reported - the storefront&#39;s enabled languages other than English, or the one asked for. | [optional] 
**Path** | **string** | The page path, when reading a page. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

