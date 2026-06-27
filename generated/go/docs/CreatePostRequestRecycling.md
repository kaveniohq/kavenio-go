# CreatePostRequestRecycling

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Enabled** | Pointer to **bool** |  | [optional] 
**Interval** | Pointer to **string** |  | [optional] 
**Frequency** | Pointer to **string** |  | [optional] 
**Every** | Pointer to **int32** |  | [optional] 
**MaxOccurrences** | Pointer to **int32** |  | [optional] 
**EndsAt** | Pointer to **time.Time** |  | [optional] 
**ExpiresAt** | Pointer to **time.Time** |  | [optional] 
**Until** | Pointer to **time.Time** |  | [optional] 
**EndDate** | Pointer to **time.Time** |  | [optional] 
**PreserveQueue** | Pointer to **bool** |  | [optional] 
**AllowDuplicateForRecycling** | Pointer to **bool** |  | [optional] 

## Methods

### NewCreatePostRequestRecycling

`func NewCreatePostRequestRecycling() *CreatePostRequestRecycling`

NewCreatePostRequestRecycling instantiates a new CreatePostRequestRecycling object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreatePostRequestRecyclingWithDefaults

`func NewCreatePostRequestRecyclingWithDefaults() *CreatePostRequestRecycling`

NewCreatePostRequestRecyclingWithDefaults instantiates a new CreatePostRequestRecycling object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetEnabled

