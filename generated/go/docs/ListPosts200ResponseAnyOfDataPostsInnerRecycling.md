# ListPosts200ResponseAnyOfDataPostsInnerRecycling

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Enabled** | Pointer to **bool** |  | [optional] 
**Interval** | Pointer to **string** |  | [optional] 
**Frequency** | Pointer to **string** |  | [optional] 
**Every** | Pointer to **int32** |  | [optional] 
**MaxOccurrences** | Pointer to **int32** |  | [optional] 
**EndsAt** | Pointer to **NullableTime** |  | [optional] 
**ExpiresAt** | Pointer to **NullableTime** |  | [optional] 
**Until** | Pointer to **NullableTime** |  | [optional] 
**EndDate** | Pointer to **NullableTime** |  | [optional] 
**PreserveQueue** | Pointer to **bool** |  | [optional] 
**AllowDuplicateForRecycling** | Pointer to **bool** |  | [optional] 

## Methods

### NewListPosts200ResponseAnyOfDataPostsInnerRecycling

`func NewListPosts200ResponseAnyOfDataPostsInnerRecycling() *ListPosts200ResponseAnyOfDataPostsInnerRecycling`

NewListPosts200ResponseAnyOfDataPostsInnerRecycling instantiates a new ListPosts200ResponseAnyOfDataPostsInnerRecycling object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListPosts200ResponseAnyOfDataPostsInnerRecyclingWithDefaults

`func NewListPosts200ResponseAnyOfDataPostsInnerRecyclingWithDefaults() *ListPosts200ResponseAnyOfDataPostsInnerRecycling`

NewListPosts200ResponseAnyOfDataPostsInnerRecyclingWithDefaults instantiates a new ListPosts200ResponseAnyOfDataPostsInnerRecycling object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEnabled

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.

### HasEnabled

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) HasEnabled() bool`

HasEnabled returns a boolean if a field has been set.

### GetInterval

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) GetInterval() string`

GetInterval returns the Interval field if non-nil, zero value otherwise.

### GetIntervalOk

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) GetIntervalOk() (*string, bool)`

GetIntervalOk returns a tuple with the Interval field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInterval

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) SetInterval(v string)`

SetInterval sets Interval field to given value.

### HasInterval

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) HasInterval() bool`

HasInterval returns a boolean if a field has been set.

### GetFrequency

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) GetFrequency() string`

GetFrequency returns the Frequency field if non-nil, zero value otherwise.

### GetFrequencyOk

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) GetFrequencyOk() (*string, bool)`

GetFrequencyOk returns a tuple with the Frequency field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFrequency

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) SetFrequency(v string)`

SetFrequency sets Frequency field to given value.

### HasFrequency

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) HasFrequency() bool`

HasFrequency returns a boolean if a field has been set.

### GetEvery

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) GetEvery() int32`

GetEvery returns the Every field if non-nil, zero value otherwise.

### GetEveryOk

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) GetEveryOk() (*int32, bool)`

GetEveryOk returns a tuple with the Every field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEvery

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) SetEvery(v int32)`

SetEvery sets Every field to given value.

### HasEvery

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) HasEvery() bool`

HasEvery returns a boolean if a field has been set.

### GetMaxOccurrences

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) GetMaxOccurrences() int32`

GetMaxOccurrences returns the MaxOccurrences field if non-nil, zero value otherwise.

### GetMaxOccurrencesOk

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) GetMaxOccurrencesOk() (*int32, bool)`

GetMaxOccurrencesOk returns a tuple with the MaxOccurrences field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxOccurrences

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) SetMaxOccurrences(v int32)`

SetMaxOccurrences sets MaxOccurrences field to given value.

### HasMaxOccurrences

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) HasMaxOccurrences() bool`

HasMaxOccurrences returns a boolean if a field has been set.

### GetEndsAt

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) GetEndsAt() time.Time`

GetEndsAt returns the EndsAt field if non-nil, zero value otherwise.

### GetEndsAtOk

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) GetEndsAtOk() (*time.Time, bool)`

GetEndsAtOk returns a tuple with the EndsAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndsAt

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) SetEndsAt(v time.Time)`

