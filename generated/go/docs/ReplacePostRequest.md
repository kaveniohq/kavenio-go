# ReplacePostRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ProfileId** | Pointer to **NullableString** |  | [optional] 
**Title** | Pointer to **string** |  | [optional] 
**Content** | Pointer to **string** |  | [optional] 
**MediaItems** | Pointer to [**[]CreatePostRequestMediaItemsInner**](CreatePostRequestMediaItemsInner.md) |  | [optional] 
**Platforms** | Pointer to [**[]CreatePostRequestPlatformsInner**](CreatePostRequestPlatformsInner.md) |  | [optional] 
**ScheduledFor** | Pointer to **NullableTime** |  | [optional] 
**IsDraft** | Pointer to **bool** |  | [optional] 
**Timezone** | Pointer to **string** |  | [optional] 
**Tags** | Pointer to **[]string** |  | [optional] 
**Hashtags** | Pointer to **[]string** |  | [optional] 
**Mentions** | Pointer to **[]string** |  | [optional] 
**CrosspostingEnabled** | Pointer to **bool** |  | [optional] 
**FacebookSettings** | Pointer to [**ListPosts200ResponseAnyOfDataPostsInnerTargetsInnerPlatformSpecificDataAnyOf7**](ListPosts200ResponseAnyOfDataPostsInnerTargetsInnerPlatformSpecificDataAnyOf7.md) |  | [optional] 
**TiktokSettings** | Pointer to [**ListPosts200ResponseAnyOfDataPostsInnerTargetsInnerPlatformSpecificDataAnyOf10**](ListPosts200ResponseAnyOfDataPostsInnerTargetsInnerPlatformSpecificDataAnyOf10.md) |  | [optional] 
**Metadata** | Pointer to **map[string]interface{}** |  | [optional] 
**Recycling** | Pointer to [**CreatePostRequestRecycling**](CreatePostRequestRecycling.md) |  | [optional] 
**QueuedFromProfile** | Pointer to **NullableString** |  | [optional] 
**QueueId** | Pointer to **NullableString** |  | [optional] 

## Methods

### NewReplacePostRequest

`func NewReplacePostRequest() *ReplacePostRequest`

NewReplacePostRequest instantiates a new ReplacePostRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewReplacePostRequestWithDefaults

`func NewReplacePostRequestWithDefaults() *ReplacePostRequest`

NewReplacePostRequestWithDefaults instantiates a new ReplacePostRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetProfileId

`func (o *ReplacePostRequest) GetProfileId() string`

GetProfileId returns the ProfileId field if non-nil, zero value otherwise.

### GetProfileIdOk

`func (o *ReplacePostRequest) GetProfileIdOk() (*string, bool)`

GetProfileIdOk returns a tuple with the ProfileId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProfileId

`func (o *ReplacePostRequest) SetProfileId(v string)`

SetProfileId sets ProfileId field to given value.

### HasProfileId

`func (o *ReplacePostRequest) HasProfileId() bool`

HasProfileId returns a boolean if a field has been set.

### SetProfileIdNil

`func (o *ReplacePostRequest) SetProfileIdNil(b bool)`

 SetProfileIdNil sets the value for ProfileId to be an explicit nil

### UnsetProfileId
`func (o *ReplacePostRequest) UnsetProfileId()`

UnsetProfileId ensures that no value is present for ProfileId, not even an explicit nil
### GetTitle

`func (o *ReplacePostRequest) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *ReplacePostRequest) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *ReplacePostRequest) SetTitle(v string)`

SetTitle sets Title field to given value.

### HasTitle

`func (o *ReplacePostRequest) HasTitle() bool`

HasTitle returns a boolean if a field has been set.

### GetContent

`func (o *ReplacePostRequest) GetContent() string`

GetContent returns the Content field if non-nil, zero value otherwise.

### GetContentOk

`func (o *ReplacePostRequest) GetContentOk() (*string, bool)`

