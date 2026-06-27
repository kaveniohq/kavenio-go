# ListQueueSlots200ResponseAnyOfDataQueuesInnerSlotsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **NullableString** |  | [optional] 
**QueueId** | Pointer to **NullableString** |  | [optional] 
**DayOfWeek** | **int32** |  | 
**Time** | **string** |  | 
**Timezone** | **string** |  | 
**Active** | Pointer to **bool** |  | [optional] 

## Methods

### NewListQueueSlots200ResponseAnyOfDataQueuesInnerSlotsInner

`func NewListQueueSlots200ResponseAnyOfDataQueuesInnerSlotsInner(dayOfWeek int32, time string, timezone string, ) *ListQueueSlots200ResponseAnyOfDataQueuesInnerSlotsInner`

NewListQueueSlots200ResponseAnyOfDataQueuesInnerSlotsInner instantiates a new ListQueueSlots200ResponseAnyOfDataQueuesInnerSlotsInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListQueueSlots200ResponseAnyOfDataQueuesInnerSlotsInnerWithDefaults

`func NewListQueueSlots200ResponseAnyOfDataQueuesInnerSlotsInnerWithDefaults() *ListQueueSlots200ResponseAnyOfDataQueuesInnerSlotsInner`

NewListQueueSlots200ResponseAnyOfDataQueuesInnerSlotsInnerWithDefaults instantiates a new ListQueueSlots200ResponseAnyOfDataQueuesInnerSlotsInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInnerSlotsInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInnerSlotsInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInnerSlotsInner) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInnerSlotsInner) HasId() bool`

HasId returns a boolean if a field has been set.

### SetIdNil

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInnerSlotsInner) SetIdNil(b bool)`

 SetIdNil sets the value for Id to be an explicit nil

### UnsetId
`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInnerSlotsInner) UnsetId()`

UnsetId ensures that no value is present for Id, not even an explicit nil
### GetQueueId

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInnerSlotsInner) GetQueueId() string`

GetQueueId returns the QueueId field if non-nil, zero value otherwise.

### GetQueueIdOk

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInnerSlotsInner) GetQueueIdOk() (*string, bool)`

GetQueueIdOk returns a tuple with the QueueId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQueueId

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInnerSlotsInner) SetQueueId(v string)`

SetQueueId sets QueueId field to given value.

### HasQueueId

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInnerSlotsInner) HasQueueId() bool`

HasQueueId returns a boolean if a field has been set.

### SetQueueIdNil

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInnerSlotsInner) SetQueueIdNil(b bool)`

 SetQueueIdNil sets the value for QueueId to be an explicit nil

### UnsetQueueId
`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInnerSlotsInner) UnsetQueueId()`

UnsetQueueId ensures that no value is present for QueueId, not even an explicit nil
### GetDayOfWeek

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInnerSlotsInner) GetDayOfWeek() int32`

GetDayOfWeek returns the DayOfWeek field if non-nil, zero value otherwise.

### GetDayOfWeekOk

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInnerSlotsInner) GetDayOfWeekOk() (*int32, bool)`

GetDayOfWeekOk returns a tuple with the DayOfWeek field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDayOfWeek

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInnerSlotsInner) SetDayOfWeek(v int32)`

SetDayOfWeek sets DayOfWeek field to given value.


### GetTime

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInnerSlotsInner) GetTime() string`

GetTime returns the Time field if non-nil, zero value otherwise.

### GetTimeOk

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInnerSlotsInner) GetTimeOk() (*string, bool)`

GetTimeOk returns a tuple with the Time field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTime

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInnerSlotsInner) SetTime(v string)`

SetTime sets Time field to given value.


### GetTimezone

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInnerSlotsInner) GetTimezone() string`

GetTimezone returns the Timezone field if non-nil, zero value otherwise.

### GetTimezoneOk

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInnerSlotsInner) GetTimezoneOk() (*string, bool)`

GetTimezoneOk returns a tuple with the Timezone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimezone

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInnerSlotsInner) SetTimezone(v string)`

SetTimezone sets Timezone field to given value.


### GetActive

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInnerSlotsInner) GetActive() bool`

GetActive returns the Active field if non-nil, zero value otherwise.

### GetActiveOk

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInnerSlotsInner) GetActiveOk() (*bool, bool)`

GetActiveOk returns a tuple with the Active field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActive

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInnerSlotsInner) SetActive(v bool)`

SetActive sets Active field to given value.

### HasActive

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInnerSlotsInner) HasActive() bool`

HasActive returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


