
# com.ultracart.admin.v2.Model.SfvbRedirectRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ExcludeFromSitemap** | **bool** | True to leave the rule&#39;s source out of the generated sitemap.  On a create, left out means false, as in the admin.  On an update, left out keeps the rule&#39;s value. | [optional] 
**Note** | **string** | Why the rule exists, up to 500 characters. | [optional] 
**OverLivePage** | **bool** | Allow a source that is a live, visible page or item, which the rule then hides. | [optional] 
**Source** | **string** | The path to catch, starting with /.  End it with /_* to catch everything below. | [optional] 
**Status** | **string** | 301 (permanent) or 302 (temporary).  On a create, left out means 301.  On an update, left out keeps the rule&#39;s status, and 301 or 302 switches it.  A rewrite can&#39;t be written here. | [optional] 
**Target** | **string** | A path on the storefront, or a URL on one of its own hosts. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

