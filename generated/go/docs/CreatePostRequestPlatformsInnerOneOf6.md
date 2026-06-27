# CreatePostRequestPlatformsInnerOneOf6

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccountId** | Pointer to **NullableString** |  | [optional] 
**CustomContent** | Pointer to **string** |  | [optional] 
**CustomMedia** | Pointer to [**[]CreatePostRequestMediaItemsInner**](CreatePostRequestMediaItemsInner.md) |  | [optional] 
**ScheduledFor** | Pointer to **NullableTime** |  | [optional] 
**Platform** | **string** |  | 
**PlatformSpecificData** | Pointer to [**ListPosts200ResponseAnyOfDataPostsInnerTargetsInnerPlatformSpecificDataAnyOf6**](ListPosts200ResponseAnyOfDataPostsInnerTargetsInnerPlatformSpecificDataAnyOf6.md) |  | [optional] 

## Methods

### NewCreatePostRequestPlatformsInnerOneOf6

`func NewCreatePostRequestPlatformsInnerOneOf6(platform string, ) *CreatePostRequestPlatformsInnerOneOf6`

NewCreatePostRequestPlatformsInnerOneOf6 instantiates a new CreatePostRequestPlatformsInnerOneOf6 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreatePostRequestPlatformsInnerOneOf6WithDefaults

`func NewCreatePostRequestPlatformsInnerOneOf6WithDefaults() *CreatePostRequestPlatformsInnerOneOf6`

NewCreatePostRequestPlatformsInnerOneOf6WithDefaults instantiates a new CreatePostRequestPlatformsInnerOneOf6 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAccountId

`func (o *CreatePostRequestPlatformsInnerOneOf6) GetAccountId() string`

GetAccountId returns the AccountId field if non-nil, zero value otherwise.

### GetAccountIdOk

`func (o *CreatePostRequestPlatformsInnerOneOf6) GetAccountIdOk() (*string, bool)`

GetAccountIdOk returns a tuple with the AccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountId

`func (o *CreatePostRequestPlatformsInnerOneOf6) SetAccountId(v string)`

SetAccountId sets AccountId field to given value.

### HasAccountId

`func (o *CreatePostRequestPlatformsInnerOneOf6) HasAccountId() bool`

HasAccountId returns a boolean if a field has been set.

### SetAccountIdNil

`func (o *CreatePostRequestPlatformsInnerOneOf6) SetAccountIdNil(b bool)`

 SetAccountIdNil sets the value for AccountId to be an explicit nil

### UnsetAccountId
`func (o *CreatePostRequestPlatformsInnerOneOf6) UnsetAccountId()`

UnsetAccountId ensures that no value is present for AccountId, not even an explicit nil
### GetCustomContent

`func (o *CreatePostRequestPlatformsInnerOneOf6) GetCustomContent() string`

GetCustomContent returns the CustomContent field if non-nil, zero value otherwise.

### GetCustomContentOk

`func (o *CreatePostRequestPlatformsInnerOneOf6) GetCustomContentOk() (*string, bool)`

GetCustomContentOk returns a tuple with the CustomContent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomContent

`func (o *CreatePostRequestPlatformsInnerOneOf6) SetCustomContent(v string)`

SetCustomContent sets CustomContent field to given value.

### HasCustomContent

`func (o *CreatePostRequestPlatformsInnerOneOf6) HasCustomContent() bool`

HasCustomContent returns a boolean if a field has been set.

### GetCustomMedia

`func (o *CreatePostRequestPlatformsInnerOneOf6) GetCustomMedia() []CreatePostRequestMediaItemsInner`

GetCustomMedia returns the CustomMedia field if non-nil, zero value otherwise.

### GetCustomMediaOk

`func (o *CreatePostRequestPlatformsInnerOneOf6) GetCustomMediaOk() (*[]CreatePostRequestMediaItemsInner, bool)`

GetCustomMediaOk returns a tuple with the CustomMedia field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomMedia

`func (o *CreatePostRequestPlatformsInnerOneOf6) SetCustomMedia(v []CreatePostRequestMediaItemsInner)`

SetCustomMedia sets CustomMedia field to given value.

### HasCustomMedia

`func (o *CreatePostRequestPlatformsInnerOneOf6) HasCustomMedia() bool`

HasCustomMedia returns a boolean if a field has been set.

### GetScheduledFor

`func (o *CreatePostRequestPlatformsInnerOneOf6) GetScheduledFor() time.Time`

GetScheduledFor returns the ScheduledFor field if non-nil, zero value otherwise.

### GetScheduledForOk

`func (o *CreatePostRequestPlatformsInnerOneOf6) GetScheduledForOk() (*time.Time, bool)`

GetScheduledForOk returns a tuple with the ScheduledFor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScheduledFor

`func (o *CreatePostRequestPlatformsInnerOneOf6) SetScheduledFor(v time.Time)`

SetScheduledFor sets ScheduledFor field to given value.

### HasScheduledFor

`func (o *CreatePostRequestPlatformsInnerOneOf6) HasScheduledFor() bool`

HasScheduledFor returns a boolean if a field has been set.

### SetScheduledForNil

`func (o *CreatePostRequestPlatformsInnerOneOf6) SetScheduledForNil(b bool)`

 SetScheduledForNil sets the value for ScheduledFor to be an explicit nil

### UnsetScheduledFor
`func (o *CreatePostRequestPlatformsInnerOneOf6) UnsetScheduledFor()`

UnsetScheduledFor ensures that no value is present for ScheduledFor, not even an explicit nil
### GetPlatform

`func (o *CreatePostRequestPlatformsInnerOneOf6) GetPlatform() string`

GetPlatform returns the Platform field if non-nil, zero value otherwise.

### GetPlatformOk

`func (o *CreatePostRequestPlatformsInnerOneOf6) GetPlatformOk() (*string, bool)`

GetPlatformOk returns a tuple with the Platform field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlatform

`func (o *CreatePostRequestPlatformsInnerOneOf6) SetPlatform(v string)`

SetPlatform sets Platform field to given value.


### GetPlatformSpecificData

`func (o *CreatePostRequestPlatformsInnerOneOf6) GetPlatformSpecificData() ListPosts200ResponseAnyOfDataPostsInnerTargetsInnerPlatformSpecificDataAnyOf6`

GetPlatformSpecificData returns the PlatformSpecificData field if non-nil, zero value otherwise.

### GetPlatformSpecificDataOk

`func (o *CreatePostRequestPlatformsInnerOneOf6) GetPlatformSpecificDataOk() (*ListPosts200ResponseAnyOfDataPostsInnerTargetsInnerPlatformSpecificDataAnyOf6, bool)`

GetPlatformSpecificDataOk returns a tuple with the PlatformSpecificData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlatformSpecificData

`func (o *CreatePostRequestPlatformsInnerOneOf6) SetPlatformSpecificData(v ListPosts200ResponseAnyOfDataPostsInnerTargetsInnerPlatformSpecificDataAnyOf6)`

SetPlatformSpecificData sets PlatformSpecificData field to given value.

### HasPlatformSpecificData

`func (o *CreatePostRequestPlatformsInnerOneOf6) HasPlatformSpecificData() bool`

HasPlatformSpecificData returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


