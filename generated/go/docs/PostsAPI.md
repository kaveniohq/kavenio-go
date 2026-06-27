# \PostsAPI

All URIs are relative to *https://api.kavenio.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**BulkUploadPosts**](PostsAPI.md#BulkUploadPosts) | **Post** /v1/posts/bulk-upload | Bulk upload posts
[**CreatePost**](PostsAPI.md#CreatePost) | **Post** /v1/posts | Create a post
[**DeletePost**](PostsAPI.md#DeletePost) | **Delete** /v1/posts/{postId} | Delete a post
[**EditPublishedPost**](PostsAPI.md#EditPublishedPost) | **Post** /v1/posts/{postId}/edit | Edit a published post
[**GetPost**](PostsAPI.md#GetPost) | **Get** /v1/posts/{postId} | Get a post
[**ListPosts**](PostsAPI.md#ListPosts) | **Get** /v1/posts | List posts
[**ReplacePost**](PostsAPI.md#ReplacePost) | **Put** /v1/posts/{postId} | Replace post fields
[**RetryPost**](PostsAPI.md#RetryPost) | **Post** /v1/posts/{postId}/retry | Retry post publishing
[**UnpublishPost**](PostsAPI.md#UnpublishPost) | **Post** /v1/posts/{postId}/unpublish | Unpublish a post
[**UpdatePost**](PostsAPI.md#UpdatePost) | **Patch** /v1/posts/{postId} | Update a post



## BulkUploadPosts

> BulkUploadPosts201Response BulkUploadPosts(ctx).BulkUploadPostsRequest(bulkUploadPostsRequest).Execute()

Bulk upload posts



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
	bulkUploadPostsRequest := *openapiclient.NewBulkUploadPostsRequest("Csv_example") // BulkUploadPostsRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PostsAPI.BulkUploadPosts(context.Background()).BulkUploadPostsRequest(bulkUploadPostsRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PostsAPI.BulkUploadPosts``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `BulkUploadPosts`: BulkUploadPosts201Response
	fmt.Fprintf(os.Stdout, "Response from `PostsAPI.BulkUploadPosts`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiBulkUploadPostsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bulkUploadPostsRequest** | [**BulkUploadPostsRequest**](BulkUploadPostsRequest.md) |  | 

### Return type

[**BulkUploadPosts201Response**](BulkUploadPosts201Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreatePost

> CreatePost201Response CreatePost(ctx).CreatePostRequest(createPostRequest).Execute()

Create a post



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
	createPostRequest := *openapiclient.NewCreatePostRequest() // CreatePostRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PostsAPI.CreatePost(context.Background()).CreatePostRequest(createPostRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PostsAPI.CreatePost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreatePost`: CreatePost201Response
	fmt.Fprintf(os.Stdout, "Response from `PostsAPI.CreatePost`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreatePostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createPostRequest** | [**CreatePostRequest**](CreatePostRequest.md) |  | 

### Return type

[**CreatePost201Response**](CreatePost201Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeletePost

> DeletePost200Response DeletePost(ctx, postId).Execute()

Delete a post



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
	postId := "postId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PostsAPI.DeletePost(context.Background(), postId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PostsAPI.DeletePost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DeletePost`: DeletePost200Response
	fmt.Fprintf(os.Stdout, "Response from `PostsAPI.DeletePost`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**postId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeletePostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**DeletePost200Response**](DeletePost200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## EditPublishedPost

> CreatePost201Response EditPublishedPost(ctx, postId).EditPublishedPostRequest(editPublishedPostRequest).Execute()

Edit a published post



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
	postId := "postId_example" // string | 
	editPublishedPostRequest := *openapiclient.NewEditPublishedPostRequest() // EditPublishedPostRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PostsAPI.EditPublishedPost(context.Background(), postId).EditPublishedPostRequest(editPublishedPostRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PostsAPI.EditPublishedPost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `EditPublishedPost`: CreatePost201Response
	fmt.Fprintf(os.Stdout, "Response from `PostsAPI.EditPublishedPost`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**postId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiEditPublishedPostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **editPublishedPostRequest** | [**EditPublishedPostRequest**](EditPublishedPostRequest.md) |  | 

### Return type

[**CreatePost201Response**](CreatePost201Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPost

> CreatePost201Response GetPost(ctx, postId).Execute()

Get a post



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
	postId := "postId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PostsAPI.GetPost(context.Background(), postId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PostsAPI.GetPost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPost`: CreatePost201Response
	fmt.Fprintf(os.Stdout, "Response from `PostsAPI.GetPost`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**postId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetPostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**CreatePost201Response**](CreatePost201Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListPosts

> ListPosts200Response ListPosts(ctx).ProfileId(profileId).AccountId(accountId).Platform(platform).Status(status).Search(search).FromDate(fromDate).ToDate(toDate).Page(page).Limit(limit).Execute()

List posts



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	openapiclient "github.com/kaveniohq/kavenio-go/generated/go"
)

func main() {
	profileId := "profileId_example" // string |  (optional)
	accountId := "accountId_example" // string |  (optional)
	platform := "platform_example" // string |  (optional)
	status := "status_example" // string |  (optional)
	search := "search_example" // string |  (optional)
	fromDate := time.Now() // time.Time |  (optional)
	toDate := time.Now() // time.Time |  (optional)
	page := int32(56) // int32 |  (optional)
	limit := int32(56) // int32 |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PostsAPI.ListPosts(context.Background()).ProfileId(profileId).AccountId(accountId).Platform(platform).Status(status).Search(search).FromDate(fromDate).ToDate(toDate).Page(page).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PostsAPI.ListPosts``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListPosts`: ListPosts200Response
	fmt.Fprintf(os.Stdout, "Response from `PostsAPI.ListPosts`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListPostsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **profileId** | **string** |  | 
 **accountId** | **string** |  | 
 **platform** | **string** |  | 
 **status** | **string** |  | 
 **search** | **string** |  | 
 **fromDate** | **time.Time** |  | 
 **toDate** | **time.Time** |  | 
 **page** | **int32** |  | 
 **limit** | **int32** |  | 

### Return type

[**ListPosts200Response**](ListPosts200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ReplacePost

> CreatePost201Response ReplacePost(ctx, postId).ReplacePostRequest(replacePostRequest).Execute()

Replace post fields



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
	postId := "postId_example" // string | 
	replacePostRequest := *openapiclient.NewReplacePostRequest() // ReplacePostRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PostsAPI.ReplacePost(context.Background(), postId).ReplacePostRequest(replacePostRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PostsAPI.ReplacePost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ReplacePost`: CreatePost201Response
	fmt.Fprintf(os.Stdout, "Response from `PostsAPI.ReplacePost`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**postId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiReplacePostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **replacePostRequest** | [**ReplacePostRequest**](ReplacePostRequest.md) |  | 

### Return type

[**CreatePost201Response**](CreatePost201Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## RetryPost

> CreatePost201Response RetryPost(ctx, postId).RetryPostRequest(retryPostRequest).Execute()

Retry post publishing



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
	postId := "postId_example" // string | 
	retryPostRequest := *openapiclient.NewRetryPostRequest() // RetryPostRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PostsAPI.RetryPost(context.Background(), postId).RetryPostRequest(retryPostRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PostsAPI.RetryPost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `RetryPost`: CreatePost201Response
	fmt.Fprintf(os.Stdout, "Response from `PostsAPI.RetryPost`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**postId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiRetryPostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **retryPostRequest** | [**RetryPostRequest**](RetryPostRequest.md) |  | 

### Return type

[**CreatePost201Response**](CreatePost201Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UnpublishPost

> CreatePost201Response UnpublishPost(ctx, postId).UnpublishPostRequest(unpublishPostRequest).Execute()

Unpublish a post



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
	postId := "postId_example" // string | 
	unpublishPostRequest := *openapiclient.NewUnpublishPostRequest() // UnpublishPostRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PostsAPI.UnpublishPost(context.Background(), postId).UnpublishPostRequest(unpublishPostRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PostsAPI.UnpublishPost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UnpublishPost`: CreatePost201Response
	fmt.Fprintf(os.Stdout, "Response from `PostsAPI.UnpublishPost`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**postId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUnpublishPostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **unpublishPostRequest** | [**UnpublishPostRequest**](UnpublishPostRequest.md) |  | 

### Return type

[**CreatePost201Response**](CreatePost201Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdatePost

> CreatePost201Response UpdatePost(ctx, postId).ReplacePostRequest(replacePostRequest).Execute()

Update a post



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
	postId := "postId_example" // string | 
	replacePostRequest := *openapiclient.NewReplacePostRequest() // ReplacePostRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PostsAPI.UpdatePost(context.Background(), postId).ReplacePostRequest(replacePostRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PostsAPI.UpdatePost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdatePost`: CreatePost201Response
	fmt.Fprintf(os.Stdout, "Response from `PostsAPI.UpdatePost`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**postId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdatePostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **replacePostRequest** | [**ReplacePostRequest**](ReplacePostRequest.md) |  | 

### Return type

[**CreatePost201Response**](CreatePost201Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

