# CreatePost201ResponseAnyOfData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **NullableString** |  | 
**OrganizationId** | **string** |  | 
**ProfileId** | Pointer to **NullableString** |  | [optional] 
**CreatedBy** | **string** |  | 
**Title** | Pointer to **string** |  | [optional] 
**Content** | Pointer to **string** |  | [optional] 
**Status** | **string** |  | 
**ScheduledFor** | Pointer to **NullableTime** |  | [optional] 
**PublishedAt** | Pointer to **NullableTime** |  | [optional] 
**Timezone** | Pointer to **string** |  | [optional] 
**MediaItems** | [**[]ListPosts200ResponseAnyOfDataPostsInnerMediaItemsInner**](ListPosts200ResponseAnyOfDataPostsInnerMediaItemsInner.md) |  | 
**Tags** | **[]string** |  | 
**Hashtags** | **[]string** |  | 
**Mentions** | **[]string** |  | 
**Metadata** | **map[string]interface{}** |  | 
**CrosspostingEnabled** | **bool** |  | 
**QueuedFromProfile** | Pointer to **NullableString** |  | [optional] 
**QueueId** | Pointer to **NullableString** |  | [optional] 
**Recycling** | Pointer to [**CreatePostRequestRecycling**](CreatePostRequestRecycling.md) |  | [optional] 
**Targets** | [**[]ListPosts200ResponseAnyOfDataPostsInnerTargetsInner**](ListPosts200ResponseAnyOfDataPostsInnerTargetsInner.md) |  | 
**CreatedAt** | **NullableTime** |  | 
**UpdatedAt** | **NullableTime** |  | 

## Methods

### NewCreatePost201ResponseAnyOfData

`func NewCreatePost201ResponseAnyOfData(id NullableString, organizationId string, createdBy string, status string, mediaItems []ListPosts200ResponseAnyOfDataPostsInnerMediaItemsInner, tags []string, hashtags []string, mentions []string, metadata map[string]interface{}, crosspostingEnabled bool, targets []ListPosts200ResponseAnyOfDataPostsInnerTargetsInner, createdAt NullableTime, updatedAt NullableTime, ) *CreatePost201ResponseAnyOfData`

NewCreatePost201ResponseAnyOfData instantiates a new CreatePost201ResponseAnyOfData object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreatePost201ResponseAnyOfDataWithDefaults

`func NewCreatePost201ResponseAnyOfDataWithDefaults() *CreatePost201ResponseAnyOfData`

NewCreatePost201ResponseAnyOfDataWithDefaults instantiates a new CreatePost201ResponseAnyOfData object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *CreatePost201ResponseAnyOfData) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *CreatePost201ResponseAnyOfData) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *CreatePost201ResponseAnyOfData) SetId(v string)`

SetId sets Id field to given value.


### SetIdNil

`func (o *CreatePost201ResponseAnyOfData) SetIdNil(b bool)`

 SetIdNil sets the value for Id to be an explicit nil

### UnsetId
`func (o *CreatePost201ResponseAnyOfData) UnsetId()`

UnsetId ensures that no value is present for Id, not even an explicit nil
### GetOrganizationId

`func (o *CreatePost201ResponseAnyOfData) GetOrganizationId() string`

GetOrganizationId returns the OrganizationId field if non-nil, zero value otherwise.

### GetOrganizationIdOk

`func (o *CreatePost201ResponseAnyOfData) GetOrganizationIdOk() (*string, bool)`

GetOrganizationIdOk returns a tuple with the OrganizationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganizationId

`func (o *CreatePost201ResponseAnyOfData) SetOrganizationId(v string)`

SetOrganizationId sets OrganizationId field to given value.


### GetProfileId

`func (o *CreatePost201ResponseAnyOfData) GetProfileId() string`

GetProfileId returns the ProfileId field if non-nil, zero value otherwise.

### GetProfileIdOk

`func (o *CreatePost201ResponseAnyOfData) GetProfileIdOk() (*string, bool)`

GetProfileIdOk returns a tuple with the ProfileId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProfileId

`func (o *CreatePost201ResponseAnyOfData) SetProfileId(v string)`

SetProfileId sets ProfileId field to given value.

### HasProfileId

`func (o *CreatePost201ResponseAnyOfData) HasProfileId() bool`

HasProfileId returns a boolean if a field has been set.

### SetProfileIdNil

`func (o *CreatePost201ResponseAnyOfData) SetProfileIdNil(b bool)`

 SetProfileIdNil sets the value for ProfileId to be an explicit nil

### UnsetProfileId
`func (o *CreatePost201ResponseAnyOfData) UnsetProfileId()`

UnsetProfileId ensures that no value is present for ProfileId, not even an explicit nil
### GetCreatedBy

`func (o *CreatePost201ResponseAnyOfData) GetCreatedBy() string`

GetCreatedBy returns the CreatedBy field if non-nil, zero value otherwise.

### GetCreatedByOk

`func (o *CreatePost201ResponseAnyOfData) GetCreatedByOk() (*string, bool)`

GetCreatedByOk returns a tuple with the CreatedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedBy

`func (o *CreatePost201ResponseAnyOfData) SetCreatedBy(v string)`

SetCreatedBy sets CreatedBy field to given value.


### GetTitle

`func (o *CreatePost201ResponseAnyOfData) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *CreatePost201ResponseAnyOfData) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *CreatePost201ResponseAnyOfData) SetTitle(v string)`

SetTitle sets Title field to given value.

### HasTitle

`func (o *CreatePost201ResponseAnyOfData) HasTitle() bool`

HasTitle returns a boolean if a field has been set.

### GetContent

`func (o *CreatePost201ResponseAnyOfData) GetContent() string`

GetContent returns the Content field if non-nil, zero value otherwise.

### GetContentOk

`func (o *CreatePost201ResponseAnyOfData) GetContentOk() (*string, bool)`

GetContentOk returns a tuple with the Content field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContent

`func (o *CreatePost201ResponseAnyOfData) SetContent(v string)`

SetContent sets Content field to given value.

### HasContent

`func (o *CreatePost201ResponseAnyOfData) HasContent() bool`

HasContent returns a boolean if a field has been set.

### GetStatus

`func (o *CreatePost201ResponseAnyOfData) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *CreatePost201ResponseAnyOfData) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *CreatePost201ResponseAnyOfData) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetScheduledFor

