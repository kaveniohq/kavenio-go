# CompleteConnect200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Ok** | **bool** |  | 
**Data** | [**CompleteConnect200ResponseAnyOfData**](CompleteConnect200ResponseAnyOfData.md) |  | 
**Error** | [**ListProfiles401ResponseError**](ListProfiles401ResponseError.md) |  | 

## Methods

### NewCompleteConnect200Response

`func NewCompleteConnect200Response(ok bool, data CompleteConnect200ResponseAnyOfData, error_ ListProfiles401ResponseError, ) *CompleteConnect200Response`

NewCompleteConnect200Response instantiates a new CompleteConnect200Response object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCompleteConnect200ResponseWithDefaults

`func NewCompleteConnect200ResponseWithDefaults() *CompleteConnect200Response`

NewCompleteConnect200ResponseWithDefaults instantiates a new CompleteConnect200Response object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetOk

`func (o *CompleteConnect200Response) GetOk() bool`

GetOk returns the Ok field if non-nil, zero value otherwise.

### GetOkOk

`func (o *CompleteConnect200Response) GetOkOk() (*bool, bool)`

GetOkOk returns a tuple with the Ok field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOk

`func (o *CompleteConnect200Response) SetOk(v bool)`

SetOk sets Ok field to given value.


### GetData

`func (o *CompleteConnect200Response) GetData() CompleteConnect200ResponseAnyOfData`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *CompleteConnect200Response) GetDataOk() (*CompleteConnect200ResponseAnyOfData, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *CompleteConnect200Response) SetData(v CompleteConnect200ResponseAnyOfData)`

SetData sets Data field to given value.


### GetError

`func (o *CompleteConnect200Response) GetError() ListProfiles401ResponseError`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *CompleteConnect200Response) GetErrorOk() (*ListProfiles401ResponseError, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *CompleteConnect200Response) SetError(v ListProfiles401ResponseError)`

SetError sets Error field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


