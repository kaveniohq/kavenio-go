# \MediaAPI

All URIs are relative to *https://api.kavenio.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateMediaPresign**](MediaAPI.md#CreateMediaPresign) | **Post** /v1/media/presign | Create a media presign URL
[**UploadMediaBatch**](MediaAPI.md#UploadMediaBatch) | **Post** /v1/media/upload | Upload media
[**ValidateMedia**](MediaAPI.md#ValidateMedia) | **Post** /v1/tools/validate/media | Validate media



## CreateMediaPresign

> CreateMediaPresign200Response CreateMediaPresign(ctx).CreateMediaPresignRequest(createMediaPresignRequest).Execute()

Create a media presign URL



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/kaveniohq/kavenio-go/generated/go"
)

func main() {
	createMediaPresignRequest := *openapiclient.NewCreateMediaPresignRequest("Filename_example", "ContentType_example") // CreateMediaPresignRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MediaAPI.CreateMediaPresign(context.Background()).CreateMediaPresignRequest(createMediaPresignRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MediaAPI.CreateMediaPresign``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateMediaPresign`: CreateMediaPresign200Response
	fmt.Fprintf(os.Stdout, "Response from `MediaAPI.CreateMediaPresign`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateMediaPresignRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createMediaPresignRequest** | [**CreateMediaPresignRequest**](CreateMediaPresignRequest.md) |  | 

### Return type

[**CreateMediaPresign200Response**](CreateMediaPresign200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UploadMediaBatch

> UploadMediaBatch200Response UploadMediaBatch(ctx).UploadMediaBatchRequest(uploadMediaBatchRequest).Execute()

Upload media



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/kaveniohq/kavenio-go/generated/go"
)

func main() {
	uploadMediaBatchRequest := *openapiclient.NewUploadMediaBatchRequest([]openapiclient.UploadMediaBatchRequestItemsInner{*openapiclient.NewUploadMediaBatchRequestItemsInner("FileName_example", "ContentType_example", "Base64Data_example")}) // UploadMediaBatchRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MediaAPI.UploadMediaBatch(context.Background()).UploadMediaBatchRequest(uploadMediaBatchRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MediaAPI.UploadMediaBatch``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UploadMediaBatch`: UploadMediaBatch200Response
	fmt.Fprintf(os.Stdout, "Response from `MediaAPI.UploadMediaBatch`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiUploadMediaBatchRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **uploadMediaBatchRequest** | [**UploadMediaBatchRequest**](UploadMediaBatchRequest.md) |  | 

### Return type

[**UploadMediaBatch200Response**](UploadMediaBatch200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ValidateMedia

> ValidateMedia200Response ValidateMedia(ctx).ValidateMediaRequest(validateMediaRequest).Execute()

Validate media



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/kaveniohq/kavenio-go/generated/go"
)

func main() {
	validateMediaRequest := *openapiclient.NewValidateMediaRequest("Url_example") // ValidateMediaRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MediaAPI.ValidateMedia(context.Background()).ValidateMediaRequest(validateMediaRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MediaAPI.ValidateMedia``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ValidateMedia`: ValidateMedia200Response
	fmt.Fprintf(os.Stdout, "Response from `MediaAPI.ValidateMedia`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiValidateMediaRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **validateMediaRequest** | [**ValidateMediaRequest**](ValidateMediaRequest.md) |  | 

### Return type

[**ValidateMedia200Response**](ValidateMedia200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

