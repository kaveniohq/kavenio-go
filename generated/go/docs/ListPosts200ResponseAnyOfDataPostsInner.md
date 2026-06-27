# ListPosts200ResponseAnyOfDataPostsInner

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
**Recycling** | Pointer to [**ListPosts200ResponseAnyOfDataPostsInnerRecycling**](ListPosts200ResponseAnyOfDataPostsInnerRecycling.md) |  | [optional] 
**Targets** | [**[]ListPosts200ResponseAnyOfDataPostsInnerTargetsInner**](ListPosts200ResponseAnyOfDataPostsInnerTargetsInner.md) |  | 
**CreatedAt** | **NullableTime** |  | 
**UpdatedAt** | **NullableTime** |  | 

## Methods

### NewListPosts200ResponseAnyOfDataPostsInner

`func NewListPosts200ResponseAnyOfDataPostsInner(id NullableString, organizationId string, createdBy string, status string, mediaItems []ListPosts200ResponseAnyOfDataPostsInnerMediaItemsInner, tags []string, hashtags []string, mentions []string, metadata map[string]interface{}, crosspostingEnabled bool, targets []ListPosts200ResponseAnyOfDataPostsInnerTargetsInner, createdAt NullableTime, updatedAt NullableTime, ) *ListPosts200ResponseAnyOfDataPostsInner`

NewListPosts200ResponseAnyOfDataPostsInner instantiates a new ListPosts200ResponseAnyOfDataPostsInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListPosts200ResponseAnyOfDataPostsInnerWithDefaults

`func NewListPosts200ResponseAnyOfDataPostsInnerWithDefaults() *ListPosts200ResponseAnyOfDataPostsInner`

NewListPosts200ResponseAnyOfDataPostsInnerWithDefaults instantiates a new ListPosts200ResponseAnyOfDataPostsInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ListPosts200ResponseAnyOfDataPostsInner) SetId(v string)`

SetId sets Id field to given value.


### SetIdNil

`func (o *ListPosts200ResponseAnyOfDataPostsInner) SetIdNil(b bool)`

 SetIdNil sets the value for Id to be an explicit nil

### UnsetId
`func (o *ListPosts200ResponseAnyOfDataPostsInner) UnsetId()`

UnsetId ensures that no value is present for Id, not even an explicit nil
### GetOrganizationId

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetOrganizationId() string`

GetOrganizationId returns the OrganizationId field if non-nil, zero value otherwise.

### GetOrganizationIdOk

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetOrganizationIdOk() (*string, bool)`

GetOrganizationIdOk returns a tuple with the OrganizationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganizationId

`func (o *ListPosts200ResponseAnyOfDataPostsInner) SetOrganizationId(v string)`

SetOrganizationId sets OrganizationId field to given value.


### GetProfileId

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetProfileId() string`

GetProfileId returns the ProfileId field if non-nil, zero value otherwise.

### GetProfileIdOk

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetProfileIdOk() (*string, bool)`

GetProfileIdOk returns a tuple with the ProfileId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProfileId

`func (o *ListPosts200ResponseAnyOfDataPostsInner) SetProfileId(v string)`

SetProfileId sets ProfileId field to given value.

### HasProfileId

`func (o *ListPosts200ResponseAnyOfDataPostsInner) HasProfileId() bool`

HasProfileId returns a boolean if a field has been set.

### SetProfileIdNil

`func (o *ListPosts200ResponseAnyOfDataPostsInner) SetProfileIdNil(b bool)`

 SetProfileIdNil sets the value for ProfileId to be an explicit nil

### UnsetProfileId
`func (o *ListPosts200ResponseAnyOfDataPostsInner) UnsetProfileId()`

UnsetProfileId ensures that no value is present for ProfileId, not even an explicit nil
### GetCreatedBy

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetCreatedBy() string`

GetCreatedBy returns the CreatedBy field if non-nil, zero value otherwise.