GetContentOk returns a tuple with the Content field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContent

`func (o *ReplacePostRequest) SetContent(v string)`

SetContent sets Content field to given value.

### HasContent

`func (o *ReplacePostRequest) HasContent() bool`

HasContent returns a boolean if a field has been set.

### GetMediaItems

`func (o *ReplacePostRequest) GetMediaItems() []CreatePostRequestMediaItemsInner`

GetMediaItems returns the MediaItems field if non-nil, zero value otherwise.

### GetMediaItemsOk

`func (o *ReplacePostRequest) GetMediaItemsOk() (*[]CreatePostRequestMediaItemsInner, bool)`

GetMediaItemsOk returns a tuple with the MediaItems field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMediaItems

`func (o *ReplacePostRequest) SetMediaItems(v []CreatePostRequestMediaItemsInner)`

SetMediaItems sets MediaItems field to given value.

### HasMediaItems

`func (o *ReplacePostRequest) HasMediaItems() bool`

HasMediaItems returns a boolean if a field has been set.

### GetPlatforms

`func (o *ReplacePostRequest) GetPlatforms() []CreatePostRequestPlatformsInner`

GetPlatforms returns the Platforms field if non-nil, zero value otherwise.

### GetPlatformsOk

`func (o *ReplacePostRequest) GetPlatformsOk() (*[]CreatePostRequestPlatformsInner, bool)`

GetPlatformsOk returns a tuple with the Platforms field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlatforms

`func (o *ReplacePostRequest) SetPlatforms(v []CreatePostRequestPlatformsInner)`

SetPlatforms sets Platforms field to given value.

### HasPlatforms

`func (o *ReplacePostRequest) HasPlatforms() bool`

HasPlatforms returns a boolean if a field has been set.

### GetScheduledFor

`func (o *ReplacePostRequest) GetScheduledFor() time.Time`

GetScheduledFor returns the ScheduledFor field if non-nil, zero value otherwise.

### GetScheduledForOk

`func (o *ReplacePostRequest) GetScheduledForOk() (*time.Time, bool)`

GetScheduledForOk returns a tuple with the ScheduledFor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScheduledFor

`func (o *ReplacePostRequest) SetScheduledFor(v time.Time)`

SetScheduledFor sets ScheduledFor field to given value.

### HasScheduledFor

`func (o *ReplacePostRequest) HasScheduledFor() bool`

HasScheduledFor returns a boolean if a field has been set.

### SetScheduledForNil

`func (o *ReplacePostRequest) SetScheduledForNil(b bool)`

 SetScheduledForNil sets the value for ScheduledFor to be an explicit nil

### UnsetScheduledFor
`func (o *ReplacePostRequest) UnsetScheduledFor()`

UnsetScheduledFor ensures that no value is present for ScheduledFor, not even an explicit nil
### GetIsDraft

`func (o *ReplacePostRequest) GetIsDraft() bool`

GetIsDraft returns the IsDraft field if non-nil, zero value otherwise.

### GetIsDraftOk

`func (o *ReplacePostRequest) GetIsDraftOk() (*bool, bool)`

GetIsDraftOk returns a tuple with the IsDraft field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsDraft

`func (o *ReplacePostRequest) SetIsDraft(v bool)`

SetIsDraft sets IsDraft field to given value.

### HasIsDraft

`func (o *ReplacePostRequest) HasIsDraft() bool`

HasIsDraft returns a boolean if a field has been set.

### GetTimezone

`func (o *ReplacePostRequest) GetTimezone() string`

GetTimezone returns the Timezone field if non-nil, zero value otherwise.

### GetTimezoneOk

`func (o *ReplacePostRequest) GetTimezoneOk() (*string, bool)`

GetTimezoneOk returns a tuple with the Timezone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimezone

`func (o *ReplacePostRequest) SetTimezone(v string)`

SetTimezone sets Timezone field to given value.

### HasTimezone

`func (o *ReplacePostRequest) HasTimezone() bool`

