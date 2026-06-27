# \ValidationAPI

All URIs are relative to *https://api.kavenio.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ValidatePost**](ValidationAPI.md#ValidatePost) | **Post** /v1/tools/validate/post | Validate a post
[**ValidatePostLength**](ValidationAPI.md#ValidatePostLength) | **Post** /v1/tools/validate/post-length | Validate post length



## ValidatePost

> ValidatePost200Response ValidatePost(ctx).CreatePostRequest(createPostRequest).Execute()

Validate a post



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
	resp, r, err := apiClient.ValidationAPI.ValidatePost(context.Background()).CreatePostRequest(createPostRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ValidationAPI.ValidatePost``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ValidatePost`: ValidatePost200Response
	fmt.Fprintf(os.Stdout, "Response from `ValidationAPI.ValidatePost`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiValidatePostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createPostRequest** | [**CreatePostRequest**](CreatePostRequest.md) |  | 

### Return type

[**ValidatePost200Response**](ValidatePost200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ValidatePostLength

> ValidatePostLength200Response ValidatePostLength(ctx).ValidatePostLengthRequest(validatePostLengthRequest).Execute()

Validate post length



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
	validatePostLengthRequest := *openapiclient.NewValidatePostLengthRequest("Text_example") // ValidatePostLengthRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ValidationAPI.ValidatePostLength(context.Background()).ValidatePostLengthRequest(validatePostLengthRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ValidationAPI.ValidatePostLength``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ValidatePostLength`: ValidatePostLength200Response
	fmt.Fprintf(os.Stdout, "Response from `ValidationAPI.ValidatePostLength`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiValidatePostLengthRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **validatePostLengthRequest** | [**ValidatePostLengthRequest**](ValidatePostLengthRequest.md) |  | 

### Return type

[**ValidatePostLength200Response**](ValidatePostLength200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

