# ListProfiles401ResponseError

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Code** | **string** |  | 
**Message** | **string** |  | 
**Details** | Pointer to **interface{}** |  | [optional] 

## Methods

### NewListProfiles401ResponseError

`func NewListProfiles401ResponseError(code string, message string, ) *ListProfiles401ResponseError`

NewListProfiles401ResponseError instantiates a new ListProfiles401ResponseError object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListProfiles401ResponseErrorWithDefaults

`func NewListProfiles401ResponseErrorWithDefaults() *ListProfiles401ResponseError`

NewListProfiles401ResponseErrorWithDefaults instantiates a new ListProfiles401ResponseError object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCode

`func (o *ListProfiles401ResponseError) GetCode() string`

GetCode returns the Code field if non-nil, zero value otherwise.

### GetCodeOk

`func (o *ListProfiles401ResponseError) GetCodeOk() (*string, bool)`

GetCodeOk returns a tuple with the Code field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCode

`func (o *ListProfiles401ResponseError) SetCode(v string)`

SetCode sets Code field to given value.


### GetMessage

`func (o *ListProfiles401ResponseError) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *ListProfiles401ResponseError) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *ListProfiles401ResponseError) SetMessage(v string)`

SetMessage sets Message field to given value.


### GetDetails

`func (o *ListProfiles401ResponseError) GetDetails() interface{}`

GetDetails returns the Details field if non-nil, zero value otherwise.

### GetDetailsOk

`func (o *ListProfiles401ResponseError) GetDetailsOk() (*interface{}, bool)`

GetDetailsOk returns a tuple with the Details field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDetails

`func (o *ListProfiles401ResponseError) SetDetails(v interface{})`

SetDetails sets Details field to given value.

### HasDetails

`func (o *ListProfiles401ResponseError) HasDetails() bool`

HasDetails returns a boolean if a field has been set.

### SetDetailsNil

`func (o *ListProfiles401ResponseError) SetDetailsNil(b bool)`

 SetDetailsNil sets the value for Details to be an explicit nil

### UnsetDetails
`func (o *ListProfiles401ResponseError) UnsetDetails()`

UnsetDetails ensures that no value is present for Details, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


