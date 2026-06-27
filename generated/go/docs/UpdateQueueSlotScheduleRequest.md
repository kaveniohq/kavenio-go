# UpdateQueueSlotScheduleRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ProfileId** | **NullableString** |  | 
**QueueId** | **NullableString** |  | 
**Name** | Pointer to **string** |  | [optional] 
**Timezone** | Pointer to **string** |  | [optional] 
**Active** | Pointer to **bool** |  | [optional] 
**IsDefault** | Pointer to **bool** |  | [optional] 
**Slots** | Pointer to [**[]UpdateQueueSlotScheduleRequestSlotsInner**](UpdateQueueSlotScheduleRequestSlotsInner.md) |  | [optional] 

## Methods

### NewUpdateQueueSlotScheduleRequest

`func NewUpdateQueueSlotScheduleRequest(profileId NullableString, queueId NullableString, ) *UpdateQueueSlotScheduleRequest`

NewUpdateQueueSlotScheduleRequest instantiates a new UpdateQueueSlotScheduleRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateQueueSlotScheduleRequestWithDefaults

`func NewUpdateQueueSlotScheduleRequestWithDefaults() *UpdateQueueSlotScheduleRequest`

NewUpdateQueueSlotScheduleRequestWithDefaults instantiates a new UpdateQueueSlotScheduleRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetProfileId

`func (o *UpdateQueueSlotScheduleRequest) GetProfileId() string`

GetProfileId returns the ProfileId field if non-nil, zero value otherwise.

### GetProfileIdOk

`func (o *UpdateQueueSlotScheduleRequest) GetProfileIdOk() (*string, bool)`

GetProfileIdOk returns a tuple with the ProfileId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProfileId

`func (o *UpdateQueueSlotScheduleRequest) SetProfileId(v string)`

SetProfileId sets ProfileId field to given value.


### SetProfileIdNil

`func (o *UpdateQueueSlotScheduleRequest) SetProfileIdNil(b bool)`

 SetProfileIdNil sets the value for ProfileId to be an explicit nil

### UnsetProfileId
`func (o *UpdateQueueSlotScheduleRequest) UnsetProfileId()`

UnsetProfileId ensures that no value is present for ProfileId, not even an explicit nil
### GetQueueId

`func (o *UpdateQueueSlotScheduleRequest) GetQueueId() string`

GetQueueId returns the QueueId field if non-nil, zero value otherwise.

### GetQueueIdOk

`func (o *UpdateQueueSlotScheduleRequest) GetQueueIdOk() (*string, bool)`

GetQueueIdOk returns a tuple with the QueueId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQueueId

`func (o *UpdateQueueSlotScheduleRequest) SetQueueId(v string)`

SetQueueId sets QueueId field to given value.


### SetQueueIdNil

`func (o *UpdateQueueSlotScheduleRequest) SetQueueIdNil(b bool)`

 SetQueueIdNil sets the value for QueueId to be an explicit nil

### UnsetQueueId
`func (o *UpdateQueueSlotScheduleRequest) UnsetQueueId()`

UnsetQueueId ensures that no value is present for QueueId, not even an explicit nil
### GetName

`func (o *UpdateQueueSlotScheduleRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *UpdateQueueSlotScheduleRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *UpdateQueueSlotScheduleRequest) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *UpdateQueueSlotScheduleRequest) HasName() bool`

HasName returns a boolean if a field has been set.

### GetTimezone

`func (o *UpdateQueueSlotScheduleRequest) GetTimezone() string`

GetTimezone returns the Timezone field if non-nil, zero value otherwise.

### GetTimezoneOk

`func (o *UpdateQueueSlotScheduleRequest) GetTimezoneOk() (*string, bool)`

GetTimezoneOk returns a tuple with the Timezone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimezone

`func (o *UpdateQueueSlotScheduleRequest) SetTimezone(v string)`

SetTimezone sets Timezone field to given value.

### HasTimezone

`func (o *UpdateQueueSlotScheduleRequest) HasTimezone() bool`

HasTimezone returns a boolean if a field has been set.

### GetActive

`func (o *UpdateQueueSlotScheduleRequest) GetActive() bool`

GetActive returns the Active field if non-nil, zero value otherwise.

### GetActiveOk

`func (o *UpdateQueueSlotScheduleRequest) GetActiveOk() (*bool, bool)`

GetActiveOk returns a tuple with the Active field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActive

`func (o *UpdateQueueSlotScheduleRequest) SetActive(v bool)`

SetActive sets Active field to given value.

### HasActive

`func (o *UpdateQueueSlotScheduleRequest) HasActive() bool`

HasActive returns a boolean if a field has been set.

### GetIsDefault

`func (o *UpdateQueueSlotScheduleRequest) GetIsDefault() bool`

GetIsDefault returns the IsDefault field if non-nil, zero value otherwise.

### GetIsDefaultOk

`func (o *UpdateQueueSlotScheduleRequest) GetIsDefaultOk() (*bool, bool)`

GetIsDefaultOk returns a tuple with the IsDefault field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsDefault

`func (o *UpdateQueueSlotScheduleRequest) SetIsDefault(v bool)`

SetIsDefault sets IsDefault field to given value.

### HasIsDefault

`func (o *UpdateQueueSlotScheduleRequest) HasIsDefault() bool`

HasIsDefault returns a boolean if a field has been set.

### GetSlots

`func (o *UpdateQueueSlotScheduleRequest) GetSlots() []UpdateQueueSlotScheduleRequestSlotsInner`

GetSlots returns the Slots field if non-nil, zero value otherwise.

### GetSlotsOk

`func (o *UpdateQueueSlotScheduleRequest) GetSlotsOk() (*[]UpdateQueueSlotScheduleRequestSlotsInner, bool)`

GetSlotsOk returns a tuple with the Slots field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSlots

`func (o *UpdateQueueSlotScheduleRequest) SetSlots(v []UpdateQueueSlotScheduleRequestSlotsInner)`

SetSlots sets Slots field to given value.

### HasSlots

`func (o *UpdateQueueSlotScheduleRequest) HasSlots() bool`

HasSlots returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


