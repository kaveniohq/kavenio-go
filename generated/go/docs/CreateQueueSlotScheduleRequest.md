# CreateQueueSlotScheduleRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ProfileId** | **NullableString** |  | 
**Name** | **string** |  | 
**Timezone** | **string** |  | 
**Active** | Pointer to **bool** |  | [optional] 
**IsDefault** | Pointer to **bool** |  | [optional] 
**Slots** | Pointer to [**[]UpdateQueueSlotScheduleRequestSlotsInner**](UpdateQueueSlotScheduleRequestSlotsInner.md) |  | [optional] [default to {}]

## Methods

### NewCreateQueueSlotScheduleRequest

`func NewCreateQueueSlotScheduleRequest(profileId NullableString, name string, timezone string, ) *CreateQueueSlotScheduleRequest`

NewCreateQueueSlotScheduleRequest instantiates a new CreateQueueSlotScheduleRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateQueueSlotScheduleRequestWithDefaults

`func NewCreateQueueSlotScheduleRequestWithDefaults() *CreateQueueSlotScheduleRequest`

NewCreateQueueSlotScheduleRequestWithDefaults instantiates a new CreateQueueSlotScheduleRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetProfileId

`func (o *CreateQueueSlotScheduleRequest) GetProfileId() string`

GetProfileId returns the ProfileId field if non-nil, zero value otherwise.

### GetProfileIdOk

`func (o *CreateQueueSlotScheduleRequest) GetProfileIdOk() (*string, bool)`

GetProfileIdOk returns a tuple with the ProfileId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProfileId

`func (o *CreateQueueSlotScheduleRequest) SetProfileId(v string)`

SetProfileId sets ProfileId field to given value.


### SetProfileIdNil

`func (o *CreateQueueSlotScheduleRequest) SetProfileIdNil(b bool)`

 SetProfileIdNil sets the value for ProfileId to be an explicit nil

### UnsetProfileId
`func (o *CreateQueueSlotScheduleRequest) UnsetProfileId()`

UnsetProfileId ensures that no value is present for ProfileId, not even an explicit nil
### GetName

`func (o *CreateQueueSlotScheduleRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *CreateQueueSlotScheduleRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *CreateQueueSlotScheduleRequest) SetName(v string)`

SetName sets Name field to given value.


### GetTimezone

`func (o *CreateQueueSlotScheduleRequest) GetTimezone() string`

GetTimezone returns the Timezone field if non-nil, zero value otherwise.

### GetTimezoneOk

`func (o *CreateQueueSlotScheduleRequest) GetTimezoneOk() (*string, bool)`

GetTimezoneOk returns a tuple with the Timezone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimezone

`func (o *CreateQueueSlotScheduleRequest) SetTimezone(v string)`

SetTimezone sets Timezone field to given value.


### GetActive

`func (o *CreateQueueSlotScheduleRequest) GetActive() bool`

GetActive returns the Active field if non-nil, zero value otherwise.

### GetActiveOk

`func (o *CreateQueueSlotScheduleRequest) GetActiveOk() (*bool, bool)`

GetActiveOk returns a tuple with the Active field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActive

`func (o *CreateQueueSlotScheduleRequest) SetActive(v bool)`

SetActive sets Active field to given value.

### HasActive

`func (o *CreateQueueSlotScheduleRequest) HasActive() bool`

HasActive returns a boolean if a field has been set.

### GetIsDefault

`func (o *CreateQueueSlotScheduleRequest) GetIsDefault() bool`

GetIsDefault returns the IsDefault field if non-nil, zero value otherwise.

### GetIsDefaultOk

`func (o *CreateQueueSlotScheduleRequest) GetIsDefaultOk() (*bool, bool)`

GetIsDefaultOk returns a tuple with the IsDefault field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsDefault

`func (o *CreateQueueSlotScheduleRequest) SetIsDefault(v bool)`

SetIsDefault sets IsDefault field to given value.

### HasIsDefault

`func (o *CreateQueueSlotScheduleRequest) HasIsDefault() bool`

HasIsDefault returns a boolean if a field has been set.

### GetSlots

`func (o *CreateQueueSlotScheduleRequest) GetSlots() []UpdateQueueSlotScheduleRequestSlotsInner`

GetSlots returns the Slots field if non-nil, zero value otherwise.

### GetSlotsOk

`func (o *CreateQueueSlotScheduleRequest) GetSlotsOk() (*[]UpdateQueueSlotScheduleRequestSlotsInner, bool)`

GetSlotsOk returns a tuple with the Slots field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSlots

`func (o *CreateQueueSlotScheduleRequest) SetSlots(v []UpdateQueueSlotScheduleRequestSlotsInner)`

SetSlots sets Slots field to given value.

### HasSlots

`func (o *CreateQueueSlotScheduleRequest) HasSlots() bool`

HasSlots returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