### GetCreatedByOk

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetCreatedByOk() (*string, bool)`

GetCreatedByOk returns a tuple with the CreatedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedBy

`func (o *ListPosts200ResponseAnyOfDataPostsInner) SetCreatedBy(v string)`

SetCreatedBy sets CreatedBy field to given value.


### GetTitle

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *ListPosts200ResponseAnyOfDataPostsInner) SetTitle(v string)`

SetTitle sets Title field to given value.

### HasTitle

`func (o *ListPosts200ResponseAnyOfDataPostsInner) HasTitle() bool`

HasTitle returns a boolean if a field has been set.

### GetContent

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetContent() string`

GetContent returns the Content field if non-nil, zero value otherwise.

### GetContentOk

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetContentOk() (*string, bool)`

GetContentOk returns a tuple with the Content field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContent

`func (o *ListPosts200ResponseAnyOfDataPostsInner) SetContent(v string)`

SetContent sets Content field to given value.

### HasContent

`func (o *ListPosts200ResponseAnyOfDataPostsInner) HasContent() bool`

HasContent returns a boolean if a field has been set.

### GetStatus

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ListPosts200ResponseAnyOfDataPostsInner) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetScheduledFor

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetScheduledFor() time.Time`

GetScheduledFor returns the ScheduledFor field if non-nil, zero value otherwise.

### GetScheduledForOk

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetScheduledForOk() (*time.Time, bool)`

GetScheduledForOk returns a tuple with the ScheduledFor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScheduledFor

`func (o *ListPosts200ResponseAnyOfDataPostsInner) SetScheduledFor(v time.Time)`

SetScheduledFor sets ScheduledFor field to given value.

### HasScheduledFor

`func (o *ListPosts200ResponseAnyOfDataPostsInner) HasScheduledFor() bool`

HasScheduledFor returns a boolean if a field has been set.

### SetScheduledForNil

`func (o *ListPosts200ResponseAnyOfDataPostsInner) SetScheduledForNil(b bool)`

 SetScheduledForNil sets the value for ScheduledFor to be an explicit nil

### UnsetScheduledFor
`func (o *ListPosts200ResponseAnyOfDataPostsInner) UnsetScheduledFor()`

UnsetScheduledFor ensures that no value is present for ScheduledFor, not even an explicit nil
### GetPublishedAt

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetPublishedAt() time.Time`

GetPublishedAt returns the PublishedAt field if non-nil, zero value otherwise.

### GetPublishedAtOk

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetPublishedAtOk() (*time.Time, bool)`

GetPublishedAtOk returns a tuple with the PublishedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPublishedAt

`func (o *ListPosts200ResponseAnyOfDataPostsInner) SetPublishedAt(v time.Time)`

SetPublishedAt sets PublishedAt field to given value.

### HasPublishedAt

`func (o *ListPosts200ResponseAnyOfDataPostsInner) HasPublishedAt() bool`

HasPublishedAt returns a boolean if a field has been set.

### SetPublishedAtNil

`func (o *ListPosts200ResponseAnyOfDataPostsInner) SetPublishedAtNil(b bool)`

 SetPublishedAtNil sets the value for PublishedAt to be an explicit nil

### UnsetPublishedAt
`func (o *ListPosts200ResponseAnyOfDataPostsInner) UnsetPublishedAt()`

UnsetPublishedAt ensures that no value is present for PublishedAt, not even an explicit nil
### GetTimezone

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetTimezone() string`

GetTimezone returns the Timezone field if non-nil, zero value otherwise.

### GetTimezoneOk

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetTimezoneOk() (*string, bool)`

GetTimezoneOk returns a tuple with the Timezone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimezone

`func (o *ListPosts200ResponseAnyOfDataPostsInner) SetTimezone(v string)`

SetTimezone sets Timezone field to given value.

### HasTimezone

`func (o *ListPosts200ResponseAnyOfDataPostsInner) HasTimezone() bool`

