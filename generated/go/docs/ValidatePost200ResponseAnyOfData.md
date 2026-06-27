# ValidatePost200ResponseAnyOfData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Valid** | **bool** |  | 
**Message** | Pointer to **string** |  | [optional] 
**Errors** | Pointer to [**[]ValidatePost200ResponseAnyOfDataErrorsInner**](ValidatePost200ResponseAnyOfDataErrorsInner.md) |  | [optional] 
**Warnings** | Pointer to [**[]ValidatePost200ResponseAnyOfDataWarningsInner**](ValidatePost200ResponseAnyOfDataWarningsInner.md) |  | [optional] 

## Methods

### NewValidatePost200ResponseAnyOfData

`func NewValidatePost200ResponseAnyOfData(valid bool, ) *ValidatePost200ResponseAnyOfData`

NewValidatePost200ResponseAnyOfData instantiates a new ValidatePost200ResponseAnyOfData object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewValidatePost200ResponseAnyOfDataWithDefaults

`func NewValidatePost200ResponseAnyOfDataWithDefaults() *ValidatePost200ResponseAnyOfData`

NewValidatePost200ResponseAnyOfDataWithDefaults instantiates a new ValidatePost200ResponseAnyOfData object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetValid

`func (o *ValidatePost200ResponseAnyOfData) GetValid() bool`

GetValid returns the Valid field if non-nil, zero value otherwise.

### GetValidOk

`func (o *ValidatePost200ResponseAnyOfData) GetValidOk() (*bool, bool)`

GetValidOk returns a tuple with the Valid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValid

`func (o *ValidatePost200ResponseAnyOfData) SetValid(v bool)`

SetValid sets Valid field to given value.


### GetMessage

`func (o *ValidatePost200ResponseAnyOfData) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *ValidatePost200ResponseAnyOfData) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *ValidatePost200ResponseAnyOfData) SetMessage(v string)`

SetMessage sets Message field to given value.

### HasMessage

`func (o *ValidatePost200ResponseAnyOfData) HasMessage() bool`

HasMessage returns a boolean if a field has been set.

### GetErrors

`func (o *ValidatePost200ResponseAnyOfData) GetErrors() []ValidatePost200ResponseAnyOfDataErrorsInner`

GetErrors returns the Errors field if non-nil, zero value otherwise.

### GetErrorsOk

`func (o *ValidatePost200ResponseAnyOfData) GetErrorsOk() (*[]ValidatePost200ResponseAnyOfDataErrorsInner, bool)`

GetErrorsOk returns a tuple with the Errors field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetErrors

`func (o *ValidatePost200ResponseAnyOfData) SetErrors(v []ValidatePost200ResponseAnyOfDataErrorsInner)`

SetErrors sets Errors field to given value.

### HasErrors

`func (o *ValidatePost200ResponseAnyOfData) HasErrors() bool`

HasErrors returns a boolean if a field has been set.

### GetWarnings

`func (o *ValidatePost200ResponseAnyOfData) GetWarnings() []ValidatePost200ResponseAnyOfDataWarningsInner`

GetWarnings returns the Warnings field if non-nil, zero value otherwise.

### GetWarningsOk

`func (o *ValidatePost200ResponseAnyOfData) GetWarningsOk() (*[]ValidatePost200ResponseAnyOfDataWarningsInner, bool)`

GetWarningsOk returns a tuple with the Warnings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWarnings

`func (o *ValidatePost200ResponseAnyOfData) SetWarnings(v []ValidatePost200ResponseAnyOfDataWarningsInner)`

SetWarnings sets Warnings field to given value.

### HasWarnings

`func (o *ValidatePost200ResponseAnyOfData) HasWarnings() bool`

HasWarnings returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


