# ListPosts200ResponseAnyOfData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Posts** | [**[]ListPosts200ResponseAnyOfDataPostsInner**](ListPosts200ResponseAnyOfDataPostsInner.md) |  | 
**Pagination** | [**ListPosts200ResponseAnyOfDataPagination**](ListPosts200ResponseAnyOfDataPagination.md) |  | 

## Methods

### NewListPosts200ResponseAnyOfData

`func NewListPosts200ResponseAnyOfData(posts []ListPosts200ResponseAnyOfDataPostsInner, pagination ListPosts200ResponseAnyOfDataPagination, ) *ListPosts200ResponseAnyOfData`

NewListPosts200ResponseAnyOfData instantiates a new ListPosts200ResponseAnyOfData object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListPosts200ResponseAnyOfDataWithDefaults

`func NewListPosts200ResponseAnyOfDataWithDefaults() *ListPosts200ResponseAnyOfData`

NewListPosts200ResponseAnyOfDataWithDefaults instantiates a new ListPosts200ResponseAnyOfData object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPosts

`func (o *ListPosts200ResponseAnyOfData) GetPosts() []ListPosts200ResponseAnyOfDataPostsInner`

GetPosts returns the Posts field if non-nil, zero value otherwise.

### GetPostsOk

`func (o *ListPosts200ResponseAnyOfData) GetPostsOk() (*[]ListPosts200ResponseAnyOfDataPostsInner, bool)`

GetPostsOk returns a tuple with the Posts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPosts

`func (o *ListPosts200ResponseAnyOfData) SetPosts(v []ListPosts200ResponseAnyOfDataPostsInner)`

SetPosts sets Posts field to given value.


### GetPagination

`func (o *ListPosts200ResponseAnyOfData) GetPagination() ListPosts200ResponseAnyOfDataPagination`

GetPagination returns the Pagination field if non-nil, zero value otherwise.

### GetPaginationOk

`func (o *ListPosts200ResponseAnyOfData) GetPaginationOk() (*ListPosts200ResponseAnyOfDataPagination, bool)`

GetPaginationOk returns a tuple with the Pagination field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPagination

`func (o *ListPosts200ResponseAnyOfData) SetPagination(v ListPosts200ResponseAnyOfDataPagination)`

SetPagination sets Pagination field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