`func (o *CreatePost201ResponseAnyOfData) GetScheduledFor() time.Time`

GetScheduledFor returns the ScheduledFor field if non-nil, zero value otherwise.

### GetScheduledForOk

`func (o *CreatePost201ResponseAnyOfData) GetScheduledForOk() (*time.Time, bool)`

GetScheduledForOk returns a tuple with the ScheduledFor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScheduledFor

`func (o *CreatePost201ResponseAnyOfData) SetScheduledFor(v time.Time)`

SetScheduledFor sets ScheduledFor field to given value.

### HasScheduledFor

`func (o *CreatePost201ResponseAnyOfData) HasScheduledFor() bool`

HasScheduledFor returns a boolean if a field has been set.

### SetScheduledForNil

`func (o *CreatePost201ResponseAnyOfData) SetScheduledForNil(b bool)`

 SetScheduledForNil sets the value for ScheduledFor to be an explicit nil

### UnsetScheduledFor
`func (o *CreatePost201ResponseAnyOfData) UnsetScheduledFor()`

UnsetScheduledFor ensures that no value is present for ScheduledFor, not even an explicit nil
### GetPublishedAt

`func (o *CreatePost201ResponseAnyOfData) GetPublishedAt() time.Time`

GetPublishedAt returns the PublishedAt field if non-nil, zero value otherwise.

### GetPublishedAtOk

`func (o *CreatePost201ResponseAnyOfData) GetPublishedAtOk() (*time.Time, bool)`

GetPublishedAtOk returns a tuple with the PublishedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPublishedAt

`func (o *CreatePost201ResponseAnyOfData) SetPublishedAt(v time.Time)`

SetPublishedAt sets PublishedAt field to given value.

### HasPublishedAt

`func (o *CreatePost201ResponseAnyOfData) HasPublishedAt() bool`

HasPublishedAt returns a boolean if a field has been set.

### SetPublishedAtNil

`func (o *CreatePost201ResponseAnyOfData) SetPublishedAtNil(b bool)`

 SetPublishedAtNil sets the value for PublishedAt to be an explicit nil

### UnsetPublishedAt
`func (o *CreatePost201ResponseAnyOfData) UnsetPublishedAt()`

UnsetPublishedAt ensures that no value is present for PublishedAt, not even an explicit nil
### GetTimezone

`func (o *CreatePost201ResponseAnyOfData) GetTimezone() string`

GetTimezone returns the Timezone field if non-nil, zero value otherwise.

### GetTimezoneOk

