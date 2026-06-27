# CompleteTokenConnectRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ProfileId** | **NullableString** |  | 
**Platform** | **string** |  | 
**OauthToken** | **string** |  | 
**OauthTokenSecret** | **string** |  | 
**ProviderAccountId** | Pointer to **string** |  | [optional] 
**DisplayName** | Pointer to **string** |  | [optional] 

## Methods

### NewCompleteTokenConnectRequest

`func NewCompleteTokenConnectRequest(profileId NullableString, platform string, oauthToken string, oauthTokenSecret string, ) *CompleteTokenConnectRequest`

NewCompleteTokenConnectRequest instantiates a new CompleteTokenConnectRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCompleteTokenConnectRequestWithDefaults

`func NewCompleteTokenConnectRequestWithDefaults() *CompleteTokenConnectRequest`

NewCompleteTokenConnectRequestWithDefaults instantiates a new CompleteTokenConnectRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetProfileId

`func (o *CompleteTokenConnectRequest) GetProfileId() string`

GetProfileId returns the ProfileId field if non-nil, zero value otherwise.

### GetProfileIdOk

`func (o *CompleteTokenConnectRequest) GetProfileIdOk() (*string, bool)`

GetProfileIdOk returns a tuple with the ProfileId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProfileId

`func (o *CompleteTokenConnectRequest) SetProfileId(v string)`

SetProfileId sets ProfileId field to given value.


### SetProfileIdNil

`func (o *CompleteTokenConnectRequest) SetProfileIdNil(b bool)`

 SetProfileIdNil sets the value for ProfileId to be an explicit nil

### UnsetProfileId
`func (o *CompleteTokenConnectRequest) UnsetProfileId()`

UnsetProfileId ensures that no value is present for ProfileId, not even an explicit nil
### GetPlatform

`func (o *CompleteTokenConnectRequest) GetPlatform() string`

GetPlatform returns the Platform field if non-nil, zero value otherwise.

### GetPlatformOk

`func (o *CompleteTokenConnectRequest) GetPlatformOk() (*string, bool)`

GetPlatformOk returns a tuple with the Platform field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlatform

`func (o *CompleteTokenConnectRequest) SetPlatform(v string)`

SetPlatform sets Platform field to given value.


### GetOauthToken

`func (o *CompleteTokenConnectRequest) GetOauthToken() string`

GetOauthToken returns the OauthToken field if non-nil, zero value otherwise.

### GetOauthTokenOk

`func (o *CompleteTokenConnectRequest) GetOauthTokenOk() (*string, bool)`

GetOauthTokenOk returns a tuple with the OauthToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOauthToken

`func (o *CompleteTokenConnectRequest) SetOauthToken(v string)`

SetOauthToken sets OauthToken field to given value.


### GetOauthTokenSecret

`func (o *CompleteTokenConnectRequest) GetOauthTokenSecret() string`

GetOauthTokenSecret returns the OauthTokenSecret field if non-nil, zero value otherwise.

### GetOauthTokenSecretOk

`func (o *CompleteTokenConnectRequest) GetOauthTokenSecretOk() (*string, bool)`

GetOauthTokenSecretOk returns a tuple with the OauthTokenSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOauthTokenSecret

`func (o *CompleteTokenConnectRequest) SetOauthTokenSecret(v string)`

SetOauthTokenSecret sets OauthTokenSecret field to given value.


### GetProviderAccountId

`func (o *CompleteTokenConnectRequest) GetProviderAccountId() string`

GetProviderAccountId returns the ProviderAccountId field if non-nil, zero value otherwise.

### GetProviderAccountIdOk

`func (o *CompleteTokenConnectRequest) GetProviderAccountIdOk() (*string, bool)`

GetProviderAccountIdOk returns a tuple with the ProviderAccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProviderAccountId

`func (o *CompleteTokenConnectRequest) SetProviderAccountId(v string)`

SetProviderAccountId sets ProviderAccountId field to given value.

### HasProviderAccountId

`func (o *CompleteTokenConnectRequest) HasProviderAccountId() bool`

HasProviderAccountId returns a boolean if a field has been set.

### GetDisplayName

`func (o *CompleteTokenConnectRequest) GetDisplayName() string`

GetDisplayName returns the DisplayName field if non-nil, zero value otherwise.

### GetDisplayNameOk

`func (o *CompleteTokenConnectRequest) GetDisplayNameOk() (*string, bool)`

GetDisplayNameOk returns a tuple with the DisplayName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplayName

`func (o *CompleteTokenConnectRequest) SetDisplayName(v string)`

SetDisplayName sets DisplayName field to given value.

### HasDisplayName

`func (o *CompleteTokenConnectRequest) HasDisplayName() bool`

HasDisplayName returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


