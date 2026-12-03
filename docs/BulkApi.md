# com.ultracart.admin.v2.Api.BulkApi

All URIs are relative to *https://secure.ultracart.com/rest/v2*

Method | HTTP request | Description
------------- | ------------- | -------------
[**BulkCancelJob**](BulkApi.md#bulkcanceljob) | **DELETE** /bulk/{object}/{job_id} | Request cancellation of a bulk job
[**BulkGenerateUploadUrl**](BulkApi.md#bulkgenerateuploadurl) | **POST** /bulk/{object}/upload-url | Generate a presigned upload URL for a bulk payload
[**BulkGetJob**](BulkApi.md#bulkgetjob) | **GET** /bulk/{object}/{job_id} | Retrieve a bulk job&#39;s status and counts
[**BulkGetJobRecords**](BulkApi.md#bulkgetjobrecords) | **GET** /bulk/{object}/{job_id}/records | Paginate a bulk job&#39;s per-record results
[**BulkListJobs**](BulkApi.md#bulklistjobs) | **GET** /bulk/{object} | List bulk jobs for the calling merchant
[**BulkSubmitJob**](BulkApi.md#bulksubmitjob) | **POST** /bulk/{object} | Submit a bulk job



## BulkCancelJob

> void BulkCancelJob (string _object, string jobId)

Request cancellation of a bulk job

Queued jobs cancel immediately (200). In-progress jobs finalize as cancelled between records (202); already-processed records stand. 


### Example

```csharp
using System;
using com.ultracart.admin.v2.Api;
using com.ultracart.admin.v2.Client;

namespace SdkSample.bulk
{
    public class BulkCancelJob
    {
        /*
            BulkCancelJob requests cancellation of a bulk job.
            WARNING: this changes data.  The job stops processing and cannot be resumed.

            Parameters:
                object  - required.  The bulk object type the job was submitted under: "order" or "customer".
                jobId   - required.  The job id returned by BulkSubmitJob or BulkListJobs.

            Behavior:
                - A queued job is cancelled immediately (HTTP 200).
                - An in_progress job is finalized as cancelled between records (HTTP 202).  Records that were
                  already processed are NOT rolled back; they stand.
                - Only queued or in_progress jobs can be cancelled.  A job that already reached a terminal
                  status (succeeded, partial_success, failed, cancelled) cannot be cancelled.

            There is no response body.  Call BulkGetJob afterwards to confirm the job reached "cancelled".
         */
        public static void Execute()
        {
            BulkApi bulkApi = new BulkApi(Constants.ApiKey);

            string objectType = "customer";
            // Replace with the id of a queued or in_progress job.  Find one with BulkListJobs.cs using status "queued".
            string jobId = "uc-bulk-134c10e4f8a8406d819ea39de246298c";

            try
            {
                bulkApi.BulkCancelJob(objectType, jobId);
                Console.WriteLine("Cancellation requested for job " + jobId);
            }
            catch (ApiException e)
            {
                Console.WriteLine("Error cancelling bulk job: " + e.Message);
                Console.WriteLine(e.ErrorContent);
            }
        }
    }
}
```


### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **_object** | **string**| Object type | 
 **jobId** | **string**| The bulk job id | 

### Return type

void (empty response body)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** |  |  -  |
| **202** |  |  -  |
| **400** | Status Code 400: bad request input such as invalid json |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **401** | Status Code 401: invalid credentials supplied |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **410** | Status Code 410: Your authorized application has been disabled by UltraCart |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **429** | Status Code 429: you have exceeded the allowed API call rate limit for your application. |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **500** | Status Code 500: any server side error.  the body will contain a generic server error message |  * UC-REST-ERROR - Contains human readable error message <br>  |

[[Back to top]](#)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## BulkGenerateUploadUrl

> BulkUploadUrlResponse BulkGenerateUploadUrl (string _object)

Generate a presigned upload URL for a bulk payload

Returns a presigned S3 PUT URL the merchant uploads NDJSON to, plus the s3_key to pass to submit. 


### Example

```csharp
using System;
using com.ultracart.admin.v2.Api;
using com.ultracart.admin.v2.Client;
using com.ultracart.admin.v2.Model;

namespace SdkSample.bulk
{
    public class BulkGenerateUploadUrl
    {
        /*
            BulkGenerateUploadUrl is step one of every bulk job.  It returns a presigned S3 PUT URL that you
            upload your NDJSON payload to, plus the S3Key you pass to BulkSubmitJob afterwards.

            Parameters:
                object  - required.  The bulk object type the payload will contain: "order" or "customer".

            Response fields:
                UploadUrl   - presigned S3 URL.  Upload with a plain HTTP PUT (Content-Type: application/x-ndjson).
                              The URL carries its own auth, so the PUT does NOT go through the SDK.
                S3Key       - opaque reference to pass back as BulkJobRequest.S3Key on BulkSubmitJob.
                ExpiresAt   - the upload URL stops working after this time.
                MaxRecords  - the most NDJSON lines a single job may contain.

            The payload is NDJSON: one minified JSON object per line, LF separated, UTF-8, no array wrapper.
            Each line also carries a top-level _merchant_record_id used for de-duplication.

            Calling this endpoint does not change any data, but it does issue a new upload slot each time.
            See BulkImportOrders.cs and BulkUpsertCustomers.cs for the complete upload, submit and poll flow.
         */
        public static void Execute()
        {
            BulkApi bulkApi = new BulkApi(Constants.ApiKey);

            string objectType = "customer";

            try
            {
                BulkUploadUrlResponse response = bulkApi.BulkGenerateUploadUrl(objectType);

                Console.WriteLine("upload_url=" + response.UploadUrl);
                Console.WriteLine("s3_key=" + response.S3Key);
                Console.WriteLine("expires_at=" + response.ExpiresAt);
                Console.WriteLine("max_records=" + response.MaxRecords);
            }
            catch (ApiException e)
            {
                Console.WriteLine("Error generating bulk upload url: " + e.Message);
                Console.WriteLine(e.ErrorContent);
            }
        }
    }
}
```


### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **_object** | **string**| Object type | 

### Return type

[**BulkUploadUrlResponse**](BulkUploadUrlResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **400** | Status Code 400: bad request input such as invalid json |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **401** | Status Code 401: invalid credentials supplied |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **410** | Status Code 410: Your authorized application has been disabled by UltraCart |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **429** | Status Code 429: you have exceeded the allowed API call rate limit for your application. |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **500** | Status Code 500: any server side error.  the body will contain a generic server error message |  * UC-REST-ERROR - Contains human readable error message <br>  |

[[Back to top]](#)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## BulkGetJob

> BulkJobResponse BulkGetJob (string _object, string jobId)

Retrieve a bulk job's status and counts


### Example

```csharp
using System;
using com.ultracart.admin.v2.Api;
using com.ultracart.admin.v2.Client;
using com.ultracart.admin.v2.Model;

namespace SdkSample.bulk
{
    public class BulkGetJob
    {
        /*
            BulkGetJob retrieves a single bulk job's status and record counts.  This is a read-only call
            and is what you poll after BulkSubmitJob until the job reaches a terminal status.

            Parameters:
                object  - required.  The bulk object type the job was submitted under: "order" or "customer".
                jobId   - required.  The job id returned by BulkSubmitJob or BulkListJobs.

            Job status values: queued, in_progress, succeeded, partial_success, failed, cancelled.
            The last four are terminal.  QueuePosition is only populated for queued jobs.
            ResultsSummaryUrl is a short-lived presigned link to the per-record results file once the
            job has finished.  Use BulkGetJobRecords to page through results through the API instead.

            Bulk endpoints have their own rate-limit bucket, so polling does not consume your normal REST
            budget, but please still poll politely (every few seconds).
         */
        public static void Execute()
        {
            BulkApi bulkApi = new BulkApi(Constants.ApiKey);

            string objectType = "customer";
            string jobId = "uc-bulk-134c10e4f8a8406d819ea39de246298c"; // replace with your own job id (see BulkListJobs.cs)

            try
            {
                BulkJob job = bulkApi.BulkGetJob(objectType, jobId).BulkJob;

                Console.WriteLine("Job " + job.JobId + " (" + job.Object + " " + job.Operation + ")");
                Console.WriteLine("  status=" + job.Status);
                Console.WriteLine("  submitted_at=" + job.SubmittedAt + " started_at=" + job.StartedAt
                                  + " completed_at=" + job.CompletedAt);
                Console.WriteLine("  total=" + job.TotalRecords + " processed=" + job.ProcessedRecords
                                  + " success=" + job.SuccessCount + " failed=" + job.FailCount
                                  + " duplicate=" + job.DuplicateCount);
                if (job.Status == BulkJob.StatusEnum.Queued)
                {
                    Console.WriteLine("  queue_position=" + job.QueuePosition);
                }
                if (job.ErrorCode != null)
                {
                    Console.WriteLine("  error_code=" + job.ErrorCode);
                }
            }
            catch (ApiException e)
            {
                Console.WriteLine("Error getting bulk job: " + e.Message);
                Console.WriteLine(e.ErrorContent);
            }
        }
    }
}
```


### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **_object** | **string**| Object type | 
 **jobId** | **string**| The bulk job id | 

### Return type

[**BulkJobResponse**](BulkJobResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **400** | Status Code 400: bad request input such as invalid json |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **401** | Status Code 401: invalid credentials supplied |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **410** | Status Code 410: Your authorized application has been disabled by UltraCart |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **429** | Status Code 429: you have exceeded the allowed API call rate limit for your application. |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **500** | Status Code 500: any server side error.  the body will contain a generic server error message |  * UC-REST-ERROR - Contains human readable error message <br>  |

[[Back to top]](#)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## BulkGetJobRecords

> BulkRecordsResponse BulkGetJobRecords (string _object, string jobId, string status = null, string cursor = null, int? limit = null)

Paginate a bulk job's per-record results


### Example

```csharp
using System;
using com.ultracart.admin.v2.Api;
using com.ultracart.admin.v2.Client;
using com.ultracart.admin.v2.Model;

namespace SdkSample.bulk
{
    public class BulkGetJobRecords
    {
        /*
            BulkGetJobRecords pages through the per-record results of a bulk job.  This is a read-only call.

            Parameters:
                object  - required.  The bulk object type the job was submitted under: "order" or "customer".
                jobId   - required.  The job id returned by BulkSubmitJob or BulkListJobs.
                status  - optional.  Filter by per-record result status: success, failed or duplicate.
                cursor  - optional.  Opaque pagination cursor.  Pass the NextCursor from the previous page.
                limit   - optional.  Page size (default 100, max 1000).

            Each BulkRecord reports the NDJSON LineNumber, your MerchantRecordId, the record Status,
            the UltraCart id it landed as (UcId), and for upsert jobs the Action taken (inserted or updated).
            Failed records carry an ErrorCode and ErrorMessage.

            The most common use is listing only the failed records so they can be fixed and resubmitted.
            A job with no matching records returns an empty Records list.  That is a success, not an error.
         */
        public static void Execute()
        {
            BulkApi bulkApi = new BulkApi(Constants.ApiKey);

            string objectType = "customer";
            string jobId = "uc-bulk-134c10e4f8a8406d819ea39de246298c"; // replace with your own job id (see BulkListJobs.cs)
            string status = null; // optional: "failed" to only show failed records
            int limit = 100;

            try
            {
                string cursor = null;
                do
                {
                    BulkRecordsResponse response = bulkApi.BulkGetJobRecords(objectType, jobId, status, cursor, limit);

                    if (response.Records != null)
                    {
                        foreach (BulkRecord record in response.Records)
                        {
                            Console.WriteLine("line " + record.LineNumber + " [" + record.MerchantRecordId + "]"
                                              + " status=" + record.Status + " action=" + record.Action
                                              + " uc_id=" + record.UcId);
                            if (record.ErrorCode != null)
                            {
                                Console.WriteLine("    " + record.ErrorCode + ": " + record.ErrorMessage);
                            }
                        }
                    }

                    cursor = response.NextCursor;
                } while (!string.IsNullOrEmpty(cursor));

                Console.WriteLine("Done listing records for job " + jobId);
            }
            catch (ApiException e)
            {
                Console.WriteLine("Error getting bulk job records: " + e.Message);
                Console.WriteLine(e.ErrorContent);
            }
        }
    }
}
```


### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **_object** | **string**| Object type | 
 **jobId** | **string**| The bulk job id | 
 **status** | **string**| Filter by per-record result status (success, failed, duplicate) | [optional] 
 **cursor** | **string**| Opaque pagination cursor | [optional] 
 **limit** | **int?**| Page size (default 100, max 1000) | [optional] 

### Return type

[**BulkRecordsResponse**](BulkRecordsResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **400** | Status Code 400: bad request input such as invalid json |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **401** | Status Code 401: invalid credentials supplied |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **410** | Status Code 410: Your authorized application has been disabled by UltraCart |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **429** | Status Code 429: you have exceeded the allowed API call rate limit for your application. |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **500** | Status Code 500: any server side error.  the body will contain a generic server error message |  * UC-REST-ERROR - Contains human readable error message <br>  |

[[Back to top]](#)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## BulkListJobs

> BulkJobsResponse BulkListJobs (string _object, string status = null, string cursor = null, int? limit = null)

List bulk jobs for the calling merchant


### Example

```csharp
using System;
using com.ultracart.admin.v2.Api;
using com.ultracart.admin.v2.Client;
using com.ultracart.admin.v2.Model;

namespace SdkSample.bulk
{
    public class BulkListJobs
    {
        /*
            BulkListJobs lists the bulk jobs submitted by the calling merchant for one object type.
            This is a read-only call.

            Parameters:
                object  - required.  The bulk object type: "order" or "customer".
                status  - optional.  Filter by job status: queued, in_progress, succeeded, partial_success,
                          failed or cancelled.  Pass null for all.
                cursor  - optional.  Opaque pagination cursor.  Pass the NextCursor from the previous page.
                limit   - optional.  Page size (default 100, max 1000).

            Each BulkJob carries its JobId, Status, Operation (insert or upsert) and the record counts
            (TotalRecords, ProcessedRecords, SuccessCount, FailCount, DuplicateCount).  A merchant may
            only have one active job at a time; additional submissions queue and report a QueuePosition.

            A merchant with no bulk jobs gets back an empty BulkJobs list.  That is a success, not an error.
         */
        public static void Execute()
        {
            BulkApi bulkApi = new BulkApi(Constants.ApiKey);

            string objectType = "customer";
            string status = null; // optional status filter, for example "succeeded"
            int limit = 100;

            try
            {
                string cursor = null;
                do
                {
                    BulkJobsResponse response = bulkApi.BulkListJobs(objectType, status, cursor, limit);

                    if (response.BulkJobs != null)
                    {
                        foreach (BulkJob job in response.BulkJobs)
                        {
                            Console.WriteLine(job.JobId + " status=" + job.Status + " operation=" + job.Operation
                                              + " submitted_at=" + job.SubmittedAt);
                            Console.WriteLine("    total=" + job.TotalRecords + " processed=" + job.ProcessedRecords
                                              + " success=" + job.SuccessCount + " failed=" + job.FailCount
                                              + " duplicate=" + job.DuplicateCount);
                        }
                    }

                    cursor = response.NextCursor;
                } while (!string.IsNullOrEmpty(cursor));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Error listing bulk jobs: " + e.Message);
                Console.WriteLine(e.ErrorContent);
            }
        }
    }
}
```


### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **_object** | **string**| Object type | 
 **status** | **string**| Filter by job status | [optional] 
 **cursor** | **string**| Opaque pagination cursor | [optional] 
 **limit** | **int?**| Page size (default 100, max 1000) | [optional] 

### Return type

[**BulkJobsResponse**](BulkJobsResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **400** | Status Code 400: bad request input such as invalid json |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **401** | Status Code 401: invalid credentials supplied |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **410** | Status Code 410: Your authorized application has been disabled by UltraCart |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **429** | Status Code 429: you have exceeded the allowed API call rate limit for your application. |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **500** | Status Code 500: any server side error.  the body will contain a generic server error message |  * UC-REST-ERROR - Contains human readable error message <br>  |

[[Back to top]](#)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## BulkSubmitJob

> BulkJobResponse BulkSubmitJob (string _object, BulkJobRequest bulkJob)

Submit a bulk job

Submits a job referencing a previously uploaded NDJSON object. One active job per merchant; additional submissions queue. The bulk surface is write-only (insert / upsert); it has no bulk read or export operation. 


### Example

```csharp
using System;
using com.ultracart.admin.v2.Api;
using com.ultracart.admin.v2.Client;
using com.ultracart.admin.v2.Model;

namespace SdkSample.bulk
{
    public class BulkSubmitJob
    {
        /*
            BulkSubmitJob submits a bulk job that processes an NDJSON file you already uploaded.
            WARNING: this changes data.  Every line in the uploaded file is inserted (or upserted) as a real record.

            Parameters:
                object   - required.  The bulk object type: "order" or "customer".
                bulkJob  - required.  A BulkJobRequest with:
                    S3Key          - required.  The S3Key returned by BulkGenerateUploadUrl, after you have PUT
                                     your NDJSON to the matching UploadUrl.
                    Operation      - Insert (create only, the default) or Upsert (create or replace).
                                     Upsert is currently supported for "customer" only; upsert on "order" is a 400.
                    WebhookUrl     - optional.  UltraCart POSTs to this URL once when the job completes.
                    WebhookSecret  - optional.  Echoed in the completion POST's Authorization header.

            Only one job per merchant is active at a time.  Additional submissions queue and report a
            QueuePosition.  Poll BulkGetJob until the status is succeeded, partial_success, failed or
            cancelled, then use BulkGetJobRecords to review per-record results.

            The bulk surface is write-only.  There is no bulk read or export operation.
            See BulkImportOrders.cs and BulkUpsertCustomers.cs for the complete upload, submit and poll flow.
         */
        public static void Execute()
        {
            BulkApi bulkApi = new BulkApi(Constants.ApiKey);

            string objectType = "customer";

            // The S3Key comes from BulkGenerateUploadUrl.  Upload your NDJSON to its UploadUrl first.
            string s3Key = "REPLACE_WITH_S3_KEY_FROM_BULK_GENERATE_UPLOAD_URL";

            BulkJobRequest bulkJobRequest = new BulkJobRequest
            {
                S3Key = s3Key,
                Operation = BulkJobRequest.OperationEnum.Insert
                // WebhookUrl = "https://example.com/hooks/bulk", // optional completion POST
                // WebhookSecret = "my-shared-secret"             // optional
            };

            try
            {
                BulkJob job = bulkApi.BulkSubmitJob(objectType, bulkJobRequest).BulkJob;

                Console.WriteLine("Submitted job " + job.JobId + " status=" + job.Status
                                  + " operation=" + job.Operation);
                if (job.Status == BulkJob.StatusEnum.Queued)
                {
                    Console.WriteLine("  queue_position=" + job.QueuePosition);
                }
            }
            catch (ApiException e)
            {
                Console.WriteLine("Error submitting bulk job: " + e.Message);
                Console.WriteLine(e.ErrorContent);
            }
        }
    }
}
```


### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **_object** | **string**| Object type | 
 **bulkJob** | [**BulkJobRequest**](BulkJobRequest.md)| Bulk job submission | 

### Return type

[**BulkJobResponse**](BulkJobResponse.md)

### Authorization

[ultraCartOauth](../README.md#ultraCartOauth), [ultraCartSimpleApiKey](../README.md#ultraCartSimpleApiKey)

### HTTP request headers

- **Content-Type**: application/json; charset=UTF-8
- **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response |  -  |
| **400** | Status Code 400: bad request input such as invalid json |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **401** | Status Code 401: invalid credentials supplied |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **410** | Status Code 410: Your authorized application has been disabled by UltraCart |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **429** | Status Code 429: you have exceeded the allowed API call rate limit for your application. |  * UC-REST-ERROR - Contains human readable error message <br>  |
| **500** | Status Code 500: any server side error.  the body will contain a generic server error message |  * UC-REST-ERROR - Contains human readable error message <br>  |

[[Back to top]](#)
[[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

