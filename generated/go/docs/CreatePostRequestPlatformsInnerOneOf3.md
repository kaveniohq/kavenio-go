# CreatePostRequestPlatformsInnerOneOf3

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccountId** | Pointer to **NullableString** |  | [optional] 
**CustomContent** | Pointer to **string** |  | [optional] 
**CustomMedia** | Pointer to [**[]CreatePostRequestMediaItemsInner**](CreatePostRequestMediaItemsInner.md) |  | [optional] 
**ScheduledFor** | Pointer to **NullableTime** |  | [optional] 
**Platform** | **string** |  | 
**PlatformSpecificData** | Pointer to [**CreatePostRequestPlatformsInnerOneOf3PlatformSpecificData**](CreatePostRequestPlatformsInnerOneOf3PlatformSpecificData.md) |  | [optional] 

## Methods

### NewCreatePostRequestPlatformsInnerOneOf3

`func NewCreatePostRequestPlatformsInnerOneOf3(platform string, ) *CreatePostRequestPlatformsInnerOneOf3`

NewCreatePostRequestPlatformsInnerOneOf3 instantiates a new CreatePostRequestPlatformsInnerOneOf3 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreatePostRequestPlatformsInnerOneOf3WithDefaults

`func NewCreatePostRequestPlatformsInnerOneOf3WithDefaults() *CreatePostRequestPlatformsInnerOneOf3`

NewCreatePostRequestPlatformsInnerOneOf3WithDefaults instantiates a new CreatePostRequestPlatformsInnerOneOf3 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAccountId

`func (o *CreatePostRequestPlatformsInnerOneOf3) GetAccountId() string`

GetAccountId returns the AccountId field if non-nil, zero value otherwise.

### GetAccountIdOk

`func (o *CreatePostRequestPlatformsInnerOneOf3) GetAccountIdOk() (*string, bool)`

GetAccountIdOk returns a tuple with the AccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountId

`func (o *CreatePostRequestPlatformsInnerOneOf3) SetAccountId(v string)`

SetAccountId sets AccountId field to given value.

### HasAccountId

`func (o *CreatePostRequestPlatformsInnerOneOf3) HasAccountId() bool`

HasAccountId returns a boolean if a field has been set.

### SetAccountIdNil

`func (o *CreatePostRequestPlatformsInnerOneOf3) SetAccountIdNil(b bool)`

 SetAccountIdNil sets the value for AccountId to be an explicit nil

### UnsetAccountId
`func (o *CreatePostRequestPlatformsInnerOneOf3) UnsetAccountId()`

UnsetAccountId ensures that no value is present for AccountId, not even an explicit nil
### GetCustomContent

`func (o *CreatePostRequestPlatformsInnerOneOf3) GetCustomContent() string`

GetCustomContent returns the CustomContent field if non-nil, zero value otherwise.

### GetCustomContentOk

`func (o *CreatePostRequestPlatformsInnerOneOf3) GetCustomContentOk() (*string, bool)`

GetCustomContentOk returns a tuple with the CustomContent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomContent

`func (o *CreatePostRequestPlatformsInnerOneOf3) SetCustomContent(v string)`

SetCustomContent sets CustomContent field to given value.

### HasCustomContent

`func (o *CreatePostRequestPlatformsInnerOneOf3) HasCustomContent() bool`

HasCustomContent returns a boolean if a field has been set.

### GetCustomMedia

`func (o *CreatePostRequestPlatformsInnerOneOf3) GetCustomMedia() []CreatePostRequestMediaItemsInner`

GetCustomMedia returns the CustomMedia field if non-nil, zero value otherwise.

### GetCustomMediaOk

`func (o *CreatePostRequestPlatformsInnerOneOf3) GetCustomMediaOk() (*[]CreatePostRequestMediaItemsInner, bool)`

GetCustomMediaOk returns a tuple with the CustomMedia field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomMedia

`func (o *CreatePostRequestPlatformsInnerOneOf3) SetCustomMedia(v []CreatePostRequestMediaItemsInner)`

SetCustomMedia sets CustomMedia field to given value.

### HasCustomMedia

`func (o *CreatePostRequestPlatformsInnerOneOf3) HasCustomMedia() bool`

HasCustomMedia returns a boolean if a field has been set.

### GetScheduledFor

`func (o *CreatePostRequestPlatformsInnerOneOf3) GetScheduledFor() time.Time`

GetScheduledFor returns the ScheduledFor field if non-nil, zero value otherwise.

### GetScheduledForOk

`func (o *CreatePostRequestPlatformsInnerOneOf3) GetScheduledForOk() (*time.Time, bool)`

GetScheduledForOk returns a tuple with the ScheduledFor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScheduledFor

`func (o *CreatePostRequestPlatformsInnerOneOf3) SetScheduledFor(v time.Time)`

SetScheduledFor sets ScheduledFor field to given value.

### HasScheduledFor

`func (o *CreatePostRequestPlatformsInnerOneOf3) HasScheduledFor() bool`

HasScheduledFor returns a boolean if a field has been set.

### SetScheduledForNil

`func (o *CreatePostRequestPlatformsInnerOneOf3) SetScheduledForNil(b bool)`

 SetScheduledForNil sets the value for ScheduledFor to be an explicit nil

### UnsetScheduledFor
`func (o *CreatePostRequestPlatformsInnerOneOf3) UnsetScheduledFor()`

UnsetScheduledFor ensures that no value is present for ScheduledFor, not even an explicit nil
### GetPlatform

`func (o *CreatePostRequestPlatformsInnerOneOf3) GetPlatform() string`

GetPlatform returns the Platform field if non-nil, zero value otherwise.

### GetPlatformOk

`func (o *CreatePostRequestPlatformsInnerOneOf3) GetPlatformOk() (*string, bool)`

GetPlatformOk returns a tuple with the Platform field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlatform

`func (o *CreatePostRequestPlatformsInnerOneOf3) SetPlatform(v string)`

SetPlatform sets Platform field to given value.


### GetPlatformSpecificData

`func (o *CreatePostRequestPlatformsInnerOneOf3) GetPlatformSpecificData() CreatePostRequestPlatformsInnerOneOf3PlatformSpecificData`

GetPlatformSpecificData returns the PlatformSpecificData field if non-nil, zero value otherwise.

### GetPlatformSpecificDataOk

`func (o *CreatePostRequestPlatformsInnerOneOf3) GetPlatformSpecificDataOk() (*CreatePostRequestPlatformsInnerOneOf3PlatformSpecificData, bool)`

GetPlatformSpecificDataOk returns a tuple with the PlatformSpecificData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlatformSpecificData

`func (o *CreatePostRequestPlatformsInnerOneOf3) SetPlatformSpecificData(v CreatePostRequestPlatformsInnerOneOf3PlatformSpecificData)`

SetPlatformSpecificData sets PlatformSpecificData field to given value.

### HasPlatformSpecificData

`func (o *CreatePostRequestPlatformsInnerOneOf3) HasPlatformSpecificData() bool`

HasPlatformSpecificData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


