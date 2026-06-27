# UpdateQueueSlotScheduleRequestSlotsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DayOfWeek** | **int32** |  | 
**Time** | **string** |  | 
**Timezone** | **string** |  | 
**Active** | Pointer to **bool** |  | [optional] 

## Methods

### NewUpdateQueueSlotScheduleRequestSlotsInner

`func NewUpdateQueueSlotScheduleRequestSlotsInner(dayOfWeek int32, time string, timezone string, ) *UpdateQueueSlotScheduleRequestSlotsInner`

NewUpdateQueueSlotScheduleRequestSlotsInner instantiates a new UpdateQueueSlotScheduleRequestSlotsInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateQueueSlotScheduleRequestSlotsInnerWithDefaults

`func NewUpdateQueueSlotScheduleRequestSlotsInnerWithDefaults() *UpdateQueueSlotScheduleRequestSlotsInner`

NewUpdateQueueSlotScheduleRequestSlotsInnerWithDefaults instantiates a new UpdateQueueSlotScheduleRequestSlotsInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDayOfWeek

`func (o *UpdateQueueSlotScheduleRequestSlotsInner) GetDayOfWeek() int32`

GetDayOfWeek returns the DayOfWeek field if non-nil, zero value otherwise.

### GetDayOfWeekOk

`func (o *UpdateQueueSlotScheduleRequestSlotsInner) GetDayOfWeekOk() (*int32, bool)`

GetDayOfWeekOk returns a tuple with the DayOfWeek field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDayOfWeek

`func (o *UpdateQueueSlotScheduleRequestSlotsInner) SetDayOfWeek(v int32)`

SetDayOfWeek sets DayOfWeek field to given value.


### GetTime

`func (o *UpdateQueueSlotScheduleRequestSlotsInner) GetTime() string`

GetTime returns the Time field if non-nil, zero value otherwise.

### GetTimeOk

`func (o *UpdateQueueSlotScheduleRequestSlotsInner) GetTimeOk() (*string, bool)`

GetTimeOk returns a tuple with the Time field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTime

`func (o *UpdateQueueSlotScheduleRequestSlotsInner) SetTime(v string)`

SetTime sets Time field to given value.


### GetTimezone

`func (o *UpdateQueueSlotScheduleRequestSlotsInner) GetTimezone() string`

GetTimezone returns the Timezone field if non-nil, zero value otherwise.

### GetTimezoneOk

`func (o *UpdateQueueSlotScheduleRequestSlotsInner) GetTimezoneOk() (*string, bool)`

GetTimezoneOk returns a tuple with the Timezone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimezone

`func (o *UpdateQueueSlotScheduleRequestSlotsInner) SetTimezone(v string)`

SetTimezone sets Timezone field to given value.


### GetActive

`func (o *UpdateQueueSlotScheduleRequestSlotsInner) GetActive() bool`

GetActive returns the Active field if non-nil, zero value otherwise.

### GetActiveOk

`func (o *UpdateQueueSlotScheduleRequestSlotsInner) GetActiveOk() (*bool, bool)`

GetActiveOk returns a tuple with the Active field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActive

`func (o *UpdateQueueSlotScheduleRequestSlotsInner) SetActive(v bool)`

SetActive sets Active field to given value.

### HasActive

`func (o *UpdateQueueSlotScheduleRequestSlotsInner) HasActive() bool`

HasActive returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


