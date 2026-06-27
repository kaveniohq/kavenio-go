# CreateMediaPresignRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Filename** | **string** |  | 
**ContentType** | **string** |  | 
**Size** | Pointer to **int32** |  | [optional] 

## Methods

### NewCreateMediaPresignRequest

`func NewCreateMediaPresignRequest(filename string, contentType string, ) *CreateMediaPresignRequest`

NewCreateMediaPresignRequest instantiates a new CreateMediaPresignRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateMediaPresignRequestWithDefaults

`func NewCreateMediaPresignRequestWithDefaults() *CreateMediaPresignRequest`

NewCreateMediaPresignRequestWithDefaults instantiates a new CreateMediaPresignRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetFilename

`func (o *CreateMediaPresignRequest) GetFilename() string`

GetFilename returns the Filename field if non-nil, zero value otherwise.

### GetFilenameOk

`func (o *CreateMediaPresignRequest) GetFilenameOk() (*string, bool)`

GetFilenameOk returns a tuple with the Filename field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilename

`func (o *CreateMediaPresignRequest) SetFilename(v string)`

SetFilename sets Filename field to given value.


### GetContentType

`func (o *CreateMediaPresignRequest) GetContentType() string`

GetContentType returns the ContentType field if non-nil, zero value otherwise.

### GetContentTypeOk

`func (o *CreateMediaPresignRequest) GetContentTypeOk() (*string, bool)`

GetContentTypeOk returns a tuple with the ContentType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContentType

`func (o *CreateMediaPresignRequest) SetContentType(v string)`

SetContentType sets ContentType field to given value.


### GetSize

`func (o *CreateMediaPresignRequest) GetSize() int32`

GetSize returns the Size field if non-nil, zero value otherwise.

### GetSizeOk

`func (o *CreateMediaPresignRequest) GetSizeOk() (*int32, bool)`

GetSizeOk returns a tuple with the Size field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSize

`func (o *CreateMediaPresignRequest) SetSize(v int32)`

SetSize sets Size field to given value.

### HasSize

`func (o *CreateMediaPresignRequest) HasSize() bool`

HasSize returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


