# ListQueueSlots200ResponseAnyOfDataQueuesInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **NullableString** |  | 
**ProfileId** | **NullableString** |  | 
**Name** | **string** |  | 
**Timezone** | **string** |  | 
**Active** | **bool** |  | 
**IsDefault** | **bool** |  | 
**Slots** | [**[]ListQueueSlots200ResponseAnyOfDataQueuesInnerSlotsInner**](ListQueueSlots200ResponseAnyOfDataQueuesInnerSlotsInner.md) |  | 
**CreatedAt** | **string** |  | 
**UpdatedAt** | **string** |  | 

## Methods

### NewListQueueSlots200ResponseAnyOfDataQueuesInner

`func NewListQueueSlots200ResponseAnyOfDataQueuesInner(id NullableString, profileId NullableString, name string, timezone string, active bool, isDefault bool, slots []ListQueueSlots200ResponseAnyOfDataQueuesInnerSlotsInner, createdAt string, updatedAt string, ) *ListQueueSlots200ResponseAnyOfDataQueuesInner`

NewListQueueSlots200ResponseAnyOfDataQueuesInner instantiates a new ListQueueSlots200ResponseAnyOfDataQueuesInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListQueueSlots200ResponseAnyOfDataQueuesInnerWithDefaults

`func NewListQueueSlots200ResponseAnyOfDataQueuesInnerWithDefaults() *ListQueueSlots200ResponseAnyOfDataQueuesInner`

NewListQueueSlots200ResponseAnyOfDataQueuesInnerWithDefaults instantiates a new ListQueueSlots200ResponseAnyOfDataQueuesInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInner) SetId(v string)`

SetId sets Id field to given value.


### SetIdNil

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInner) SetIdNil(b bool)`

 SetIdNil sets the value for Id to be an explicit nil

### UnsetId
`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInner) UnsetId()`

UnsetId ensures that no value is present for Id, not even an explicit nil
### GetProfileId

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInner) GetProfileId() string`

GetProfileId returns the ProfileId field if non-nil, zero value otherwise.

### GetProfileIdOk

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInner) GetProfileIdOk() (*string, bool)`

GetProfileIdOk returns a tuple with the ProfileId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProfileId

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInner) SetProfileId(v string)`

SetProfileId sets ProfileId field to given value.


### SetProfileIdNil

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInner) SetProfileIdNil(b bool)`

 SetProfileIdNil sets the value for ProfileId to be an explicit nil

### UnsetProfileId
`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInner) UnsetProfileId()`

UnsetProfileId ensures that no value is present for ProfileId, not even an explicit nil
### GetName

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInner) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInner) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInner) SetName(v string)`

SetName sets Name field to given value.


### GetTimezone

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInner) GetTimezone() string`

GetTimezone returns the Timezone field if non-nil, zero value otherwise.

### GetTimezoneOk

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInner) GetTimezoneOk() (*string, bool)`

GetTimezoneOk returns a tuple with the Timezone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimezone

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInner) SetTimezone(v string)`

SetTimezone sets Timezone field to given value.


### GetActive

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInner) GetActive() bool`

GetActive returns the Active field if non-nil, zero value otherwise.

### GetActiveOk

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInner) GetActiveOk() (*bool, bool)`

GetActiveOk returns a tuple with the Active field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActive

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInner) SetActive(v bool)`

SetActive sets Active field to given value.


### GetIsDefault

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInner) GetIsDefault() bool`

GetIsDefault returns the IsDefault field if non-nil, zero value otherwise.

### GetIsDefaultOk

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInner) GetIsDefaultOk() (*bool, bool)`

GetIsDefaultOk returns a tuple with the IsDefault field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsDefault

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInner) SetIsDefault(v bool)`

SetIsDefault sets IsDefault field to given value.


### GetSlots

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInner) GetSlots() []ListQueueSlots200ResponseAnyOfDataQueuesInnerSlotsInner`

GetSlots returns the Slots field if non-nil, zero value otherwise.

### GetSlotsOk

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInner) GetSlotsOk() (*[]ListQueueSlots200ResponseAnyOfDataQueuesInnerSlotsInner, bool)`

GetSlotsOk returns a tuple with the Slots field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSlots

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInner) SetSlots(v []ListQueueSlots200ResponseAnyOfDataQueuesInnerSlotsInner)`

SetSlots sets Slots field to given value.


### GetCreatedAt

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInner) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInner) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInner) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.


### GetUpdatedAt

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInner) GetUpdatedAt() string`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInner) GetUpdatedAtOk() (*string, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *ListQueueSlots200ResponseAnyOfDataQueuesInner) SetUpdatedAt(v string)`

SetUpdatedAt sets UpdatedAt field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


