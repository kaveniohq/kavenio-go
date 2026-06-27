# ListRedditFlairs200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Ok** | **bool** |  | 
**Data** | [**ListRedditFlairs200ResponseAnyOfData**](ListRedditFlairs200ResponseAnyOfData.md) |  | 
**Error** | [**ListProfiles401ResponseError**](ListProfiles401ResponseError.md) |  | 

## Methods

### NewListRedditFlairs200Response

`func NewListRedditFlairs200Response(ok bool, data ListRedditFlairs200ResponseAnyOfData, error_ ListProfiles401ResponseError, ) *ListRedditFlairs200Response`

NewListRedditFlairs200Response instantiates a new ListRedditFlairs200Response object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListRedditFlairs200ResponseWithDefaults

`func NewListRedditFlairs200ResponseWithDefaults() *ListRedditFlairs200Response`

NewListRedditFlairs200ResponseWithDefaults instantiates a new ListRedditFlairs200Response object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetOk

`func (o *ListRedditFlairs200Response) GetOk() bool`

GetOk returns the Ok field if non-nil, zero value otherwise.

### GetOkOk

`func (o *ListRedditFlairs200Response) GetOkOk() (*bool, bool)`

GetOkOk returns a tuple with the Ok field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOk

`func (o *ListRedditFlairs200Response) SetOk(v bool)`

SetOk sets Ok field to given value.


### GetData

`func (o *ListRedditFlairs200Response) GetData() ListRedditFlairs200ResponseAnyOfData`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *ListRedditFlairs200Response) GetDataOk() (*ListRedditFlairs200ResponseAnyOfData, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *ListRedditFlairs200Response) SetData(v ListRedditFlairs200ResponseAnyOfData)`

SetData sets Data field to given value.


### GetError

`func (o *ListRedditFlairs200Response) GetError() ListProfiles401ResponseError`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *ListRedditFlairs200Response) GetErrorOk() (*ListProfiles401ResponseError, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *ListRedditFlairs200Response) SetError(v ListProfiles401ResponseError)`

SetError sets Error field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


