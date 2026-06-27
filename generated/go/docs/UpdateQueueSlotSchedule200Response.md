# UpdateQueueSlotSchedule200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Ok** | **bool** |  | 
**Data** | [**ListQueueSlots200ResponseAnyOfDataQueuesInner**](ListQueueSlots200ResponseAnyOfDataQueuesInner.md) |  | 
**Error** | [**ListProfiles401ResponseError**](ListProfiles401ResponseError.md) |  | 

## Methods

### NewUpdateQueueSlotSchedule200Response

`func NewUpdateQueueSlotSchedule200Response(ok bool, data ListQueueSlots200ResponseAnyOfDataQueuesInner, error_ ListProfiles401ResponseError, ) *UpdateQueueSlotSchedule200Response`

NewUpdateQueueSlotSchedule200Response instantiates a new UpdateQueueSlotSchedule200Response object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateQueueSlotSchedule200ResponseWithDefaults

`func NewUpdateQueueSlotSchedule200ResponseWithDefaults() *UpdateQueueSlotSchedule200Response`

NewUpdateQueueSlotSchedule200ResponseWithDefaults instantiates a new UpdateQueueSlotSchedule200Response object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetOk

`func (o *UpdateQueueSlotSchedule200Response) GetOk() bool`

GetOk returns the Ok field if non-nil, zero value otherwise.

### GetOkOk

`func (o *UpdateQueueSlotSchedule200Response) GetOkOk() (*bool, bool)`

GetOkOk returns a tuple with the Ok field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOk

`func (o *UpdateQueueSlotSchedule200Response) SetOk(v bool)`

SetOk sets Ok field to given value.


### GetData

`func (o *UpdateQueueSlotSchedule200Response) GetData() ListQueueSlots200ResponseAnyOfDataQueuesInner`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *UpdateQueueSlotSchedule200Response) GetDataOk() (*ListQueueSlots200ResponseAnyOfDataQueuesInner, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *UpdateQueueSlotSchedule200Response) SetData(v ListQueueSlots200ResponseAnyOfDataQueuesInner)`

SetData sets Data field to given value.


### GetError

`func (o *UpdateQueueSlotSchedule200Response) GetError() ListProfiles401ResponseError`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *UpdateQueueSlotSchedule200Response) GetErrorOk() (*ListProfiles401ResponseError, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *UpdateQueueSlotSchedule200Response) SetError(v ListProfiles401ResponseError)`

SetError sets Error field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


