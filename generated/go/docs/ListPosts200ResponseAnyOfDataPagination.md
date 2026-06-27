# ListPosts200ResponseAnyOfDataPagination

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Page** | **int32** |  | 
**Limit** | **int32** |  | 
**Total** | **NullableInt32** |  | 
**HasMore** | **bool** |  | 

## Methods

### NewListPosts200ResponseAnyOfDataPagination

`func NewListPosts200ResponseAnyOfDataPagination(page int32, limit int32, total NullableInt32, hasMore bool, ) *ListPosts200ResponseAnyOfDataPagination`

NewListPosts200ResponseAnyOfDataPagination instantiates a new ListPosts200ResponseAnyOfDataPagination object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListPosts200ResponseAnyOfDataPaginationWithDefaults

`func NewListPosts200ResponseAnyOfDataPaginationWithDefaults() *ListPosts200ResponseAnyOfDataPagination`

NewListPosts200ResponseAnyOfDataPaginationWithDefaults instantiates a new ListPosts200ResponseAnyOfDataPagination object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPage

`func (o *ListPosts200ResponseAnyOfDataPagination) GetPage() int32`

GetPage returns the Page field if non-nil, zero value otherwise.

### GetPageOk

`func (o *ListPosts200ResponseAnyOfDataPagination) GetPageOk() (*int32, bool)`

GetPageOk returns a tuple with the Page field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPage

`func (o *ListPosts200ResponseAnyOfDataPagination) SetPage(v int32)`

SetPage sets Page field to given value.


### GetLimit

`func (o *ListPosts200ResponseAnyOfDataPagination) GetLimit() int32`

GetLimit returns the Limit field if non-nil, zero value otherwise.

### GetLimitOk

`func (o *ListPosts200ResponseAnyOfDataPagination) GetLimitOk() (*int32, bool)`

GetLimitOk returns a tuple with the Limit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLimit

`func (o *ListPosts200ResponseAnyOfDataPagination) SetLimit(v int32)`

SetLimit sets Limit field to given value.


### GetTotal

`func (o *ListPosts200ResponseAnyOfDataPagination) GetTotal() int32`

GetTotal returns the Total field if non-nil, zero value otherwise.

### GetTotalOk

`func (o *ListPosts200ResponseAnyOfDataPagination) GetTotalOk() (*int32, bool)`

GetTotalOk returns a tuple with the Total field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotal

`func (o *ListPosts200ResponseAnyOfDataPagination) SetTotal(v int32)`

SetTotal sets Total field to given value.


### SetTotalNil

`func (o *ListPosts200ResponseAnyOfDataPagination) SetTotalNil(b bool)`

 SetTotalNil sets the value for Total to be an explicit nil

### UnsetTotal
`func (o *ListPosts200ResponseAnyOfDataPagination) UnsetTotal()`

UnsetTotal ensures that no value is present for Total, not even an explicit nil
### GetHasMore

`func (o *ListPosts200ResponseAnyOfDataPagination) GetHasMore() bool`

GetHasMore returns the HasMore field if non-nil, zero value otherwise.

### GetHasMoreOk

`func (o *ListPosts200ResponseAnyOfDataPagination) GetHasMoreOk() (*bool, bool)`

GetHasMoreOk returns a tuple with the HasMore field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasMore

`func (o *ListPosts200ResponseAnyOfDataPagination) SetHasMore(v bool)`

SetHasMore sets HasMore field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