HasTimezone returns a boolean if a field has been set.

### GetMediaItems

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetMediaItems() []ListPosts200ResponseAnyOfDataPostsInnerMediaItemsInner`

GetMediaItems returns the MediaItems field if non-nil, zero value otherwise.

### GetMediaItemsOk

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetMediaItemsOk() (*[]ListPosts200ResponseAnyOfDataPostsInnerMediaItemsInner, bool)`

GetMediaItemsOk returns a tuple with the MediaItems field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMediaItems

`func (o *ListPosts200ResponseAnyOfDataPostsInner) SetMediaItems(v []ListPosts200ResponseAnyOfDataPostsInnerMediaItemsInner)`

SetMediaItems sets MediaItems field to given value.


### GetTags

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetTags() []string`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetTagsOk() (*[]string, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *ListPosts200ResponseAnyOfDataPostsInner) SetTags(v []string)`

SetTags sets Tags field to given value.


### GetHashtags

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetHashtags() []string`

GetHashtags returns the Hashtags field if non-nil, zero value otherwise.

### GetHashtagsOk

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetHashtagsOk() (*[]string, bool)`

GetHashtagsOk returns a tuple with the Hashtags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHashtags

`func (o *ListPosts200ResponseAnyOfDataPostsInner) SetHashtags(v []string)`

SetHashtags sets Hashtags field to given value.


### GetMentions

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetMentions() []string`

GetMentions returns the Mentions field if non-nil, zero value otherwise.

### GetMentionsOk

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetMentionsOk() (*[]string, bool)`

GetMentionsOk returns a tuple with the Mentions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMentions

`func (o *ListPosts200ResponseAnyOfDataPostsInner) SetMentions(v []string)`

SetMentions sets Mentions field to given value.


### GetMetadata

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetMetadata() map[string]interface{}`

GetMetadata returns the Metadata field if non-nil, zero value otherwise.

### GetMetadataOk

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetMetadataOk() (*map[string]interface{}, bool)`

GetMetadataOk returns a tuple with the Metadata field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMetadata

`func (o *ListPosts200ResponseAnyOfDataPostsInner) SetMetadata(v map[string]interface{})`

SetMetadata sets Metadata field to given value.


### GetCrosspostingEnabled

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetCrosspostingEnabled() bool`

GetCrosspostingEnabled returns the CrosspostingEnabled field if non-nil, zero value otherwise.

### GetCrosspostingEnabledOk

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetCrosspostingEnabledOk() (*bool, bool)`

GetCrosspostingEnabledOk returns a tuple with the CrosspostingEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCrosspostingEnabled

`func (o *ListPosts200ResponseAnyOfDataPostsInner) SetCrosspostingEnabled(v bool)`

SetCrosspostingEnabled sets CrosspostingEnabled field to given value.


### GetQueuedFromProfile

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetQueuedFromProfile() string`

GetQueuedFromProfile returns the QueuedFromProfile field if non-nil, zero value otherwise.

### GetQueuedFromProfileOk

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetQueuedFromProfileOk() (*string, bool)`

GetQueuedFromProfileOk returns a tuple with the QueuedFromProfile field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQueuedFromProfile

`func (o *ListPosts200ResponseAnyOfDataPostsInner) SetQueuedFromProfile(v string)`

SetQueuedFromProfile sets QueuedFromProfile field to given value.

### HasQueuedFromProfile

`func (o *ListPosts200ResponseAnyOfDataPostsInner) HasQueuedFromProfile() bool`

HasQueuedFromProfile returns a boolean if a field has been set.

### SetQueuedFromProfileNil

`func (o *ListPosts200ResponseAnyOfDataPostsInner) SetQueuedFromProfileNil(b bool)`

 SetQueuedFromProfileNil sets the value for QueuedFromProfile to be an explicit nil

