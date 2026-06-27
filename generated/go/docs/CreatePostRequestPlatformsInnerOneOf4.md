# CreatePostRequestPlatformsInnerOneOf4

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccountId** | Pointer to **NullableString** |  | [optional] 
**CustomContent** | Pointer to **string** |  | [optional] 
**CustomMedia** | Pointer to [**[]CreatePostRequestMediaItemsInner**](CreatePostRequestMediaItemsInner.md) |  | [optional] 
**ScheduledFor** | Pointer to **NullableTime** |  | [optional] 
**Platform** | **string** |  | 
**PlatformSpecificData** | Pointer to [**ListPosts200ResponseAnyOfDataPostsInnerTargetsInnerPlatformSpecificDataAnyOf4**](ListPosts200ResponseAnyOfDataPostsInnerTargetsInnerPlatformSpecificDataAnyOf4.md) |  | [optional] 

## Methods

### NewCreatePostRequestPlatformsInnerOneOf4

`func NewCreatePostRequestPlatformsInnerOneOf4(platform string, ) *CreatePostRequestPlatformsInnerOneOf4`

NewCreatePostRequestPlatformsInnerOneOf4 instantiates a new CreatePostRequestPlatformsInnerOneOf4 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreatePostRequestPlatformsInnerOneOf4WithDefaults

`func NewCreatePostRequestPlatformsInnerOneOf4WithDefaults() *CreatePostRequestPlatformsInnerOneOf4`

NewCreatePostRequestPlatformsInnerOneOf4WithDefaults instantiates a new CreatePostRequestPlatformsInnerOneOf4 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAccountId

`func (o *CreatePostRequestPlatformsInnerOneOf4) GetAccountId() string`

GetAccountId returns the AccountId field if non-nil, zero value otherwise.

### GetAccountIdOk

`func (o *CreatePostRequestPlatformsInnerOneOf4) GetAccountIdOk() (*string, bool)`

GetAccountIdOk returns a tuple with the AccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountId

`func (o *CreatePostRequestPlatformsInnerOneOf4) SetAccountId(v string)`

SetAccountId sets AccountId field to given value.

### HasAccountId

`func (o *CreatePostRequestPlatformsInnerOneOf4) HasAccountId() bool`

HasAccountId returns a boolean if a field has been set.

### SetAccountIdNil

`func (o *CreatePostRequestPlatformsInnerOneOf4) SetAccountIdNil(b bool)`

 SetAccountIdNil sets the value for AccountId to be an explicit nil

### UnsetAccountId
`func (o *CreatePostRequestPlatformsInnerOneOf4) UnsetAccountId()`

UnsetAccountId ensures that no value is present for AccountId, not even an explicit nil
### GetCustomContent

`func (o *CreatePostRequestPlatformsInnerOneOf4) GetCustomContent() string`

GetCustomContent returns the CustomContent field if non-nil, zero value otherwise.

### GetCustomContentOk

`func (o *CreatePostRequestPlatformsInnerOneOf4) GetCustomContentOk() (*string, bool)`

GetCustomContentOk returns a tuple with the CustomContent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomContent

`func (o *CreatePostRequestPlatformsInnerOneOf4) SetCustomContent(v string)`

SetCustomContent sets CustomContent field to given value.

### HasCustomContent

`func (o *CreatePostRequestPlatformsInnerOneOf4) HasCustomContent() bool`

HasCustomContent returns a boolean if a field has been set.

### GetCustomMedia

`func (o *CreatePostRequestPlatformsInnerOneOf4) GetCustomMedia() []CreatePostRequestMediaItemsInner`

GetCustomMedia returns the CustomMedia field if non-nil, zero value otherwise.

### GetCustomMediaOk

`func (o *CreatePostRequestPlatformsInnerOneOf4) GetCustomMediaOk() (*[]CreatePostRequestMediaItemsInner, bool)`

GetCustomMediaOk returns a tuple with the CustomMedia field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomMedia

`func (o *CreatePostRequestPlatformsInnerOneOf4) SetCustomMedia(v []CreatePostRequestMediaItemsInner)`

SetCustomMedia sets CustomMedia field to given value.

### HasCustomMedia

`func (o *CreatePostRequestPlatformsInnerOneOf4) HasCustomMedia() bool`

HasCustomMedia returns a boolean if a field has been set.

### GetScheduledFor

`func (o *CreatePostRequestPlatformsInnerOneOf4) GetScheduledFor() time.Time`

GetScheduledFor returns the ScheduledFor field if non-nil, zero value otherwise.

### GetScheduledForOk

`func (o *CreatePostRequestPlatformsInnerOneOf4) GetScheduledForOk() (*time.Time, bool)`

GetScheduledForOk returns a tuple with the ScheduledFor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScheduledFor

`func (o *CreatePostRequestPlatformsInnerOneOf4) SetScheduledFor(v time.Time)`

SetScheduledFor sets ScheduledFor field to given value.

### HasScheduledFor

`func (o *CreatePostRequestPlatformsInnerOneOf4) HasScheduledFor() bool`

HasScheduledFor returns a boolean if a field has been set.

### SetScheduledForNil

`func (o *CreatePostRequestPlatformsInnerOneOf4) SetScheduledForNil(b bool)`

 SetScheduledForNil sets the value for ScheduledFor to be an explicit nil

### UnsetScheduledFor
`func (o *CreatePostRequestPlatformsInnerOneOf4) UnsetScheduledFor()`

UnsetScheduledFor ensures that no value is present for ScheduledFor, not even an explicit nil
### GetPlatform

`func (o *CreatePostRequestPlatformsInnerOneOf4) GetPlatform() string`

GetPlatform returns the Platform field if non-nil, zero value otherwise.

### GetPlatformOk

`func (o *CreatePostRequestPlatformsInnerOneOf4) GetPlatformOk() (*string, bool)`

GetPlatformOk returns a tuple with the Platform field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlatform

`func (o *CreatePostRequestPlatformsInnerOneOf4) SetPlatform(v string)`

SetPlatform sets Platform field to given value.


### GetPlatformSpecificData

`func (o *CreatePostRequestPlatformsInnerOneOf4) GetPlatformSpecificData() ListPosts200ResponseAnyOfDataPostsInnerTargetsInnerPlatformSpecificDataAnyOf4`

GetPlatformSpecificData returns the PlatformSpecificData field if non-nil, zero value otherwise.

### GetPlatformSpecificDataOk

`func (o *CreatePostRequestPlatformsInnerOneOf4) GetPlatformSpecificDataOk() (*ListPosts200ResponseAnyOfDataPostsInnerTargetsInnerPlatformSpecificDataAnyOf4, bool)`

GetPlatformSpecificDataOk returns a tuple with the PlatformSpecificData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlatformSpecificData

`func (o *CreatePostRequestPlatformsInnerOneOf4) SetPlatformSpecificData(v ListPosts200ResponseAnyOfDataPostsInnerTargetsInnerPlatformSpecificDataAnyOf4)`

SetPlatformSpecificData sets PlatformSpecificData field to given value.

### HasPlatformSpecificData

`func (o *CreatePostRequestPlatformsInnerOneOf4) HasPlatformSpecificData() bool`

HasPlatformSpecificData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


