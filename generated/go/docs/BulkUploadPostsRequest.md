# BulkUploadPostsRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Csv** | **string** |  | 
**Defaults** | Pointer to [**CreatePostRequest**](CreatePostRequest.md) |  | [optional] 

## Methods

### NewBulkUploadPostsRequest

`func NewBulkUploadPostsRequest(csv string, ) *BulkUploadPostsRequest`

NewBulkUploadPostsRequest instantiates a new BulkUploadPostsRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBulkUploadPostsRequestWithDefaults

`func NewBulkUploadPostsRequestWithDefaults() *BulkUploadPostsRequest`

NewBulkUploadPostsRequestWithDefaults instantiates a new BulkUploadPostsRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCsv

`func (o *BulkUploadPostsRequest) GetCsv() string`

GetCsv returns the Csv field if non-nil, zero value otherwise.

### GetCsvOk

`func (o *BulkUploadPostsRequest) GetCsvOk() (*string, bool)`

GetCsvOk returns a tuple with the Csv field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCsv

`func (o *BulkUploadPostsRequest) SetCsv(v string)`

SetCsv sets Csv field to given value.


### GetDefaults

`func (o *BulkUploadPostsRequest) GetDefaults() CreatePostRequest`

GetDefaults returns the Defaults field if non-nil, zero value otherwise.

### GetDefaultsOk

`func (o *BulkUploadPostsRequest) GetDefaultsOk() (*CreatePostRequest, bool)`

GetDefaultsOk returns a tuple with the Defaults field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefaults

`func (o *BulkUploadPostsRequest) SetDefaults(v CreatePostRequest)`

SetDefaults sets Defaults field to given value.

### HasDefaults

`func (o *BulkUploadPostsRequest) HasDefaults() bool`

HasDefaults returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


