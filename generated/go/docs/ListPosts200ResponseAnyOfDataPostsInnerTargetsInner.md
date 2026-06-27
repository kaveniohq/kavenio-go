# ListPosts200ResponseAnyOfDataPostsInnerTargetsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **NullableString** |  | 
**PostId** | **NullableString** |  | 
**Platform** | **string** |  | 
**AccountId** | Pointer to **NullableString** |  | [optional] 
**Status** | **string** |  | 
**CustomContent** | Pointer to **string** |  | [optional] 
**CustomMedia** | Pointer to [**[]ListPosts200ResponseAnyOfDataPostsInnerMediaItemsInner**](ListPosts200ResponseAnyOfDataPostsInnerMediaItemsInner.md) |  | [optional] 
**ScheduledFor** | Pointer to **NullableTime** |  | [optional] 
**PlatformSpecificData** | Pointer to [**ListPosts200ResponseAnyOfDataPostsInnerTargetsInnerPlatformSpecificData**](ListPosts200ResponseAnyOfDataPostsInnerTargetsInnerPlatformSpecificData.md) |  | [optional] 
**PlatformPostId** | Pointer to **string** |  | [optional] 
**NativeUrl** | Pointer to **string** |  | [optional] 
**Error** | Pointer to **string** |  | [optional] 
**CreatedAt** | **NullableTime** |  | 
**UpdatedAt** | **NullableTime** |  | 

## Methods

### NewListPosts200ResponseAnyOfDataPostsInnerTargetsInner

`func NewListPosts200ResponseAnyOfDataPostsInnerTargetsInner(id NullableString, postId NullableString, platform string, status string, createdAt NullableTime, updatedAt NullableTime, ) *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner`

NewListPosts200ResponseAnyOfDataPostsInnerTargetsInner instantiates a new ListPosts200ResponseAnyOfDataPostsInnerTargetsInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListPosts200ResponseAnyOfDataPostsInnerTargetsInnerWithDefaults

`func NewListPosts200ResponseAnyOfDataPostsInnerTargetsInnerWithDefaults() *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner`

NewListPosts200ResponseAnyOfDataPostsInnerTargetsInnerWithDefaults instantiates a new ListPosts200ResponseAnyOfDataPostsInnerTargetsInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) SetId(v string)`

SetId sets Id field to given value.


### SetIdNil

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) SetIdNil(b bool)`

 SetIdNil sets the value for Id to be an explicit nil

### UnsetId
`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) UnsetId()`

UnsetId ensures that no value is present for Id, not even an explicit nil
### GetPostId

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) GetPostId() string`

GetPostId returns the PostId field if non-nil, zero value otherwise.

### GetPostIdOk

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) GetPostIdOk() (*string, bool)`

GetPostIdOk returns a tuple with the PostId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPostId

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) SetPostId(v string)`

SetPostId sets PostId field to given value.


### SetPostIdNil

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) SetPostIdNil(b bool)`

 SetPostIdNil sets the value for PostId to be an explicit nil

### UnsetPostId
`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) UnsetPostId()`

UnsetPostId ensures that no value is present for PostId, not even an explicit nil
### GetPlatform

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) GetPlatform() string`

GetPlatform returns the Platform field if non-nil, zero value otherwise.

### GetPlatformOk

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) GetPlatformOk() (*string, bool)`

GetPlatformOk returns a tuple with the Platform field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlatform

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) SetPlatform(v string)`

SetPlatform sets Platform field to given value.


### GetAccountId

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) GetAccountId() string`

GetAccountId returns the AccountId field if non-nil, zero value otherwise.

### GetAccountIdOk

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) GetAccountIdOk() (*string, bool)`

GetAccountIdOk returns a tuple with the AccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountId

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) SetAccountId(v string)`

SetAccountId sets AccountId field to given value.

### HasAccountId

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) HasAccountId() bool`

HasAccountId returns a boolean if a field has been set.

### SetAccountIdNil

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) SetAccountIdNil(b bool)`

 SetAccountIdNil sets the value for AccountId to be an explicit nil

### UnsetAccountId
`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) UnsetAccountId()`

UnsetAccountId ensures that no value is present for AccountId, not even an explicit nil
### GetStatus

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetCustomContent

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) GetCustomContent() string`

GetCustomContent returns the CustomContent field if non-nil, zero value otherwise.

### GetCustomContentOk

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) GetCustomContentOk() (*string, bool)`

GetCustomContentOk returns a tuple with the CustomContent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomContent

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) SetCustomContent(v string)`

SetCustomContent sets CustomContent field to given value.

### HasCustomContent

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) HasCustomContent() bool`

HasCustomContent returns a boolean if a field has been set.