`func (o *CreatePostRequestRecycling) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *CreatePostRequestRecycling) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *CreatePostRequestRecycling) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.

### HasEnabled

`func (o *CreatePostRequestRecycling) HasEnabled() bool`

HasEnabled returns a boolean if a field has been set.

### GetInterval

`func (o *CreatePostRequestRecycling) GetInterval() string`

GetInterval returns the Interval field if non-nil, zero value otherwise.

### GetIntervalOk

`func (o *CreatePostRequestRecycling) GetIntervalOk() (*string, bool)`

GetIntervalOk returns a tuple with the Interval field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInterval

`func (o *CreatePostRequestRecycling) SetInterval(v string)`

SetInterval sets Interval field to given value.

### HasInterval

`func (o *CreatePostRequestRecycling) HasInterval() bool`

HasInterval returns a boolean if a field has been set.

### GetFrequency

`func (o *CreatePostRequestRecycling) GetFrequency() string`

GetFrequency returns the Frequency field if non-nil, zero value otherwise.

### GetFrequencyOk

`func (o *CreatePostRequestRecycling) GetFrequencyOk() (*string, bool)`

GetFrequencyOk returns a tuple with the Frequency field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFrequency

`func (o *CreatePostRequestRecycling) SetFrequency(v string)`

SetFrequency sets Frequency field to given value.

### HasFrequency

`func (o *CreatePostRequestRecycling) HasFrequency() bool`

HasFrequency returns a boolean if a field has been set.

### GetEvery

`func (o *CreatePostRequestRecycling) GetEvery() int32`

GetEvery returns the Every field if non-nil, zero value otherwise.

### GetEveryOk

`func (o *CreatePostRequestRecycling) GetEveryOk() (*int32, bool)`

GetEveryOk returns a tuple with the Every field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEvery

`func (o *CreatePostRequestRecycling) SetEvery(v int32)`

SetEvery sets Every field to given value.

### HasEvery

`func (o *CreatePostRequestRecycling) HasEvery() bool`

HasEvery returns a boolean if a field has been set.

### GetMaxOccurrences

`func (o *CreatePostRequestRecycling) GetMaxOccurrences() int32`

GetMaxOccurrences returns the MaxOccurrences field if non-nil, zero value otherwise.

### GetMaxOccurrencesOk

`func (o *CreatePostRequestRecycling) GetMaxOccurrencesOk() (*int32, bool)`

GetMaxOccurrencesOk returns a tuple with the MaxOccurrences field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxOccurrences

`func (o *CreatePostRequestRecycling) SetMaxOccurrences(v int32)`

SetMaxOccurrences sets MaxOccurrences field to given value.

### HasMaxOccurrences

`func (o *CreatePostRequestRecycling) HasMaxOccurrences() bool`

HasMaxOccurrences returns a boolean if a field has been set.

### GetEndsAt

`func (o *CreatePostRequestRecycling) GetEndsAt() time.Time`

GetEndsAt returns the EndsAt field if non-nil, zero value otherwise.

### GetEndsAtOk

`func (o *CreatePostRequestRecycling) GetEndsAtOk() (*time.Time, bool)`

GetEndsAtOk returns a tuple with the EndsAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndsAt

`func (o *CreatePostRequestRecycling) SetEndsAt(v time.Time)`

SetEndsAt sets EndsAt field to given value.

### HasEndsAt

`func (o *CreatePostRequestRecycling) HasEndsAt() bool`

HasEndsAt returns a boolean if a field has been set.

### GetExpiresAt

`func (o *CreatePostRequestRecycling) GetExpiresAt() time.Time`

GetExpiresAt returns the ExpiresAt field if non-nil, zero value otherwise.

### GetExpiresAtOk

`func (o *CreatePostRequestRecycling) GetExpiresAtOk() (*time.Time, bool)`

GetExpiresAtOk returns a tuple with the ExpiresAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiresAt

`func (o *CreatePostRequestRecycling) SetExpiresAt(v time.Time)`

SetExpiresAt sets ExpiresAt field to given value.

### HasExpiresAt

`func (o *CreatePostRequestRecycling) HasExpiresAt() bool`

HasExpiresAt returns a boolean if a field has been set.

### GetUntil

`func (o *CreatePostRequestRecycling) GetUntil() time.Time`

GetUntil returns the Until field if non-nil, zero value otherwise.

### GetUntilOk

`func (o *CreatePostRequestRecycling) GetUntilOk() (*time.Time, bool)`

GetUntilOk returns a tuple with the Until field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUntil

`func (o *CreatePostRequestRecycling) SetUntil(v time.Time)`

SetUntil sets Until field to given value.

### HasUntil

`func (o *CreatePostRequestRecycling) HasUntil() bool`

HasUntil returns a boolean if a field has been set.

### GetEndDate

`func (o *CreatePostRequestRecycling) GetEndDate() time.Time`

GetEndDate returns the EndDate field if non-nil, zero value otherwise.

### GetEndDateOk

`func (o *CreatePostRequestRecycling) GetEndDateOk() (*time.Time, bool)`

GetEndDateOk returns a tuple with the EndDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndDate

`func (o *CreatePostRequestRecycling) SetEndDate(v time.Time)`

SetEndDate sets EndDate field to given value.

### HasEndDate

`func (o *CreatePostRequestRecycling) HasEndDate() bool`

HasEndDate returns a boolean if a field has been set.

### GetPreserveQueue

`func (o *CreatePostRequestRecycling) GetPreserveQueue() bool`

GetPreserveQueue returns the PreserveQueue field if non-nil, zero value otherwise.

### GetPreserveQueueOk

`func (o *CreatePostRequestRecycling) GetPreserveQueueOk() (*bool, bool)`

GetPreserveQueueOk returns a tuple with the PreserveQueue field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreserveQueue

`func (o *CreatePostRequestRecycling) SetPreserveQueue(v bool)`

SetPreserveQueue sets PreserveQueue field to given value.

### HasPreserveQueue

`func (o *CreatePostRequestRecycling) HasPreserveQueue() bool`

HasPreserveQueue returns a boolean if a field has been set.

### GetAllowDuplicateForRecycling

`func (o *CreatePostRequestRecycling) GetAllowDuplicateForRecycling() bool`

GetAllowDuplicateForRecycling returns the AllowDuplicateForRecycling field if non-nil, zero value otherwise.

### GetAllowDuplicateForRecyclingOk

`func (o *CreatePostRequestRecycling) GetAllowDuplicateForRecyclingOk() (*bool, bool)`

GetAllowDuplicateForRecyclingOk returns a tuple with the AllowDuplicateForRecycling field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAllowDuplicateForRecycling

`func (o *CreatePostRequestRecycling) SetAllowDuplicateForRecycling(v bool)`

SetAllowDuplicateForRecycling sets AllowDuplicateForRecycling field to given value.

### HasAllowDuplicateForRecycling

`func (o *CreatePostRequestRecycling) HasAllowDuplicateForRecycling() bool`

HasAllowDuplicateForRecycling returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