HasTimezone returns a boolean if a field has been set.

### GetTags

`func (o *ReplacePostRequest) GetTags() []string`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *ReplacePostRequest) GetTagsOk() (*[]string, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *ReplacePostRequest) SetTags(v []string)`

SetTags sets Tags field to given value.

### HasTags

`func (o *ReplacePostRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetHashtags

`func (o *ReplacePostRequest) GetHashtags() []string`

GetHashtags returns the Hashtags field if non-nil, zero value otherwise.

### GetHashtagsOk

`func (o *ReplacePostRequest) GetHashtagsOk() (*[]string, bool)`

GetHashtagsOk returns a tuple with the Hashtags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHashtags

`func (o *ReplacePostRequest) SetHashtags(v []string)`

SetHashtags sets Hashtags field to given value.

### HasHashtags

`func (o *ReplacePostRequest) HasHashtags() bool`

HasHashtags returns a boolean if a field has been set.

### GetMentions

`func (o *ReplacePostRequest) GetMentions() []string`

GetMentions returns the Mentions field if non-nil, zero value otherwise.

### GetMentionsOk

`func (o *ReplacePostRequest) GetMentionsOk() (*[]string, bool)`

GetMentionsOk returns a tuple with the Mentions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMentions

`func (o *ReplacePostRequest) SetMentions(v []string)`

SetMentions sets Mentions field to given value.

### HasMentions

`func (o *ReplacePostRequest) HasMentions() bool`

HasMentions returns a boolean if a field has been set.

### GetCrosspostingEnabled

`func (o *ReplacePostRequest) GetCrosspostingEnabled() bool`

GetCrosspostingEnabled returns the CrosspostingEnabled field if non-nil, zero value otherwise.

### GetCrosspostingEnabledOk

`func (o *ReplacePostRequest) GetCrosspostingEnabledOk() (*bool, bool)`

GetCrosspostingEnabledOk returns a tuple with the CrosspostingEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCrosspostingEnabled

`func (o *ReplacePostRequest) SetCrosspostingEnabled(v bool)`

SetCrosspostingEnabled sets CrosspostingEnabled field to given value.

### HasCrosspostingEnabled

`func (o *ReplacePostRequest) HasCrosspostingEnabled() bool`

HasCrosspostingEnabled returns a boolean if a field has been set.

### GetFacebookSettings

`func (o *ReplacePostRequest) GetFacebookSettings() ListPosts200ResponseAnyOfDataPostsInnerTargetsInnerPlatformSpecificDataAnyOf7`

GetFacebookSettings returns the FacebookSettings field if non-nil, zero value otherwise.

### GetFacebookSettingsOk

`func (o *ReplacePostRequest) GetFacebookSettingsOk() (*ListPosts200ResponseAnyOfDataPostsInnerTargetsInnerPlatformSpecificDataAnyOf7, bool)`

GetFacebookSettingsOk returns a tuple with the FacebookSettings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFacebookSettings

`func (o *ReplacePostRequest) SetFacebookSettings(v ListPosts200ResponseAnyOfDataPostsInnerTargetsInnerPlatformSpecificDataAnyOf7)`

SetFacebookSettings sets FacebookSettings field to given value.

### HasFacebookSettings

`func (o *ReplacePostRequest) HasFacebookSettings() bool`

HasFacebookSettings returns a boolean if a field has been set.

### GetTiktokSettings

`func (o *ReplacePostRequest) GetTiktokSettings() ListPosts200ResponseAnyOfDataPostsInnerTargetsInnerPlatformSpecificDataAnyOf10`

GetTiktokSettings returns the TiktokSettings field if non-nil, zero value otherwise.

### GetTiktokSettingsOk

`func (o *ReplacePostRequest) GetTiktokSettingsOk() (*ListPosts200ResponseAnyOfDataPostsInnerTargetsInnerPlatformSpecificDataAnyOf10, bool)`

GetTiktokSettingsOk returns a tuple with the TiktokSettings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTiktokSettings

`func (o *ReplacePostRequest) SetTiktokSettings(v ListPosts200ResponseAnyOfDataPostsInnerTargetsInnerPlatformSpecificDataAnyOf10)`

SetTiktokSettings sets TiktokSettings field to given value.

### HasTiktokSettings

`func (o *ReplacePostRequest) HasTiktokSettings() bool`

HasTiktokSettings returns a boolean if a field has been set.

### GetMetadata

`func (o *ReplacePostRequest) GetMetadata() map[string]interface{}`

GetMetadata returns the Metadata field if non-nil, zero value otherwise.

### GetMetadataOk

`func (o *ReplacePostRequest) GetMetadataOk() (*map[string]interface{}, bool)`

GetMetadataOk returns a tuple with the Metadata field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMetadata

`func (o *ReplacePostRequest) SetMetadata(v map[string]interface{})`

SetMetadata sets Metadata field to given value.

### HasMetadata

`func (o *ReplacePostRequest) HasMetadata() bool`

HasMetadata returns a boolean if a field has been set.

### GetRecycling

`func (o *ReplacePostRequest) GetRecycling() CreatePostRequestRecycling`

GetRecycling returns the Recycling field if non-nil, zero value otherwise.

### GetRecyclingOk

`func (o *ReplacePostRequest) GetRecyclingOk() (*CreatePostRequestRecycling, bool)`

GetRecyclingOk returns a tuple with the Recycling field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecycling

`func (o *ReplacePostRequest) SetRecycling(v CreatePostRequestRecycling)`

SetRecycling sets Recycling field to given value.

### HasRecycling

`func (o *ReplacePostRequest) HasRecycling() bool`

HasRecycling returns a boolean if a field has been set.

### GetQueuedFromProfile

`func (o *ReplacePostRequest) GetQueuedFromProfile() string`

GetQueuedFromProfile returns the QueuedFromProfile field if non-nil, zero value otherwise.

### GetQueuedFromProfileOk

`func (o *ReplacePostRequest) GetQueuedFromProfileOk() (*string, bool)`

GetQueuedFromProfileOk returns a tuple with the QueuedFromProfile field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQueuedFromProfile

`func (o *ReplacePostRequest) SetQueuedFromProfile(v string)`

SetQueuedFromProfile sets QueuedFromProfile field to given value.

### HasQueuedFromProfile

`func (o *ReplacePostRequest) HasQueuedFromProfile() bool`

HasQueuedFromProfile returns a boolean if a field has been set.

### SetQueuedFromProfileNil

`func (o *ReplacePostRequest) SetQueuedFromProfileNil(b bool)`

 SetQueuedFromProfileNil sets the value for QueuedFromProfile to be an explicit nil

### UnsetQueuedFromProfile
`func (o *ReplacePostRequest) UnsetQueuedFromProfile()`

UnsetQueuedFromProfile ensures that no value is present for QueuedFromProfile, not even an explicit nil
### GetQueueId

`func (o *ReplacePostRequest) GetQueueId() string`

GetQueueId returns the QueueId field if non-nil, zero value otherwise.

### GetQueueIdOk

`func (o *ReplacePostRequest) GetQueueIdOk() (*string, bool)`

GetQueueIdOk returns a tuple with the QueueId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQueueId

`func (o *ReplacePostRequest) SetQueueId(v string)`

SetQueueId sets QueueId field to given value.

### HasQueueId

`func (o *ReplacePostRequest) HasQueueId() bool`

HasQueueId returns a boolean if a field has been set.

### SetQueueIdNil

`func (o *ReplacePostRequest) SetQueueIdNil(b bool)`

 SetQueueIdNil sets the value for QueueId to be an explicit nil

### UnsetQueueId
`func (o *ReplacePostRequest) UnsetQueueId()`

UnsetQueueId ensures that no value is present for QueueId, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


