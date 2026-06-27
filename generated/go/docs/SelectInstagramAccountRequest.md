# SelectInstagramAccountRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccountId** | **NullableString** |  | 
**ProfileId** | Pointer to **NullableString** |  | [optional] 
**InstagramAccountId** | **string** |  | 
**ConnectedFacebookPageId** | Pointer to **string** |  | [optional] 

## Methods

### NewSelectInstagramAccountRequest

`func NewSelectInstagramAccountRequest(accountId NullableString, instagramAccountId string, ) *SelectInstagramAccountRequest`

NewSelectInstagramAccountRequest instantiates a new SelectInstagramAccountRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSelectInstagramAccountRequestWithDefaults

`func NewSelectInstagramAccountRequestWithDefaults() *SelectInstagramAccountRequest`

NewSelectInstagramAccountRequestWithDefaults instantiates a new SelectInstagramAccountRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAccountId

`func (o *SelectInstagramAccountRequest) GetAccountId() string`

GetAccountId returns the AccountId field if non-nil, zero value otherwise.

### GetAccountIdOk

`func (o *SelectInstagramAccountRequest) GetAccountIdOk() (*string, bool)`

GetAccountIdOk returns a tuple with the AccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountId

`func (o *SelectInstagramAccountRequest) SetAccountId(v string)`

SetAccountId sets AccountId field to given value.


### SetAccountIdNil

`func (o *SelectInstagramAccountRequest) SetAccountIdNil(b bool)`

 SetAccountIdNil sets the value for AccountId to be an explicit nil

### UnsetAccountId
`func (o *SelectInstagramAccountRequest) UnsetAccountId()`

UnsetAccountId ensures that no value is present for AccountId, not even an explicit nil
### GetProfileId

`func (o *SelectInstagramAccountRequest) GetProfileId() string`

GetProfileId returns the ProfileId field if non-nil, zero value otherwise.

### GetProfileIdOk

`func (o *SelectInstagramAccountRequest) GetProfileIdOk() (*string, bool)`

GetProfileIdOk returns a tuple with the ProfileId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProfileId

`func (o *SelectInstagramAccountRequest) SetProfileId(v string)`

SetProfileId sets ProfileId field to given value.

### HasProfileId

`func (o *SelectInstagramAccountRequest) HasProfileId() bool`

HasProfileId returns a boolean if a field has been set.

### SetProfileIdNil

`func (o *SelectInstagramAccountRequest) SetProfileIdNil(b bool)`

 SetProfileIdNil sets the value for ProfileId to be an explicit nil

### UnsetProfileId
`func (o *SelectInstagramAccountRequest) UnsetProfileId()`

UnsetProfileId ensures that no value is present for ProfileId, not even an explicit nil
### GetInstagramAccountId

`func (o *SelectInstagramAccountRequest) GetInstagramAccountId() string`

GetInstagramAccountId returns the InstagramAccountId field if non-nil, zero value otherwise.

### GetInstagramAccountIdOk

`func (o *SelectInstagramAccountRequest) GetInstagramAccountIdOk() (*string, bool)`

GetInstagramAccountIdOk returns a tuple with the InstagramAccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInstagramAccountId

`func (o *SelectInstagramAccountRequest) SetInstagramAccountId(v string)`

SetInstagramAccountId sets InstagramAccountId field to given value.


### GetConnectedFacebookPageId

`func (o *SelectInstagramAccountRequest) GetConnectedFacebookPageId() string`

GetConnectedFacebookPageId returns the ConnectedFacebookPageId field if non-nil, zero value otherwise.

### GetConnectedFacebookPageIdOk

`func (o *SelectInstagramAccountRequest) GetConnectedFacebookPageIdOk() (*string, bool)`

GetConnectedFacebookPageIdOk returns a tuple with the ConnectedFacebookPageId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConnectedFacebookPageId

`func (o *SelectInstagramAccountRequest) SetConnectedFacebookPageId(v string)`

SetConnectedFacebookPageId sets ConnectedFacebookPageId field to given value.

### HasConnectedFacebookPageId

`func (o *SelectInstagramAccountRequest) HasConnectedFacebookPageId() bool`

HasConnectedFacebookPageId returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


