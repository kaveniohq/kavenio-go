# BeginConnectRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ProfileId** | **NullableString** |  | 
**Platform** | **string** |  | 
**CallbackUrl** | Pointer to **string** |  | [optional] 
**ReturnTo** | Pointer to **string** |  | [optional] 
**MastodonInstance** | Pointer to **string** |  | [optional] 

## Methods

### NewBeginConnectRequest

`func NewBeginConnectRequest(profileId NullableString, platform string, ) *BeginConnectRequest`

NewBeginConnectRequest instantiates a new BeginConnectRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBeginConnectRequestWithDefaults

`func NewBeginConnectRequestWithDefaults() *BeginConnectRequest`

NewBeginConnectRequestWithDefaults instantiates a new BeginConnectRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetProfileId

`func (o *BeginConnectRequest) GetProfileId() string`

GetProfileId returns the ProfileId field if non-nil, zero value otherwise.

### GetProfileIdOk

`func (o *BeginConnectRequest) GetProfileIdOk() (*string, bool)`

GetProfileIdOk returns a tuple with the ProfileId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProfileId

`func (o *BeginConnectRequest) SetProfileId(v string)`

SetProfileId sets ProfileId field to given value.


### SetProfileIdNil

`func (o *BeginConnectRequest) SetProfileIdNil(b bool)`

 SetProfileIdNil sets the value for ProfileId to be an explicit nil

### UnsetProfileId
`func (o *BeginConnectRequest) UnsetProfileId()`

UnsetProfileId ensures that no value is present for ProfileId, not even an explicit nil
### GetPlatform

`func (o *BeginConnectRequest) GetPlatform() string`

GetPlatform returns the Platform field if non-nil, zero value otherwise.

### GetPlatformOk

`func (o *BeginConnectRequest) GetPlatformOk() (*string, bool)`

GetPlatformOk returns a tuple with the Platform field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlatform

`func (o *BeginConnectRequest) SetPlatform(v string)`

SetPlatform sets Platform field to given value.


### GetCallbackUrl

`func (o *BeginConnectRequest) GetCallbackUrl() string`

GetCallbackUrl returns the CallbackUrl field if non-nil, zero value otherwise.

### GetCallbackUrlOk

`func (o *BeginConnectRequest) GetCallbackUrlOk() (*string, bool)`

GetCallbackUrlOk returns a tuple with the CallbackUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCallbackUrl

`func (o *BeginConnectRequest) SetCallbackUrl(v string)`

SetCallbackUrl sets CallbackUrl field to given value.

### HasCallbackUrl

`func (o *BeginConnectRequest) HasCallbackUrl() bool`

HasCallbackUrl returns a boolean if a field has been set.

### GetReturnTo

`func (o *BeginConnectRequest) GetReturnTo() string`

GetReturnTo returns the ReturnTo field if non-nil, zero value otherwise.

### GetReturnToOk

`func (o *BeginConnectRequest) GetReturnToOk() (*string, bool)`

GetReturnToOk returns a tuple with the ReturnTo field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReturnTo

`func (o *BeginConnectRequest) SetReturnTo(v string)`

SetReturnTo sets ReturnTo field to given value.

### HasReturnTo

`func (o *BeginConnectRequest) HasReturnTo() bool`

HasReturnTo returns a boolean if a field has been set.

### GetMastodonInstance

`func (o *BeginConnectRequest) GetMastodonInstance() string`

GetMastodonInstance returns the MastodonInstance field if non-nil, zero value otherwise.

### GetMastodonInstanceOk

`func (o *BeginConnectRequest) GetMastodonInstanceOk() (*string, bool)`

GetMastodonInstanceOk returns a tuple with the MastodonInstance field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMastodonInstance

`func (o *BeginConnectRequest) SetMastodonInstance(v string)`

SetMastodonInstance sets MastodonInstance field to given value.

### HasMastodonInstance

`func (o *BeginConnectRequest) HasMastodonInstance() bool`

HasMastodonInstance returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


