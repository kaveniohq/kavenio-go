# ConnectBlueskyCredentialsRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ProfileId** | **NullableString** |  | 
**Identifier** | **string** |  | 
**AppPassword** | **string** |  | 
**PdsUrl** | Pointer to **string** |  | [optional] 

## Methods

### NewConnectBlueskyCredentialsRequest

`func NewConnectBlueskyCredentialsRequest(profileId NullableString, identifier string, appPassword string, ) *ConnectBlueskyCredentialsRequest`

NewConnectBlueskyCredentialsRequest instantiates a new ConnectBlueskyCredentialsRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewConnectBlueskyCredentialsRequestWithDefaults

`func NewConnectBlueskyCredentialsRequestWithDefaults() *ConnectBlueskyCredentialsRequest`

NewConnectBlueskyCredentialsRequestWithDefaults instantiates a new ConnectBlueskyCredentialsRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetProfileId

`func (o *ConnectBlueskyCredentialsRequest) GetProfileId() string`

GetProfileId returns the ProfileId field if non-nil, zero value otherwise.

### GetProfileIdOk

`func (o *ConnectBlueskyCredentialsRequest) GetProfileIdOk() (*string, bool)`

GetProfileIdOk returns a tuple with the ProfileId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProfileId

`func (o *ConnectBlueskyCredentialsRequest) SetProfileId(v string)`

SetProfileId sets ProfileId field to given value.


### SetProfileIdNil

`func (o *ConnectBlueskyCredentialsRequest) SetProfileIdNil(b bool)`

 SetProfileIdNil sets the value for ProfileId to be an explicit nil

### UnsetProfileId
`func (o *ConnectBlueskyCredentialsRequest) UnsetProfileId()`

UnsetProfileId ensures that no value is present for ProfileId, not even an explicit nil
### GetIdentifier

`func (o *ConnectBlueskyCredentialsRequest) GetIdentifier() string`

GetIdentifier returns the Identifier field if non-nil, zero value otherwise.

### GetIdentifierOk

`func (o *ConnectBlueskyCredentialsRequest) GetIdentifierOk() (*string, bool)`

GetIdentifierOk returns a tuple with the Identifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentifier

`func (o *ConnectBlueskyCredentialsRequest) SetIdentifier(v string)`

SetIdentifier sets Identifier field to given value.


### GetAppPassword

`func (o *ConnectBlueskyCredentialsRequest) GetAppPassword() string`

GetAppPassword returns the AppPassword field if non-nil, zero value otherwise.

### GetAppPasswordOk

`func (o *ConnectBlueskyCredentialsRequest) GetAppPasswordOk() (*string, bool)`

GetAppPasswordOk returns a tuple with the AppPassword field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAppPassword

`func (o *ConnectBlueskyCredentialsRequest) SetAppPassword(v string)`

SetAppPassword sets AppPassword field to given value.


### GetPdsUrl

`func (o *ConnectBlueskyCredentialsRequest) GetPdsUrl() string`

GetPdsUrl returns the PdsUrl field if non-nil, zero value otherwise.

### GetPdsUrlOk

`func (o *ConnectBlueskyCredentialsRequest) GetPdsUrlOk() (*string, bool)`

GetPdsUrlOk returns a tuple with the PdsUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPdsUrl

`func (o *ConnectBlueskyCredentialsRequest) SetPdsUrl(v string)`

SetPdsUrl sets PdsUrl field to given value.

### HasPdsUrl

`func (o *ConnectBlueskyCredentialsRequest) HasPdsUrl() bool`

HasPdsUrl returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


