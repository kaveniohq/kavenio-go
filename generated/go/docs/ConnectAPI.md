# \ConnectAPI

All URIs are relative to *https://api.kavenio.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**BeginConnect**](ConnectAPI.md#BeginConnect) | **Post** /v1/connect/begin | Begin OAuth connect
[**CompleteConnect**](ConnectAPI.md#CompleteConnect) | **Post** /v1/connect/complete | Complete OAuth connect
[**CompleteHostedConnectCallback**](ConnectAPI.md#CompleteHostedConnectCallback) | **Get** /v1/connect/callback | Complete hosted OAuth callback
[**CompleteTokenConnect**](ConnectAPI.md#CompleteTokenConnect) | **Post** /v1/connect/token | Complete token connect
[**ConnectBlueskyCredentials**](ConnectAPI.md#ConnectBlueskyCredentials) | **Post** /v1/connect/bluesky/credentials | Connect Bluesky credentials
[**ConnectTelegramCredentials**](ConnectAPI.md#ConnectTelegramCredentials) | **Post** /v1/connect/telegram/credentials | Connect Telegram credentials
[**ListConnectProviders**](ConnectAPI.md#ListConnectProviders) | **Get** /v1/connect/providers | List connect providers
[**ListFacebookPages**](ConnectAPI.md#ListFacebookPages) | **Get** /v1/connect/facebook/pages | List Facebook Pages
[**ListGoogleBusinessConnectLocations**](ConnectAPI.md#ListGoogleBusinessConnectLocations) | **Get** /v1/connect/googlebusiness/locations | List Google Business connect locations
[**ListInstagramAccounts**](ConnectAPI.md#ListInstagramAccounts) | **Get** /v1/connect/instagram/accounts | List Instagram accounts
[**ListLinkedInOrganizations**](ConnectAPI.md#ListLinkedInOrganizations) | **Get** /v1/connect/linkedin/organizations | List LinkedIn organizations
[**ListPinterestBoards**](ConnectAPI.md#ListPinterestBoards) | **Get** /v1/connect/pinterest/boards | List Pinterest boards
[**ListRedditFlairs**](ConnectAPI.md#ListRedditFlairs) | **Get** /v1/connect/reddit/flairs | List Reddit flairs
[**ListRedditSubreddits**](ConnectAPI.md#ListRedditSubreddits) | **Get** /v1/connect/reddit/subreddits | List Reddit subreddits
[**ListYouTubeChannels**](ConnectAPI.md#ListYouTubeChannels) | **Get** /v1/connect/youtube/channels | List YouTube channels
[**ListYouTubePlaylists**](ConnectAPI.md#ListYouTubePlaylists) | **Get** /v1/connect/youtube/playlists | List YouTube playlists
[**SelectFacebookPage**](ConnectAPI.md#SelectFacebookPage) | **Post** /v1/connect/facebook/select-page | Select Facebook Page
[**SelectGoogleBusinessLocation**](ConnectAPI.md#SelectGoogleBusinessLocation) | **Post** /v1/connect/googlebusiness/select-location | Select Google Business location
[**SelectInstagramAccount**](ConnectAPI.md#SelectInstagramAccount) | **Post** /v1/connect/instagram/select-account | Select Instagram account
[**SelectLinkedInOrganization**](ConnectAPI.md#SelectLinkedInOrganization) | **Post** /v1/connect/linkedin/select-organization | Select LinkedIn organization
[**SelectPinterestBoard**](ConnectAPI.md#SelectPinterestBoard) | **Post** /v1/connect/pinterest/select-board | Select Pinterest board
[**SelectYouTubeChannel**](ConnectAPI.md#SelectYouTubeChannel) | **Post** /v1/connect/youtube/select-channel | Select YouTube channel



## BeginConnect

> BeginConnect200Response BeginConnect(ctx).BeginConnectRequest(beginConnectRequest).Execute()

Begin OAuth connect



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
	beginConnectRequest := *openapiclient.NewBeginConnectRequest("ProfileId_example", "Platform_example") // BeginConnectRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ConnectAPI.BeginConnect(context.Background()).BeginConnectRequest(beginConnectRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ConnectAPI.BeginConnect``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `BeginConnect`: BeginConnect200Response
	fmt.Fprintf(os.Stdout, "Response from `ConnectAPI.BeginConnect`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiBeginConnectRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **beginConnectRequest** | [**BeginConnectRequest**](BeginConnectRequest.md) |  | 

### Return type

[**BeginConnect200Response**](BeginConnect200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CompleteConnect

> CompleteConnect200Response CompleteConnect(ctx).CompleteConnectRequest(completeConnectRequest).Execute()

Complete OAuth connect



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
	completeConnectRequest := *openapiclient.NewCompleteConnectRequest("State_example", "Code_example") // CompleteConnectRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ConnectAPI.CompleteConnect(context.Background()).CompleteConnectRequest(completeConnectRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ConnectAPI.CompleteConnect``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CompleteConnect`: CompleteConnect200Response
	fmt.Fprintf(os.Stdout, "Response from `ConnectAPI.CompleteConnect`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCompleteConnectRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **completeConnectRequest** | [**CompleteConnectRequest**](CompleteConnectRequest.md) |  | 

### Return type

[**CompleteConnect200Response**](CompleteConnect200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CompleteHostedConnectCallback

> CompleteHostedConnectCallback(ctx).State(state).Code(code).Error_(error_).Execute()

Complete hosted OAuth callback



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
	state := "state_example" // string |  (optional)
	code := "code_example" // string |  (optional)
	error_ := "error__example" // string |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.ConnectAPI.CompleteHostedConnectCallback(context.Background()).State(state).Code(code).Error_(error_).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ConnectAPI.CompleteHostedConnectCallback``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCompleteHostedConnectCallbackRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **state** | **string** |  | 
 **code** | **string** |  | 
 **error_** | **string** |  | 

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CompleteTokenConnect

> CompleteConnect200Response CompleteTokenConnect(ctx).CompleteTokenConnectRequest(completeTokenConnectRequest).Execute()

Complete token connect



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
	completeTokenConnectRequest := *openapiclient.NewCompleteTokenConnectRequest("ProfileId_example", "Platform_example", "OauthToken_example", "OauthTokenSecret_example") // CompleteTokenConnectRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ConnectAPI.CompleteTokenConnect(context.Background()).CompleteTokenConnectRequest(completeTokenConnectRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ConnectAPI.CompleteTokenConnect``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CompleteTokenConnect`: CompleteConnect200Response
	fmt.Fprintf(os.Stdout, "Response from `ConnectAPI.CompleteTokenConnect`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCompleteTokenConnectRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **completeTokenConnectRequest** | [**CompleteTokenConnectRequest**](CompleteTokenConnectRequest.md) |  | 

### Return type

[**CompleteConnect200Response**](CompleteConnect200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ConnectBlueskyCredentials

> CompleteConnect200Response ConnectBlueskyCredentials(ctx).ConnectBlueskyCredentialsRequest(connectBlueskyCredentialsRequest).Execute()

Connect Bluesky credentials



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
	connectBlueskyCredentialsRequest := *openapiclient.NewConnectBlueskyCredentialsRequest("ProfileId_example", "Identifier_example", "AppPassword_example") // ConnectBlueskyCredentialsRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ConnectAPI.ConnectBlueskyCredentials(context.Background()).ConnectBlueskyCredentialsRequest(connectBlueskyCredentialsRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ConnectAPI.ConnectBlueskyCredentials``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ConnectBlueskyCredentials`: CompleteConnect200Response
	fmt.Fprintf(os.Stdout, "Response from `ConnectAPI.ConnectBlueskyCredentials`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiConnectBlueskyCredentialsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **connectBlueskyCredentialsRequest** | [**ConnectBlueskyCredentialsRequest**](ConnectBlueskyCredentialsRequest.md) |  | 

### Return type

[**CompleteConnect200Response**](CompleteConnect200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ConnectTelegramCredentials

> CompleteConnect200Response ConnectTelegramCredentials(ctx).ConnectTelegramCredentialsRequest(connectTelegramCredentialsRequest).Execute()

Connect Telegram credentials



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
	connectTelegramCredentialsRequest := *openapiclient.NewConnectTelegramCredentialsRequest("ProfileId_example", "BotToken_example") // ConnectTelegramCredentialsRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ConnectAPI.ConnectTelegramCredentials(context.Background()).ConnectTelegramCredentialsRequest(connectTelegramCredentialsRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ConnectAPI.ConnectTelegramCredentials``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ConnectTelegramCredentials`: CompleteConnect200Response
	fmt.Fprintf(os.Stdout, "Response from `ConnectAPI.ConnectTelegramCredentials`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiConnectTelegramCredentialsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **connectTelegramCredentialsRequest** | [**ConnectTelegramCredentialsRequest**](ConnectTelegramCredentialsRequest.md) |  | 

### Return type

[**CompleteConnect200Response**](CompleteConnect200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListConnectProviders

> ListConnectProviders200Response ListConnectProviders(ctx).Execute()

List connect providers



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

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ConnectAPI.ListConnectProviders(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ConnectAPI.ListConnectProviders``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListConnectProviders`: ListConnectProviders200Response
	fmt.Fprintf(os.Stdout, "Response from `ConnectAPI.ListConnectProviders`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListConnectProvidersRequest struct via the builder pattern


### Return type

[**ListConnectProviders200Response**](ListConnectProviders200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListFacebookPages

> ListFacebookPages200Response ListFacebookPages(ctx).AccountId(accountId).Execute()

List Facebook Pages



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
	accountId := "accountId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ConnectAPI.ListFacebookPages(context.Background()).AccountId(accountId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ConnectAPI.ListFacebookPages``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListFacebookPages`: ListFacebookPages200Response
	fmt.Fprintf(os.Stdout, "Response from `ConnectAPI.ListFacebookPages`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListFacebookPagesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **accountId** | **string** |  | 

### Return type

[**ListFacebookPages200Response**](ListFacebookPages200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListGoogleBusinessConnectLocations

> ListGoogleBusinessConnectLocations200Response ListGoogleBusinessConnectLocations(ctx).AccountId(accountId).PageSize(pageSize).PageToken(pageToken).Search(search).Filter(filter).Execute()

List Google Business connect locations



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
	accountId := "accountId_example" // string | 
	pageSize := int32(56) // int32 |  (optional)
	pageToken := "pageToken_example" // string |  (optional)
	search := "search_example" // string |  (optional)
	filter := "filter_example" // string |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ConnectAPI.ListGoogleBusinessConnectLocations(context.Background()).AccountId(accountId).PageSize(pageSize).PageToken(pageToken).Search(search).Filter(filter).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ConnectAPI.ListGoogleBusinessConnectLocations``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListGoogleBusinessConnectLocations`: ListGoogleBusinessConnectLocations200Response
	fmt.Fprintf(os.Stdout, "Response from `ConnectAPI.ListGoogleBusinessConnectLocations`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListGoogleBusinessConnectLocationsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **accountId** | **string** |  | 
 **pageSize** | **int32** |  | 
 **pageToken** | **string** |  | 
 **search** | **string** |  | 
 **filter** | **string** |  | 

### Return type

[**ListGoogleBusinessConnectLocations200Response**](ListGoogleBusinessConnectLocations200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListInstagramAccounts

> ListInstagramAccounts200Response ListInstagramAccounts(ctx).AccountId(accountId).Execute()

List Instagram accounts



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
	accountId := "accountId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ConnectAPI.ListInstagramAccounts(context.Background()).AccountId(accountId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ConnectAPI.ListInstagramAccounts``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListInstagramAccounts`: ListInstagramAccounts200Response
	fmt.Fprintf(os.Stdout, "Response from `ConnectAPI.ListInstagramAccounts`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListInstagramAccountsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **accountId** | **string** |  | 

### Return type

[**ListInstagramAccounts200Response**](ListInstagramAccounts200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListLinkedInOrganizations

> ListLinkedInOrganizations200Response ListLinkedInOrganizations(ctx).AccountId(accountId).Execute()

List LinkedIn organizations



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
	accountId := "accountId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ConnectAPI.ListLinkedInOrganizations(context.Background()).AccountId(accountId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ConnectAPI.ListLinkedInOrganizations``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListLinkedInOrganizations`: ListLinkedInOrganizations200Response
	fmt.Fprintf(os.Stdout, "Response from `ConnectAPI.ListLinkedInOrganizations`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListLinkedInOrganizationsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **accountId** | **string** |  | 

### Return type

[**ListLinkedInOrganizations200Response**](ListLinkedInOrganizations200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListPinterestBoards

> ListPinterestBoards200Response ListPinterestBoards(ctx).AccountId(accountId).Execute()

List Pinterest boards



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
	accountId := "accountId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ConnectAPI.ListPinterestBoards(context.Background()).AccountId(accountId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ConnectAPI.ListPinterestBoards``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListPinterestBoards`: ListPinterestBoards200Response
	fmt.Fprintf(os.Stdout, "Response from `ConnectAPI.ListPinterestBoards`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListPinterestBoardsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **accountId** | **string** |  | 

### Return type

[**ListPinterestBoards200Response**](ListPinterestBoards200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListRedditFlairs

> ListRedditFlairs200Response ListRedditFlairs(ctx).AccountId(accountId).Subreddit(subreddit).Execute()

List Reddit flairs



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
	accountId := "accountId_example" // string | 
	subreddit := "subreddit_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ConnectAPI.ListRedditFlairs(context.Background()).AccountId(accountId).Subreddit(subreddit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ConnectAPI.ListRedditFlairs``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListRedditFlairs`: ListRedditFlairs200Response
	fmt.Fprintf(os.Stdout, "Response from `ConnectAPI.ListRedditFlairs`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListRedditFlairsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **accountId** | **string** |  | 
 **subreddit** | **string** |  | 

### Return type

[**ListRedditFlairs200Response**](ListRedditFlairs200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListRedditSubreddits

> ListRedditSubreddits200Response ListRedditSubreddits(ctx).AccountId(accountId).Execute()

List Reddit subreddits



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
	accountId := "accountId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ConnectAPI.ListRedditSubreddits(context.Background()).AccountId(accountId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ConnectAPI.ListRedditSubreddits``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListRedditSubreddits`: ListRedditSubreddits200Response
	fmt.Fprintf(os.Stdout, "Response from `ConnectAPI.ListRedditSubreddits`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListRedditSubredditsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **accountId** | **string** |  | 

### Return type

[**ListRedditSubreddits200Response**](ListRedditSubreddits200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListYouTubeChannels

> ListYouTubeChannels200Response ListYouTubeChannels(ctx).AccountId(accountId).Execute()

List YouTube channels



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
	accountId := "accountId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ConnectAPI.ListYouTubeChannels(context.Background()).AccountId(accountId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ConnectAPI.ListYouTubeChannels``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListYouTubeChannels`: ListYouTubeChannels200Response
	fmt.Fprintf(os.Stdout, "Response from `ConnectAPI.ListYouTubeChannels`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListYouTubeChannelsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **accountId** | **string** |  | 

### Return type

[**ListYouTubeChannels200Response**](ListYouTubeChannels200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListYouTubePlaylists

> ListYouTubePlaylists200Response ListYouTubePlaylists(ctx).AccountId(accountId).Execute()

List YouTube playlists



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
	accountId := "accountId_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ConnectAPI.ListYouTubePlaylists(context.Background()).AccountId(accountId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ConnectAPI.ListYouTubePlaylists``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListYouTubePlaylists`: ListYouTubePlaylists200Response
	fmt.Fprintf(os.Stdout, "Response from `ConnectAPI.ListYouTubePlaylists`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListYouTubePlaylistsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **accountId** | **string** |  | 

### Return type

[**ListYouTubePlaylists200Response**](ListYouTubePlaylists200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SelectFacebookPage

> CompleteConnect200Response SelectFacebookPage(ctx).SelectFacebookPageRequest(selectFacebookPageRequest).Execute()

Select Facebook Page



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
	selectFacebookPageRequest := *openapiclient.NewSelectFacebookPageRequest("AccountId_example", "PageId_example") // SelectFacebookPageRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ConnectAPI.SelectFacebookPage(context.Background()).SelectFacebookPageRequest(selectFacebookPageRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ConnectAPI.SelectFacebookPage``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SelectFacebookPage`: CompleteConnect200Response
	fmt.Fprintf(os.Stdout, "Response from `ConnectAPI.SelectFacebookPage`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiSelectFacebookPageRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **selectFacebookPageRequest** | [**SelectFacebookPageRequest**](SelectFacebookPageRequest.md) |  | 

### Return type

[**CompleteConnect200Response**](CompleteConnect200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SelectGoogleBusinessLocation

> CompleteConnect200Response SelectGoogleBusinessLocation(ctx).SelectGoogleBusinessLocationRequest(selectGoogleBusinessLocationRequest).Execute()

Select Google Business location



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
	selectGoogleBusinessLocationRequest := *openapiclient.NewSelectGoogleBusinessLocationRequest("AccountId_example", "LocationId_example") // SelectGoogleBusinessLocationRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ConnectAPI.SelectGoogleBusinessLocation(context.Background()).SelectGoogleBusinessLocationRequest(selectGoogleBusinessLocationRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ConnectAPI.SelectGoogleBusinessLocation``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SelectGoogleBusinessLocation`: CompleteConnect200Response
	fmt.Fprintf(os.Stdout, "Response from `ConnectAPI.SelectGoogleBusinessLocation`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiSelectGoogleBusinessLocationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **selectGoogleBusinessLocationRequest** | [**SelectGoogleBusinessLocationRequest**](SelectGoogleBusinessLocationRequest.md) |  | 

### Return type

[**CompleteConnect200Response**](CompleteConnect200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SelectInstagramAccount

> CompleteConnect200Response SelectInstagramAccount(ctx).SelectInstagramAccountRequest(selectInstagramAccountRequest).Execute()

Select Instagram account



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
	selectInstagramAccountRequest := *openapiclient.NewSelectInstagramAccountRequest("AccountId_example", "InstagramAccountId_example") // SelectInstagramAccountRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ConnectAPI.SelectInstagramAccount(context.Background()).SelectInstagramAccountRequest(selectInstagramAccountRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ConnectAPI.SelectInstagramAccount``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SelectInstagramAccount`: CompleteConnect200Response
	fmt.Fprintf(os.Stdout, "Response from `ConnectAPI.SelectInstagramAccount`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiSelectInstagramAccountRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **selectInstagramAccountRequest** | [**SelectInstagramAccountRequest**](SelectInstagramAccountRequest.md) |  | 

### Return type

[**CompleteConnect200Response**](CompleteConnect200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SelectLinkedInOrganization

> CompleteConnect200Response SelectLinkedInOrganization(ctx).SelectLinkedInOrganizationRequest(selectLinkedInOrganizationRequest).Execute()

Select LinkedIn organization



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
	selectLinkedInOrganizationRequest := *openapiclient.NewSelectLinkedInOrganizationRequest("AccountId_example", "ProfileId_example", "OrganizationUrn_example") // SelectLinkedInOrganizationRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ConnectAPI.SelectLinkedInOrganization(context.Background()).SelectLinkedInOrganizationRequest(selectLinkedInOrganizationRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ConnectAPI.SelectLinkedInOrganization``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SelectLinkedInOrganization`: CompleteConnect200Response
	fmt.Fprintf(os.Stdout, "Response from `ConnectAPI.SelectLinkedInOrganization`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiSelectLinkedInOrganizationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **selectLinkedInOrganizationRequest** | [**SelectLinkedInOrganizationRequest**](SelectLinkedInOrganizationRequest.md) |  | 

### Return type

[**CompleteConnect200Response**](CompleteConnect200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SelectPinterestBoard

> CompleteConnect200Response SelectPinterestBoard(ctx).SelectPinterestBoardRequest(selectPinterestBoardRequest).Execute()

Select Pinterest board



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
	selectPinterestBoardRequest := *openapiclient.NewSelectPinterestBoardRequest("AccountId_example", "ProfileId_example", "BoardId_example") // SelectPinterestBoardRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ConnectAPI.SelectPinterestBoard(context.Background()).SelectPinterestBoardRequest(selectPinterestBoardRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ConnectAPI.SelectPinterestBoard``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SelectPinterestBoard`: CompleteConnect200Response
	fmt.Fprintf(os.Stdout, "Response from `ConnectAPI.SelectPinterestBoard`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiSelectPinterestBoardRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **selectPinterestBoardRequest** | [**SelectPinterestBoardRequest**](SelectPinterestBoardRequest.md) |  | 

### Return type

[**CompleteConnect200Response**](CompleteConnect200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SelectYouTubeChannel

> CompleteConnect200Response SelectYouTubeChannel(ctx).SelectYouTubeChannelRequest(selectYouTubeChannelRequest).Execute()

Select YouTube channel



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
	selectYouTubeChannelRequest := *openapiclient.NewSelectYouTubeChannelRequest("AccountId_example", "ChannelId_example") // SelectYouTubeChannelRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ConnectAPI.SelectYouTubeChannel(context.Background()).SelectYouTubeChannelRequest(selectYouTubeChannelRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ConnectAPI.SelectYouTubeChannel``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SelectYouTubeChannel`: CompleteConnect200Response
	fmt.Fprintf(os.Stdout, "Response from `ConnectAPI.SelectYouTubeChannel`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiSelectYouTubeChannelRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **selectYouTubeChannelRequest** | [**SelectYouTubeChannelRequest**](SelectYouTubeChannelRequest.md) |  | 

### Return type

[**CompleteConnect200Response**](CompleteConnect200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

