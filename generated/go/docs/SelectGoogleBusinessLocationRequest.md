# SelectGoogleBusinessLocationRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccountId** | **NullableString** |  | 
**ProfileId** | Pointer to **NullableString** |  | [optional] 
**LocationId** | **string** |  | 

## Methods

### NewSelectGoogleBusinessLocationRequest

`func NewSelectGoogleBusinessLocationRequest(accountId NullableString, locationId string, ) *SelectGoogleBusinessLocationRequest`

NewSelectGoogleBusinessLocationRequest instantiates a new SelectGoogleBusinessLocationRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSelectGoogleBusinessLocationRequestWithDefaults

`func NewSelectGoogleBusinessLocationRequestWithDefaults() *SelectGoogleBusinessLocationRequest`

NewSelectGoogleBusinessLocationRequestWithDefaults instantiates a new SelectGoogleBusinessLocationRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAccountId

`func (o *SelectGoogleBusinessLocationRequest) GetAccountId() string`

GetAccountId returns the AccountId field if non-nil, zero value otherwise.

### GetAccountIdOk

`func (o *SelectGoogleBusinessLocationRequest) GetAccountIdOk() (*string, bool)`

GetAccountIdOk returns a tuple with the AccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountId

`func (o *SelectGoogleBusinessLocationRequest) SetAccountId(v string)`

SetAccountId sets AccountId field to given value.


### SetAccountIdNil

`func (o *SelectGoogleBusinessLocationRequest) SetAccountIdNil(b bool)`

 SetAccountIdNil sets the value for AccountId to be an explicit nil

### UnsetAccountId
`func (o *SelectGoogleBusinessLocationRequest) UnsetAccountId()`

UnsetAccountId ensures that no value is present for AccountId, not even an explicit nil
### GetProfileId

`func (o *SelectGoogleBusinessLocationRequest) GetProfileId() string`

GetProfileId returns the ProfileId field if non-nil, zero value otherwise.

### GetProfileIdOk

`func (o *SelectGoogleBusinessLocationRequest) GetProfileIdOk() (*string, bool)`

GetProfileIdOk returns a tuple with the ProfileId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProfileId

`func (o *SelectGoogleBusinessLocationRequest) SetProfileId(v string)`

SetProfileId sets ProfileId field to given value.

### HasProfileId

`func (o *SelectGoogleBusinessLocationRequest) HasProfileId() bool`

HasProfileId returns a boolean if a field has been set.

### SetProfileIdNil

`func (o *SelectGoogleBusinessLocationRequest) SetProfileIdNil(b bool)`

 SetProfileIdNil sets the value for ProfileId to be an explicit nil

### UnsetProfileId
`func (o *SelectGoogleBusinessLocationRequest) UnsetProfileId()`

UnsetProfileId ensures that no value is present for ProfileId, not even an explicit nil
### GetLocationId

`func (o *SelectGoogleBusinessLocationRequest) GetLocationId() string`

GetLocationId returns the LocationId field if non-nil, zero value otherwise.

### GetLocationIdOk

`func (o *SelectGoogleBusinessLocationRequest) GetLocationIdOk() (*string, bool)`

GetLocationIdOk returns a tuple with the LocationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocationId

`func (o *SelectGoogleBusinessLocationRequest) SetLocationId(v string)`

SetLocationId sets LocationId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