### UnsetQueuedFromProfile
`func (o *ListPosts200ResponseAnyOfDataPostsInner) UnsetQueuedFromProfile()`

UnsetQueuedFromProfile ensures that no value is present for QueuedFromProfile, not even an explicit nil
### GetQueueId

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetQueueId() string`

GetQueueId returns the QueueId field if non-nil, zero value otherwise.

### GetQueueIdOk

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetQueueIdOk() (*string, bool)`

GetQueueIdOk returns a tuple with the QueueId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQueueId

`func (o *ListPosts200ResponseAnyOfDataPostsInner) SetQueueId(v string)`

SetQueueId sets QueueId field to given value.

### HasQueueId

`func (o *ListPosts200ResponseAnyOfDataPostsInner) HasQueueId() bool`

HasQueueId returns a boolean if a field has been set.

### SetQueueIdNil

`func (o *ListPosts200ResponseAnyOfDataPostsInner) SetQueueIdNil(b bool)`

 SetQueueIdNil sets the value for QueueId to be an explicit nil

### UnsetQueueId
`func (o *ListPosts200ResponseAnyOfDataPostsInner) UnsetQueueId()`

UnsetQueueId ensures that no value is present for QueueId, not even an explicit nil
### GetRecycling

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetRecycling() ListPosts200ResponseAnyOfDataPostsInnerRecycling`

GetRecycling returns the Recycling field if non-nil, zero value otherwise.

### GetRecyclingOk

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetRecyclingOk() (*ListPosts200ResponseAnyOfDataPostsInnerRecycling, bool)`

GetRecyclingOk returns a tuple with the Recycling field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecycling

`func (o *ListPosts200ResponseAnyOfDataPostsInner) SetRecycling(v ListPosts200ResponseAnyOfDataPostsInnerRecycling)`

SetRecycling sets Recycling field to given value.

### HasRecycling

`func (o *ListPosts200ResponseAnyOfDataPostsInner) HasRecycling() bool`

HasRecycling returns a boolean if a field has been set.

### GetTargets

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetTargets() []ListPosts200ResponseAnyOfDataPostsInnerTargetsInner`

GetTargets returns the Targets field if non-nil, zero value otherwise.

### GetTargetsOk

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetTargetsOk() (*[]ListPosts200ResponseAnyOfDataPostsInnerTargetsInner, bool)`

GetTargetsOk returns a tuple with the Targets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargets

`func (o *ListPosts200ResponseAnyOfDataPostsInner) SetTargets(v []ListPosts200ResponseAnyOfDataPostsInnerTargetsInner)`

SetTargets sets Targets field to given value.


### GetCreatedAt

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *ListPosts200ResponseAnyOfDataPostsInner) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### SetCreatedAtNil

`func (o *ListPosts200ResponseAnyOfDataPostsInner) SetCreatedAtNil(b bool)`

 SetCreatedAtNil sets the value for CreatedAt to be an explicit nil

### UnsetCreatedAt
`func (o *ListPosts200ResponseAnyOfDataPostsInner) UnsetCreatedAt()`

UnsetCreatedAt ensures that no value is present for CreatedAt, not even an explicit nil
### GetUpdatedAt

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetUpdatedAt() time.Time`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *ListPosts200ResponseAnyOfDataPostsInner) GetUpdatedAtOk() (*time.Time, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *ListPosts200ResponseAnyOfDataPostsInner) SetUpdatedAt(v time.Time)`

SetUpdatedAt sets UpdatedAt field to given value.


### SetUpdatedAtNil

`func (o *ListPosts200ResponseAnyOfDataPostsInner) SetUpdatedAtNil(b bool)`

 SetUpdatedAtNil sets the value for UpdatedAt to be an explicit nil

### UnsetUpdatedAt
`func (o *ListPosts200ResponseAnyOfDataPostsInner) UnsetUpdatedAt()`

UnsetUpdatedAt ensures that no value is present for UpdatedAt, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


