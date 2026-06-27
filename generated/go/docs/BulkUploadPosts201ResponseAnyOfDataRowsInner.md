# BulkUploadPosts201ResponseAnyOfDataRowsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RowNumber** | **int32** |  | 
**Status** | **string** |  | 
**Post** | Pointer to [**CreatePost201ResponseAnyOfData**](CreatePost201ResponseAnyOfData.md) |  | [optional] 
**Error** | Pointer to [**ListProfiles401ResponseError**](ListProfiles401ResponseError.md) |  | [optional] 
**Warnings** | [**[]BulkUploadPosts201ResponseAnyOfDataRowsInnerWarningsInner**](BulkUploadPosts201ResponseAnyOfDataRowsInnerWarningsInner.md) |  | 

## Methods

### NewBulkUploadPosts201ResponseAnyOfDataRowsInner

`func NewBulkUploadPosts201ResponseAnyOfDataRowsInner(rowNumber int32, status string, warnings []BulkUploadPosts201ResponseAnyOfDataRowsInnerWarningsInner, ) *BulkUploadPosts201ResponseAnyOfDataRowsInner`

NewBulkUploadPosts201ResponseAnyOfDataRowsInner instantiates a new BulkUploadPosts201ResponseAnyOfDataRowsInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBulkUploadPosts201ResponseAnyOfDataRowsInnerWithDefaults

`func NewBulkUploadPosts201ResponseAnyOfDataRowsInnerWithDefaults() *BulkUploadPosts201ResponseAnyOfDataRowsInner`

NewBulkUploadPosts201ResponseAnyOfDataRowsInnerWithDefaults instantiates a new BulkUploadPosts201ResponseAnyOfDataRowsInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRowNumber

`func (o *BulkUploadPosts201ResponseAnyOfDataRowsInner) GetRowNumber() int32`

GetRowNumber returns the RowNumber field if non-nil, zero value otherwise.

### GetRowNumberOk

`func (o *BulkUploadPosts201ResponseAnyOfDataRowsInner) GetRowNumberOk() (*int32, bool)`

GetRowNumberOk returns a tuple with the RowNumber field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRowNumber

`func (o *BulkUploadPosts201ResponseAnyOfDataRowsInner) SetRowNumber(v int32)`

SetRowNumber sets RowNumber field to given value.


### GetStatus

`func (o *BulkUploadPosts201ResponseAnyOfDataRowsInner) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *BulkUploadPosts201ResponseAnyOfDataRowsInner) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *BulkUploadPosts201ResponseAnyOfDataRowsInner) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetPost

`func (o *BulkUploadPosts201ResponseAnyOfDataRowsInner) GetPost() CreatePost201ResponseAnyOfData`

GetPost returns the Post field if non-nil, zero value otherwise.

### GetPostOk

`func (o *BulkUploadPosts201ResponseAnyOfDataRowsInner) GetPostOk() (*CreatePost201ResponseAnyOfData, bool)`

GetPostOk returns a tuple with the Post field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPost

`func (o *BulkUploadPosts201ResponseAnyOfDataRowsInner) SetPost(v CreatePost201ResponseAnyOfData)`

SetPost sets Post field to given value.

### HasPost

`func (o *BulkUploadPosts201ResponseAnyOfDataRowsInner) HasPost() bool`

HasPost returns a boolean if a field has been set.

### GetError

`func (o *BulkUploadPosts201ResponseAnyOfDataRowsInner) GetError() ListProfiles401ResponseError`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *BulkUploadPosts201ResponseAnyOfDataRowsInner) GetErrorOk() (*ListProfiles401ResponseError, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *BulkUploadPosts201ResponseAnyOfDataRowsInner) SetError(v ListProfiles401ResponseError)`

SetError sets Error field to given value.

### HasError

`func (o *BulkUploadPosts201ResponseAnyOfDataRowsInner) HasError() bool`

HasError returns a boolean if a field has been set.

### GetWarnings

`func (o *BulkUploadPosts201ResponseAnyOfDataRowsInner) GetWarnings() []BulkUploadPosts201ResponseAnyOfDataRowsInnerWarningsInner`

GetWarnings returns the Warnings field if non-nil, zero value otherwise.

### GetWarningsOk

`func (o *BulkUploadPosts201ResponseAnyOfDataRowsInner) GetWarningsOk() (*[]BulkUploadPosts201ResponseAnyOfDataRowsInnerWarningsInner, bool)`

GetWarningsOk returns a tuple with the Warnings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWarnings

`func (o *BulkUploadPosts201ResponseAnyOfDataRowsInner) SetWarnings(v []BulkUploadPosts201ResponseAnyOfDataRowsInnerWarningsInner)`

SetWarnings sets Warnings field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