SetEndsAt sets EndsAt field to given value.

### HasEndsAt

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) HasEndsAt() bool`

HasEndsAt returns a boolean if a field has been set.

### SetEndsAtNil

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) SetEndsAtNil(b bool)`

 SetEndsAtNil sets the value for EndsAt to be an explicit nil

### UnsetEndsAt
`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) UnsetEndsAt()`

UnsetEndsAt ensures that no value is present for EndsAt, not even an explicit nil
### GetExpiresAt

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) GetExpiresAt() time.Time`

GetExpiresAt returns the ExpiresAt field if non-nil, zero value otherwise.

### GetExpiresAtOk

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) GetExpiresAtOk() (*time.Time, bool)`

GetExpiresAtOk returns a tuple with the ExpiresAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiresAt

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) SetExpiresAt(v time.Time)`

SetExpiresAt sets ExpiresAt field to given value.

### HasExpiresAt

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) HasExpiresAt() bool`

HasExpiresAt returns a boolean if a field has been set.

### SetExpiresAtNil

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) SetExpiresAtNil(b bool)`

 SetExpiresAtNil sets the value for ExpiresAt to be an explicit nil

### UnsetExpiresAt
`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) UnsetExpiresAt()`

UnsetExpiresAt ensures that no value is present for ExpiresAt, not even an explicit nil
### GetUntil

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) GetUntil() time.Time`

GetUntil returns the Until field if non-nil, zero value otherwise.

### GetUntilOk

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) GetUntilOk() (*time.Time, bool)`

GetUntilOk returns a tuple with the Until field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUntil

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) SetUntil(v time.Time)`

SetUntil sets Until field to given value.

### HasUntil

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) HasUntil() bool`

HasUntil returns a boolean if a field has been set.

### SetUntilNil

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) SetUntilNil(b bool)`

 SetUntilNil sets the value for Until to be an explicit nil

### UnsetUntil
`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) UnsetUntil()`

UnsetUntil ensures that no value is present for Until, not even an explicit nil
### GetEndDate

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) GetEndDate() time.Time`

GetEndDate returns the EndDate field if non-nil, zero value otherwise.

### GetEndDateOk

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) GetEndDateOk() (*time.Time, bool)`

GetEndDateOk returns a tuple with the EndDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndDate

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) SetEndDate(v time.Time)`

SetEndDate sets EndDate field to given value.

### HasEndDate

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) HasEndDate() bool`

HasEndDate returns a boolean if a field has been set.

### SetEndDateNil

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) SetEndDateNil(b bool)`

 SetEndDateNil sets the value for EndDate to be an explicit nil

### UnsetEndDate
`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) UnsetEndDate()`

UnsetEndDate ensures that no value is present for EndDate, not even an explicit nil
### GetPreserveQueue

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) GetPreserveQueue() bool`

GetPreserveQueue returns the PreserveQueue field if non-nil, zero value otherwise.

### GetPreserveQueueOk

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) GetPreserveQueueOk() (*bool, bool)`

GetPreserveQueueOk returns a tuple with the PreserveQueue field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreserveQueue

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) SetPreserveQueue(v bool)`

SetPreserveQueue sets PreserveQueue field to given value.

### HasPreserveQueue

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) HasPreserveQueue() bool`

HasPreserveQueue returns a boolean if a field has been set.

### GetAllowDuplicateForRecycling

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) GetAllowDuplicateForRecycling() bool`

GetAllowDuplicateForRecycling returns the AllowDuplicateForRecycling field if non-nil, zero value otherwise.

### GetAllowDuplicateForRecyclingOk

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) GetAllowDuplicateForRecyclingOk() (*bool, bool)`

GetAllowDuplicateForRecyclingOk returns a tuple with the AllowDuplicateForRecycling field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAllowDuplicateForRecycling

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) SetAllowDuplicateForRecycling(v bool)`

SetAllowDuplicateForRecycling sets AllowDuplicateForRecycling field to given value.

### HasAllowDuplicateForRecycling

`func (o *ListPosts200ResponseAnyOfDataPostsInnerRecycling) HasAllowDuplicateForRecycling() bool`

HasAllowDuplicateForRecycling returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


