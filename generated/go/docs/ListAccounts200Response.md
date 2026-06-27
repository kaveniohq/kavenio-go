# ListAccounts200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Ok** | **bool** |  | 
**Data** | [**ListAccounts200ResponseAnyOfData**](ListAccounts200ResponseAnyOfData.md) |  | 
**Error** | [**ListProfiles401ResponseError**](ListProfiles401ResponseError.md) |  | 

## Methods

### NewListAccounts200Response

`func NewListAccounts200Response(ok bool, data ListAccounts200ResponseAnyOfData, error_ ListProfiles401ResponseError, ) *ListAccounts200Response`

NewListAccounts200Response instantiates a new ListAccounts200Response object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListAccounts200ResponseWithDefaults

`func NewListAccounts200ResponseWithDefaults() *ListAccounts200Response`

NewListAccounts200ResponseWithDefaults instantiates a new ListAccounts200Response object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetOk

`func (o *ListAccounts200Response) GetOk() bool`

GetOk returns the Ok field if non-nil, zero value otherwise.

### GetOkOk

`func (o *ListAccounts200Response) GetOkOk() (*bool, bool)`

GetOkOk returns a tuple with the Ok field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOk

`func (o *ListAccounts200Response) SetOk(v bool)`

SetOk sets Ok field to given value.


### GetData

`func (o *ListAccounts200Response) GetData() ListAccounts200ResponseAnyOfData`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *ListAccounts200Response) GetDataOk() (*ListAccounts200ResponseAnyOfData, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *ListAccounts200Response) SetData(v ListAccounts200ResponseAnyOfData)`

SetData sets Data field to given value.


### GetError

`func (o *ListAccounts200Response) GetError() ListProfiles401ResponseError`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *ListAccounts200Response) GetErrorOk() (*ListProfiles401ResponseError, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *ListAccounts200Response) SetError(v ListProfiles401ResponseError)`

SetError sets Error field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


