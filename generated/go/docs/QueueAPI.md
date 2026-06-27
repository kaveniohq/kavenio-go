# \QueueAPI

All URIs are relative to *https://api.kavenio.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateQueueSlotSchedule**](QueueAPI.md#CreateQueueSlotSchedule) | **Post** /v1/queue/slots | Create a queue schedule
[**DeleteQueueSlotSchedule**](QueueAPI.md#DeleteQueueSlotSchedule) | **Delete** /v1/queue/slots | Delete a queue schedule
[**GetNextQueueSlot**](QueueAPI.md#GetNextQueueSlot) | **Get** /v1/queue/next-slot | Get next queue slot
[**ListQueueSlots**](QueueAPI.md#ListQueueSlots) | **Get** /v1/queue/slots | List queue schedules
[**PreviewQueueSlots**](QueueAPI.md#PreviewQueueSlots) | **Get** /v1/queue/preview | Preview queue slots
[**UpdateQueueSlotSchedule**](QueueAPI.md#UpdateQueueSlotSchedule) | **Put** /v1/queue/slots | Update a queue schedule



## CreateQueueSlotSchedule

> UpdateQueueSlotSchedule200Response CreateQueueSlotSchedule(ctx).CreateQueueSlotScheduleRequest(createQueueSlotScheduleRequest).Execute()

Create a queue schedule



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
	createQueueSlotScheduleRequest := *openapiclient.NewCreateQueueSlotScheduleRequest("ProfileId_example", "Name_example", "Timezone_example") // CreateQueueSlotScheduleRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.QueueAPI.CreateQueueSlotSchedule(context.Background()).CreateQueueSlotScheduleRequest(createQueueSlotScheduleRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `QueueAPI.CreateQueueSlotSchedule``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateQueueSlotSchedule`: UpdateQueueSlotSchedule200Response
	fmt.Fprintf(os.Stdout, "Response from `QueueAPI.CreateQueueSlotSchedule`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateQueueSlotScheduleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createQueueSlotScheduleRequest** | [**CreateQueueSlotScheduleRequest**](CreateQueueSlotScheduleRequest.md) |  | 

### Return type

[**UpdateQueueSlotSchedule200Response**](UpdateQueueSlotSchedule200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteQueueSlotSchedule

> DeletePost200Response DeleteQueueSlotSchedule(ctx).ProfileId(profileId).QueueId(queueId).Execute()

Delete a queue schedule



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
	profileId := "profileId_example" // string | 
	queueId := "queueId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.QueueAPI.DeleteQueueSlotSchedule(context.Background()).ProfileId(profileId).QueueId(queueId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `QueueAPI.DeleteQueueSlotSchedule``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DeleteQueueSlotSchedule`: DeletePost200Response
	fmt.Fprintf(os.Stdout, "Response from `QueueAPI.DeleteQueueSlotSchedule`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiDeleteQueueSlotScheduleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **profileId** | **string** |  | 
 **queueId** | **string** |  | 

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


## GetNextQueueSlot

> PreviewQueueSlots200Response GetNextQueueSlot(ctx).ProfileId(profileId).QueueId(queueId).After(after).Execute()

Get next queue slot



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
	profileId := "profileId_example" // string | 
	queueId := "queueId_example" // string |  (optional)
	after := time.Now() // time.Time |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.QueueAPI.GetNextQueueSlot(context.Background()).ProfileId(profileId).QueueId(queueId).After(after).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `QueueAPI.GetNextQueueSlot``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetNextQueueSlot`: PreviewQueueSlots200Response
	fmt.Fprintf(os.Stdout, "Response from `QueueAPI.GetNextQueueSlot`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetNextQueueSlotRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **profileId** | **string** |  | 
 **queueId** | **string** |  | 
 **after** | **time.Time** |  | 

### Return type

[**PreviewQueueSlots200Response**](PreviewQueueSlots200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListQueueSlots

> ListQueueSlots200Response ListQueueSlots(ctx).ProfileId(profileId).QueueId(queueId).All(all).Execute()

List queue schedules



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
	profileId := "profileId_example" // string | 
	queueId := "queueId_example" // string |  (optional)
	all := "all_example" // string |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.QueueAPI.ListQueueSlots(context.Background()).ProfileId(profileId).QueueId(queueId).All(all).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `QueueAPI.ListQueueSlots``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListQueueSlots`: ListQueueSlots200Response
	fmt.Fprintf(os.Stdout, "Response from `QueueAPI.ListQueueSlots`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListQueueSlotsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **profileId** | **string** |  | 
 **queueId** | **string** |  | 
 **all** | **string** |  | 

### Return type

[**ListQueueSlots200Response**](ListQueueSlots200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## PreviewQueueSlots

> PreviewQueueSlots200Response PreviewQueueSlots(ctx).ProfileId(profileId).QueueId(queueId).Count(count).After(after).Execute()

Preview queue slots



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
	profileId := "profileId_example" // string | 
	queueId := "queueId_example" // string |  (optional)
	count := int32(56) // int32 |  (optional)
	after := time.Now() // time.Time |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.QueueAPI.PreviewQueueSlots(context.Background()).ProfileId(profileId).QueueId(queueId).Count(count).After(after).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `QueueAPI.PreviewQueueSlots``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `PreviewQueueSlots`: PreviewQueueSlots200Response
	fmt.Fprintf(os.Stdout, "Response from `QueueAPI.PreviewQueueSlots`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiPreviewQueueSlotsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **profileId** | **string** |  | 
 **queueId** | **string** |  | 
 **count** | **int32** |  | 
 **after** | **time.Time** |  | 

### Return type

[**PreviewQueueSlots200Response**](PreviewQueueSlots200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateQueueSlotSchedule

> UpdateQueueSlotSchedule200Response UpdateQueueSlotSchedule(ctx).UpdateQueueSlotScheduleRequest(updateQueueSlotScheduleRequest).Execute()

Update a queue schedule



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
	updateQueueSlotScheduleRequest := *openapiclient.NewUpdateQueueSlotScheduleRequest("ProfileId_example", "QueueId_example") // UpdateQueueSlotScheduleRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.QueueAPI.UpdateQueueSlotSchedule(context.Background()).UpdateQueueSlotScheduleRequest(updateQueueSlotScheduleRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `QueueAPI.UpdateQueueSlotSchedule``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateQueueSlotSchedule`: UpdateQueueSlotSchedule200Response
	fmt.Fprintf(os.Stdout, "Response from `QueueAPI.UpdateQueueSlotSchedule`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiUpdateQueueSlotScheduleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateQueueSlotScheduleRequest** | [**UpdateQueueSlotScheduleRequest**](UpdateQueueSlotScheduleRequest.md) |  | 

### Return type

[**UpdateQueueSlotSchedule200Response**](UpdateQueueSlotSchedule200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

