# BulkUploadPosts201Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Ok** | **bool** |  | 
**Data** | [**BulkUploadPosts201ResponseAnyOfData**](BulkUploadPosts201ResponseAnyOfData.md) |  | 
**Error** | [**ListProfiles401ResponseError**](ListProfiles401ResponseError.md) |  | 

## Methods

### NewBulkUploadPosts201Response

`func NewBulkUploadPosts201Response(ok bool, data BulkUploadPosts201ResponseAnyOfData, error_ ListProfiles401ResponseError, ) *BulkUploadPosts201Response`

NewBulkUploadPosts201Response instantiates a new BulkUploadPosts201Response object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBulkUploadPosts201ResponseWithDefaults

`func NewBulkUploadPosts201ResponseWithDefaults() *BulkUploadPosts201Response`

NewBulkUploadPosts201ResponseWithDefaults instantiates a new BulkUploadPosts201Response object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetOk

`func (o *BulkUploadPosts201Response) GetOk() bool`

GetOk returns the Ok field if non-nil, zero value otherwise.

### GetOkOk

`func (o *BulkUploadPosts201Response) GetOkOk() (*bool, bool)`

GetOkOk returns a tuple with the Ok field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOk

`func (o *BulkUploadPosts201Response) SetOk(v bool)`

SetOk sets Ok field to given value.


### GetData

`func (o *BulkUploadPosts201Response) GetData() BulkUploadPosts201ResponseAnyOfData`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *BulkUploadPosts201Response) GetDataOk() (*BulkUploadPosts201ResponseAnyOfData, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *BulkUploadPosts201Response) SetData(v BulkUploadPosts201ResponseAnyOfData)`

SetData sets Data field to given value.


### GetError

`func (o *BulkUploadPosts201Response) GetError() ListProfiles401ResponseError`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *BulkUploadPosts201Response) GetErrorOk() (*ListProfiles401ResponseError, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *BulkUploadPosts201Response) SetError(v ListProfiles401ResponseError)`

SetError sets Error field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


