# GetAccount200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Ok** | **bool** |  | 
**Data** | [**ListAccounts200ResponseAnyOfDataAccountsInner**](ListAccounts200ResponseAnyOfDataAccountsInner.md) |  | 
**Error** | [**ListProfiles401ResponseError**](ListProfiles401ResponseError.md) |  | 

## Methods

### NewGetAccount200Response

`func NewGetAccount200Response(ok bool, data ListAccounts200ResponseAnyOfDataAccountsInner, error_ ListProfiles401ResponseError, ) *GetAccount200Response`

NewGetAccount200Response instantiates a new GetAccount200Response object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetAccount200ResponseWithDefaults

`func NewGetAccount200ResponseWithDefaults() *GetAccount200Response`

NewGetAccount200ResponseWithDefaults instantiates a new GetAccount200Response object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetOk

`func (o *GetAccount200Response) GetOk() bool`

GetOk returns the Ok field if non-nil, zero value otherwise.

### GetOkOk

`func (o *GetAccount200Response) GetOkOk() (*bool, bool)`

GetOkOk returns a tuple with the Ok field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOk

`func (o *GetAccount200Response) SetOk(v bool)`

SetOk sets Ok field to given value.


### GetData

`func (o *GetAccount200Response) GetData() ListAccounts200ResponseAnyOfDataAccountsInner`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *GetAccount200Response) GetDataOk() (*ListAccounts200ResponseAnyOfDataAccountsInner, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *GetAccount200Response) SetData(v ListAccounts200ResponseAnyOfDataAccountsInner)`

SetData sets Data field to given value.


### GetError

`func (o *GetAccount200Response) GetError() ListProfiles401ResponseError`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *GetAccount200Response) GetErrorOk() (*ListProfiles401ResponseError, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *GetAccount200Response) SetError(v ListProfiles401ResponseError)`

SetError sets Error field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


