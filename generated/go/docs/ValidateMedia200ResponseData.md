# ValidateMedia200ResponseData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Valid** | **bool** |  | 
**Url** | **string** |  | 
**Error** | Pointer to **string** |  | [optional] 
**ContentType** | Pointer to **string** |  | [optional] 
**Size** | Pointer to **NullableInt32** |  | [optional] 
**SizeFormatted** | Pointer to **string** |  | [optional] 
**Type** | **string** |  | 
**PlatformLimits** | Pointer to [**map[string]ValidateMedia200ResponseDataPlatformLimitsValue**](ValidateMedia200ResponseDataPlatformLimitsValue.md) |  | [optional] 

## Methods

### NewValidateMedia200ResponseData

`func NewValidateMedia200ResponseData(valid bool, url string, type_ string, ) *ValidateMedia200ResponseData`

NewValidateMedia200ResponseData instantiates a new ValidateMedia200ResponseData object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewValidateMedia200ResponseDataWithDefaults

`func NewValidateMedia200ResponseDataWithDefaults() *ValidateMedia200ResponseData`

NewValidateMedia200ResponseDataWithDefaults instantiates a new ValidateMedia200ResponseData object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetValid

`func (o *ValidateMedia200ResponseData) GetValid() bool`

GetValid returns the Valid field if non-nil, zero value otherwise.

### GetValidOk

`func (o *ValidateMedia200ResponseData) GetValidOk() (*bool, bool)`

GetValidOk returns a tuple with the Valid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValid

`func (o *ValidateMedia200ResponseData) SetValid(v bool)`

SetValid sets Valid field to given value.


### GetUrl

`func (o *ValidateMedia200ResponseData) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *ValidateMedia200ResponseData) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *ValidateMedia200ResponseData) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetError

`func (o *ValidateMedia200ResponseData) GetError() string`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *ValidateMedia200ResponseData) GetErrorOk() (*string, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *ValidateMedia200ResponseData) SetError(v string)`

SetError sets Error field to given value.

### HasError

`func (o *ValidateMedia200ResponseData) HasError() bool`

HasError returns a boolean if a field has been set.

### GetContentType

`func (o *ValidateMedia200ResponseData) GetContentType() string`

GetContentType returns the ContentType field if non-nil, zero value otherwise.

### GetContentTypeOk

`func (o *ValidateMedia200ResponseData) GetContentTypeOk() (*string, bool)`

GetContentTypeOk returns a tuple with the ContentType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContentType

`func (o *ValidateMedia200ResponseData) SetContentType(v string)`

SetContentType sets ContentType field to given value.

### HasContentType

`func (o *ValidateMedia200ResponseData) HasContentType() bool`

HasContentType returns a boolean if a field has been set.

### GetSize

`func (o *ValidateMedia200ResponseData) GetSize() int32`

GetSize returns the Size field if non-nil, zero value otherwise.

### GetSizeOk

`func (o *ValidateMedia200ResponseData) GetSizeOk() (*int32, bool)`

GetSizeOk returns a tuple with the Size field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSize

`func (o *ValidateMedia200ResponseData) SetSize(v int32)`

SetSize sets Size field to given value.

### HasSize

`func (o *ValidateMedia200ResponseData) HasSize() bool`

HasSize returns a boolean if a field has been set.

### SetSizeNil

`func (o *ValidateMedia200ResponseData) SetSizeNil(b bool)`

 SetSizeNil sets the value for Size to be an explicit nil

### UnsetSize
`func (o *ValidateMedia200ResponseData) UnsetSize()`

UnsetSize ensures that no value is present for Size, not even an explicit nil
### GetSizeFormatted

`func (o *ValidateMedia200ResponseData) GetSizeFormatted() string`

GetSizeFormatted returns the SizeFormatted field if non-nil, zero value otherwise.

### GetSizeFormattedOk

`func (o *ValidateMedia200ResponseData) GetSizeFormattedOk() (*string, bool)`

GetSizeFormattedOk returns a tuple with the SizeFormatted field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSizeFormatted

`func (o *ValidateMedia200ResponseData) SetSizeFormatted(v string)`

SetSizeFormatted sets SizeFormatted field to given value.

### HasSizeFormatted

`func (o *ValidateMedia200ResponseData) HasSizeFormatted() bool`

HasSizeFormatted returns a boolean if a field has been set.

### GetType

`func (o *ValidateMedia200ResponseData) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *ValidateMedia200ResponseData) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *ValidateMedia200ResponseData) SetType(v string)`

SetType sets Type field to given value.


### GetPlatformLimits

`func (o *ValidateMedia200ResponseData) GetPlatformLimits() map[string]ValidateMedia200ResponseDataPlatformLimitsValue`

GetPlatformLimits returns the PlatformLimits field if non-nil, zero value otherwise.

### GetPlatformLimitsOk

`func (o *ValidateMedia200ResponseData) GetPlatformLimitsOk() (*map[string]ValidateMedia200ResponseDataPlatformLimitsValue, bool)`

GetPlatformLimitsOk returns a tuple with the PlatformLimits field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlatformLimits

`func (o *ValidateMedia200ResponseData) SetPlatformLimits(v map[string]ValidateMedia200ResponseDataPlatformLimitsValue)`

SetPlatformLimits sets PlatformLimits field to given value.

### HasPlatformLimits

`func (o *ValidateMedia200ResponseData) HasPlatformLimits() bool`

HasPlatformLimits returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