`func (o *CreatePost201ResponseAnyOfData) GetTimezoneOk() (*string, bool)`

GetTimezoneOk returns a tuple with the Timezone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimezone

`func (o *CreatePost201ResponseAnyOfData) SetTimezone(v string)`

SetTimezone sets Timezone field to given value.

### HasTimezone

`func (o *CreatePost201ResponseAnyOfData) HasTimezone() bool`

HasTimezone returns a boolean if a field has been set.

### GetMediaItems

`func (o *CreatePost201ResponseAnyOfData) GetMediaItems() []ListPosts200ResponseAnyOfDataPostsInnerMediaItemsInner`

GetMediaItems returns the MediaItems field if non-nil, zero value otherwise.

### GetMediaItemsOk

`func (o *CreatePost201ResponseAnyOfData) GetMediaItemsOk() (*[]ListPosts200ResponseAnyOfDataPostsInnerMediaItemsInner, bool)`

GetMediaItemsOk returns a tuple with the MediaItems field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMediaItems

`func (o *CreatePost201ResponseAnyOfData) SetMediaItems(v []ListPosts200ResponseAnyOfDataPostsInnerMediaItemsInner)`

SetMediaItems sets MediaItems field to given value.


### GetTags

`func (o *CreatePost201ResponseAnyOfData) GetTags() []string`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *CreatePost201ResponseAnyOfData) GetTagsOk() (*[]string, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *CreatePost201ResponseAnyOfData) SetTags(v []string)`

SetTags sets Tags field to given value.


### GetHashtags

`func (o *CreatePost201ResponseAnyOfData) GetHashtags() []string`

GetHashtags returns the Hashtags field if non-nil, zero value otherwise.

### GetHashtagsOk

`func (o *CreatePost201ResponseAnyOfData) GetHashtagsOk() (*[]string, bool)`

GetHashtagsOk returns a tuple with the Hashtags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHashtags

`func (o *CreatePost201ResponseAnyOfData) SetHashtags(v []string)`

SetHashtags sets Hashtags field to given value.


### GetMentions

`func (o *CreatePost201ResponseAnyOfData) GetMentions() []string`

GetMentions returns the Mentions field if non-nil, zero value otherwise.

### GetMentionsOk

`func (o *CreatePost201ResponseAnyOfData) GetMentionsOk() (*[]string, bool)`

GetMentionsOk returns a tuple with the Mentions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMentions

`func (o *CreatePost201ResponseAnyOfData) SetMentions(v []string)`

SetMentions sets Mentions field to given value.


### GetMetadata

`func (o *CreatePost201ResponseAnyOfData) GetMetadata() map[string]interface{}`

GetMetadata returns the Metadata field if non-nil, zero value otherwise.

### GetMetadataOk

`func (o *CreatePost201ResponseAnyOfData) GetMetadataOk() (*map[string]interface{}, bool)`

GetMetadataOk returns a tuple with the Metadata field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMetadata

`func (o *CreatePost201ResponseAnyOfData) SetMetadata(v map[string]interface{})`

SetMetadata sets Metadata field to given value.


### GetCrosspostingEnabled

`func (o *CreatePost201ResponseAnyOfData) GetCrosspostingEnabled() bool`

GetCrosspostingEnabled returns the CrosspostingEnabled field if non-nil, zero value otherwise.

### GetCrosspostingEnabledOk

`func (o *CreatePost201ResponseAnyOfData) GetCrosspostingEnabledOk() (*bool, bool)`

GetCrosspostingEnabledOk returns a tuple with the CrosspostingEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCrosspostingEnabled

`func (o *CreatePost201ResponseAnyOfData) SetCrosspostingEnabled(v bool)`

SetCrosspostingEnabled sets CrosspostingEnabled field to given value.


### GetQueuedFromProfile

`func (o *CreatePost201ResponseAnyOfData) GetQueuedFromProfile() string`

GetQueuedFromProfile returns the QueuedFromProfile field if non-nil, zero value otherwise.

### GetQueuedFromProfileOk

`func (o *CreatePost201ResponseAnyOfData) GetQueuedFromProfileOk() (*string, bool)`

GetQueuedFromProfileOk returns a tuple with the QueuedFromProfile field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQueuedFromProfile

`func (o *CreatePost201ResponseAnyOfData) SetQueuedFromProfile(v string)`

SetQueuedFromProfile sets QueuedFromProfile field to given value.

### HasQueuedFromProfile

`func (o *CreatePost201ResponseAnyOfData) HasQueuedFromProfile() bool`

HasQueuedFromProfile returns a boolean if a field has been set.

### SetQueuedFromProfileNil

`func (o *CreatePost201ResponseAnyOfData) SetQueuedFromProfileNil(b bool)`

 SetQueuedFromProfileNil sets the value for QueuedFromProfile to be an explicit nil

### UnsetQueuedFromProfile
`func (o *CreatePost201ResponseAnyOfData) UnsetQueuedFromProfile()`

UnsetQueuedFromProfile ensures that no value is present for QueuedFromProfile, not even an explicit nil
### GetQueueId

`func (o *CreatePost201ResponseAnyOfData) GetQueueId() string`

GetQueueId returns the QueueId field if non-nil, zero value otherwise.

### GetQueueIdOk

`func (o *CreatePost201ResponseAnyOfData) GetQueueIdOk() (*string, bool)`

GetQueueIdOk returns a tuple with the QueueId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQueueId

`func (o *CreatePost201ResponseAnyOfData) SetQueueId(v string)`

SetQueueId sets QueueId field to given value.

### HasQueueId

`func (o *CreatePost201ResponseAnyOfData) HasQueueId() bool`

HasQueueId returns a boolean if a field has been set.

### SetQueueIdNil

`func (o *CreatePost201ResponseAnyOfData) SetQueueIdNil(b bool)`

 SetQueueIdNil sets the value for QueueId to be an explicit nil

### UnsetQueueId
`func (o *CreatePost201ResponseAnyOfData) UnsetQueueId()`

UnsetQueueId ensures that no value is present for QueueId, not even an explicit nil
### GetRecycling

`func (o *CreatePost201ResponseAnyOfData) GetRecycling() CreatePostRequestRecycling`

GetRecycling returns the Recycling field if non-nil, zero value otherwise.

### GetRecyclingOk

`func (o *CreatePost201ResponseAnyOfData) GetRecyclingOk() (*CreatePostRequestRecycling, bool)`

GetRecyclingOk returns a tuple with the Recycling field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecycling

`func (o *CreatePost201ResponseAnyOfData) SetRecycling(v CreatePostRequestRecycling)`

SetRecycling sets Recycling field to given value.

### HasRecycling

`func (o *CreatePost201ResponseAnyOfData) HasRecycling() bool`

HasRecycling returns a boolean if a field has been set.

### GetTargets

`func (o *CreatePost201ResponseAnyOfData) GetTargets() []ListPosts200ResponseAnyOfDataPostsInnerTargetsInner`

GetTargets returns the Targets field if non-nil, zero value otherwise.

### GetTargetsOk

`func (o *CreatePost201ResponseAnyOfData) GetTargetsOk() (*[]ListPosts200ResponseAnyOfDataPostsInnerTargetsInner, bool)`

GetTargetsOk returns a tuple with the Targets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargets

`func (o *CreatePost201ResponseAnyOfData) SetTargets(v []ListPosts200ResponseAnyOfDataPostsInnerTargetsInner)`

SetTargets sets Targets field to given value.


### GetCreatedAt

`func (o *CreatePost201ResponseAnyOfData) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *CreatePost201ResponseAnyOfData) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *CreatePost201ResponseAnyOfData) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### SetCreatedAtNil

`func (o *CreatePost201ResponseAnyOfData) SetCreatedAtNil(b bool)`

 SetCreatedAtNil sets the value for CreatedAt to be an explicit nil

### UnsetCreatedAt
`func (o *CreatePost201ResponseAnyOfData) UnsetCreatedAt()`

UnsetCreatedAt ensures that no value is present for CreatedAt, not even an explicit nil
### GetUpdatedAt

`func (o *CreatePost201ResponseAnyOfData) GetUpdatedAt() time.Time`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *CreatePost201ResponseAnyOfData) GetUpdatedAtOk() (*time.Time, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *CreatePost201ResponseAnyOfData) SetUpdatedAt(v time.Time)`

SetUpdatedAt sets UpdatedAt field to given value.


### SetUpdatedAtNil

`func (o *CreatePost201ResponseAnyOfData) SetUpdatedAtNil(b bool)`

 SetUpdatedAtNil sets the value for UpdatedAt to be an explicit nil

### UnsetUpdatedAt
`func (o *CreatePost201ResponseAnyOfData) UnsetUpdatedAt()`

UnsetUpdatedAt ensures that no value is present for UpdatedAt, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


