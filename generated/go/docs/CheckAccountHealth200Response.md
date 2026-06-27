# CheckAccountHealth200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Ok** | **bool** |  | 
**Data** | [**CheckAccountHealth200ResponseAnyOfData**](CheckAccountHealth200ResponseAnyOfData.md) |  | 
**Error** | [**ListProfiles401ResponseError**](ListProfiles401ResponseError.md) |  | 

## Methods

### NewCheckAccountHealth200Response

`func NewCheckAccountHealth200Response(ok bool, data CheckAccountHealth200ResponseAnyOfData, error_ ListProfiles401ResponseError, ) *CheckAccountHealth200Response`

NewCheckAccountHealth200Response instantiates a new CheckAccountHealth200Response object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCheckAccountHealth200ResponseWithDefaults

`func NewCheckAccountHealth200ResponseWithDefaults() *CheckAccountHealth200Response`

NewCheckAccountHealth200ResponseWithDefaults instantiates a new CheckAccountHealth200Response object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetOk

`func (o *CheckAccountHealth200Response) GetOk() bool`

GetOk returns the Ok field if non-nil, zero value otherwise.

### GetOkOk

`func (o *CheckAccountHealth200Response) GetOkOk() (*bool, bool)`

GetOkOk returns a tuple with the Ok field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOk

`func (o *CheckAccountHealth200Response) SetOk(v bool)`

SetOk sets Ok field to given value.


### GetData

`func (o *CheckAccountHealth200Response) GetData() CheckAccountHealth200ResponseAnyOfData`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *CheckAccountHealth200Response) GetDataOk() (*CheckAccountHealth200ResponseAnyOfData, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *CheckAccountHealth200Response) SetData(v CheckAccountHealth200ResponseAnyOfData)`

SetData sets Data field to given value.


### GetError

`func (o *CheckAccountHealth200Response) GetError() ListProfiles401ResponseError`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *CheckAccountHealth200Response) GetErrorOk() (*ListProfiles401ResponseError, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *CheckAccountHealth200Response) SetError(v ListProfiles401ResponseError)`

SetError sets Error field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