### GetCustomMedia

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) GetCustomMedia() []ListPosts200ResponseAnyOfDataPostsInnerMediaItemsInner`

GetCustomMedia returns the CustomMedia field if non-nil, zero value otherwise.

### GetCustomMediaOk

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) GetCustomMediaOk() (*[]ListPosts200ResponseAnyOfDataPostsInnerMediaItemsInner, bool)`

GetCustomMediaOk returns a tuple with the CustomMedia field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomMedia

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) SetCustomMedia(v []ListPosts200ResponseAnyOfDataPostsInnerMediaItemsInner)`

SetCustomMedia sets CustomMedia field to given value.

### HasCustomMedia

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) HasCustomMedia() bool`

HasCustomMedia returns a boolean if a field has been set.

### GetScheduledFor

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) GetScheduledFor() time.Time`

GetScheduledFor returns the ScheduledFor field if non-nil, zero value otherwise.

### GetScheduledForOk

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) GetScheduledForOk() (*time.Time, bool)`

GetScheduledForOk returns a tuple with the ScheduledFor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScheduledFor

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) SetScheduledFor(v time.Time)`

SetScheduledFor sets ScheduledFor field to given value.

### HasScheduledFor

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) HasScheduledFor() bool`

HasScheduledFor returns a boolean if a field has been set.

### SetScheduledForNil

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) SetScheduledForNil(b bool)`

 SetScheduledForNil sets the value for ScheduledFor to be an explicit nil

### UnsetScheduledFor
`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) UnsetScheduledFor()`

UnsetScheduledFor ensures that no value is present for ScheduledFor, not even an explicit nil
### GetPlatformSpecificData

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) GetPlatformSpecificData() ListPosts200ResponseAnyOfDataPostsInnerTargetsInnerPlatformSpecificData`

GetPlatformSpecificData returns the PlatformSpecificData field if non-nil, zero value otherwise.

### GetPlatformSpecificDataOk

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) GetPlatformSpecificDataOk() (*ListPosts200ResponseAnyOfDataPostsInnerTargetsInnerPlatformSpecificData, bool)`

GetPlatformSpecificDataOk returns a tuple with the PlatformSpecificData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlatformSpecificData

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) SetPlatformSpecificData(v ListPosts200ResponseAnyOfDataPostsInnerTargetsInnerPlatformSpecificData)`

SetPlatformSpecificData sets PlatformSpecificData field to given value.

### HasPlatformSpecificData

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) HasPlatformSpecificData() bool`

HasPlatformSpecificData returns a boolean if a field has been set.

### GetPlatformPostId

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) GetPlatformPostId() string`

GetPlatformPostId returns the PlatformPostId field if non-nil, zero value otherwise.

### GetPlatformPostIdOk

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) GetPlatformPostIdOk() (*string, bool)`

GetPlatformPostIdOk returns a tuple with the PlatformPostId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlatformPostId

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) SetPlatformPostId(v string)`

SetPlatformPostId sets PlatformPostId field to given value.

### HasPlatformPostId

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) HasPlatformPostId() bool`

HasPlatformPostId returns a boolean if a field has been set.

### GetNativeUrl

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) GetNativeUrl() string`

GetNativeUrl returns the NativeUrl field if non-nil, zero value otherwise.

### GetNativeUrlOk

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) GetNativeUrlOk() (*string, bool)`

GetNativeUrlOk returns a tuple with the NativeUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNativeUrl

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) SetNativeUrl(v string)`

SetNativeUrl sets NativeUrl field to given value.

### HasNativeUrl

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) HasNativeUrl() bool`

HasNativeUrl returns a boolean if a field has been set.

### GetError

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) GetError() string`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) GetErrorOk() (*string, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) SetError(v string)`

SetError sets Error field to given value.

### HasError

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) HasError() bool`

HasError returns a boolean if a field has been set.

### GetCreatedAt

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### SetCreatedAtNil

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) SetCreatedAtNil(b bool)`

 SetCreatedAtNil sets the value for CreatedAt to be an explicit nil

### UnsetCreatedAt
`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) UnsetCreatedAt()`

UnsetCreatedAt ensures that no value is present for CreatedAt, not even an explicit nil
### GetUpdatedAt

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) GetUpdatedAt() time.Time`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) GetUpdatedAtOk() (*time.Time, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) SetUpdatedAt(v time.Time)`

SetUpdatedAt sets UpdatedAt field to given value.


### SetUpdatedAtNil

`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) SetUpdatedAtNil(b bool)`

 SetUpdatedAtNil sets the value for UpdatedAt to be an explicit nil

### UnsetUpdatedAt
`func (o *ListPosts200ResponseAnyOfDataPostsInnerTargetsInner) UnsetUpdatedAt()`

UnsetUpdatedAt ensures that no value is present for UpdatedAt, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


