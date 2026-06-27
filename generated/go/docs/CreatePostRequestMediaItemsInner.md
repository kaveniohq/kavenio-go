# CreatePostRequestMediaItemsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** |  | 
**Url** | **string** |  | 
**Title** | Pointer to **string** |  | [optional] 
**AltText** | Pointer to **string** |  | [optional] 
**Filename** | Pointer to **string** |  | [optional] 
**Size** | Pointer to **int32** |  | [optional] 
**MimeType** | Pointer to **string** |  | [optional] 
**Thumbnail** | Pointer to **string** |  | [optional] 
**DurationMs** | Pointer to **int32** |  | [optional] 
**DurationSeconds** | Pointer to **float32** |  | [optional] 
**Width** | Pointer to **int32** |  | [optional] 
**Height** | Pointer to **int32** |  | [optional] 
**FrameRate** | Pointer to **float32** |  | [optional] 
**FrameCount** | Pointer to **int32** |  | [optional] 

## Methods

### NewCreatePostRequestMediaItemsInner

`func NewCreatePostRequestMediaItemsInner(type_ string, url string, ) *CreatePostRequestMediaItemsInner`

NewCreatePostRequestMediaItemsInner instantiates a new CreatePostRequestMediaItemsInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreatePostRequestMediaItemsInnerWithDefaults

`func NewCreatePostRequestMediaItemsInnerWithDefaults() *CreatePostRequestMediaItemsInner`

NewCreatePostRequestMediaItemsInnerWithDefaults instantiates a new CreatePostRequestMediaItemsInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *CreatePostRequestMediaItemsInner) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *CreatePostRequestMediaItemsInner) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *CreatePostRequestMediaItemsInner) SetType(v string)`

SetType sets Type field to given value.


### GetUrl

`func (o *CreatePostRequestMediaItemsInner) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *CreatePostRequestMediaItemsInner) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *CreatePostRequestMediaItemsInner) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetTitle

`func (o *CreatePostRequestMediaItemsInner) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *CreatePostRequestMediaItemsInner) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *CreatePostRequestMediaItemsInner) SetTitle(v string)`

SetTitle sets Title field to given value.

### HasTitle

`func (o *CreatePostRequestMediaItemsInner) HasTitle() bool`

HasTitle returns a boolean if a field has been set.

### GetAltText

`func (o *CreatePostRequestMediaItemsInner) GetAltText() string`

GetAltText returns the AltText field if non-nil, zero value otherwise.

### GetAltTextOk

`func (o *CreatePostRequestMediaItemsInner) GetAltTextOk() (*string, bool)`

GetAltTextOk returns a tuple with the AltText field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAltText

`func (o *CreatePostRequestMediaItemsInner) SetAltText(v string)`

SetAltText sets AltText field to given value.

### HasAltText

`func (o *CreatePostRequestMediaItemsInner) HasAltText() bool`

HasAltText returns a boolean if a field has been set.

### GetFilename

`func (o *CreatePostRequestMediaItemsInner) GetFilename() string`

GetFilename returns the Filename field if non-nil, zero value otherwise.

### GetFilenameOk

`func (o *CreatePostRequestMediaItemsInner) GetFilenameOk() (*string, bool)`

GetFilenameOk returns a tuple with the Filename field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilename

`func (o *CreatePostRequestMediaItemsInner) SetFilename(v string)`

SetFilename sets Filename field to given value.

### HasFilename

`func (o *CreatePostRequestMediaItemsInner) HasFilename() bool`

HasFilename returns a boolean if a field has been set.

### GetSize

`func (o *CreatePostRequestMediaItemsInner) GetSize() int32`

GetSize returns the Size field if non-nil, zero value otherwise.

### GetSizeOk

`func (o *CreatePostRequestMediaItemsInner) GetSizeOk() (*int32, bool)`

GetSizeOk returns a tuple with the Size field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSize

`func (o *CreatePostRequestMediaItemsInner) SetSize(v int32)`

SetSize sets Size field to given value.

### HasSize

`func (o *CreatePostRequestMediaItemsInner) HasSize() bool`

HasSize returns a boolean if a field has been set.

### GetMimeType

`func (o *CreatePostRequestMediaItemsInner) GetMimeType() string`

GetMimeType returns the MimeType field if non-nil, zero value otherwise.

### GetMimeTypeOk

`func (o *CreatePostRequestMediaItemsInner) GetMimeTypeOk() (*string, bool)`

GetMimeTypeOk returns a tuple with the MimeType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMimeType

`func (o *CreatePostRequestMediaItemsInner) SetMimeType(v string)`

SetMimeType sets MimeType field to given value.

### HasMimeType

`func (o *CreatePostRequestMediaItemsInner) HasMimeType() bool`

HasMimeType returns a boolean if a field has been set.

### GetThumbnail

`func (o *CreatePostRequestMediaItemsInner) GetThumbnail() string`

GetThumbnail returns the Thumbnail field if non-nil, zero value otherwise.

### GetThumbnailOk

`func (o *CreatePostRequestMediaItemsInner) GetThumbnailOk() (*string, bool)`

GetThumbnailOk returns a tuple with the Thumbnail field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetThumbnail

`func (o *CreatePostRequestMediaItemsInner) SetThumbnail(v string)`

SetThumbnail sets Thumbnail field to given value.

### HasThumbnail

`func (o *CreatePostRequestMediaItemsInner) HasThumbnail() bool`

HasThumbnail returns a boolean if a field has been set.

### GetDurationMs

`func (o *CreatePostRequestMediaItemsInner) GetDurationMs() int32`

GetDurationMs returns the DurationMs field if non-nil, zero value otherwise.

### GetDurationMsOk

`func (o *CreatePostRequestMediaItemsInner) GetDurationMsOk() (*int32, bool)`

GetDurationMsOk returns a tuple with the DurationMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDurationMs

`func (o *CreatePostRequestMediaItemsInner) SetDurationMs(v int32)`

SetDurationMs sets DurationMs field to given value.

### HasDurationMs

`func (o *CreatePostRequestMediaItemsInner) HasDurationMs() bool`

HasDurationMs returns a boolean if a field has been set.

### GetDurationSeconds

`func (o *CreatePostRequestMediaItemsInner) GetDurationSeconds() float32`

GetDurationSeconds returns the DurationSeconds field if non-nil, zero value otherwise.

### GetDurationSecondsOk

`func (o *CreatePostRequestMediaItemsInner) GetDurationSecondsOk() (*float32, bool)`

GetDurationSecondsOk returns a tuple with the DurationSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDurationSeconds

`func (o *CreatePostRequestMediaItemsInner) SetDurationSeconds(v float32)`

SetDurationSeconds sets DurationSeconds field to given value.

### HasDurationSeconds

`func (o *CreatePostRequestMediaItemsInner) HasDurationSeconds() bool`

HasDurationSeconds returns a boolean if a field has been set.

### GetWidth

`func (o *CreatePostRequestMediaItemsInner) GetWidth() int32`

GetWidth returns the Width field if non-nil, zero value otherwise.

### GetWidthOk

`func (o *CreatePostRequestMediaItemsInner) GetWidthOk() (*int32, bool)`

GetWidthOk returns a tuple with the Width field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWidth

`func (o *CreatePostRequestMediaItemsInner) SetWidth(v int32)`

SetWidth sets Width field to given value.

### HasWidth

`func (o *CreatePostRequestMediaItemsInner) HasWidth() bool`

HasWidth returns a boolean if a field has been set.

### GetHeight

`func (o *CreatePostRequestMediaItemsInner) GetHeight() int32`

GetHeight returns the Height field if non-nil, zero value otherwise.

### GetHeightOk

`func (o *CreatePostRequestMediaItemsInner) GetHeightOk() (*int32, bool)`

GetHeightOk returns a tuple with the Height field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHeight

`func (o *CreatePostRequestMediaItemsInner) SetHeight(v int32)`

SetHeight sets Height field to given value.

### HasHeight

`func (o *CreatePostRequestMediaItemsInner) HasHeight() bool`

HasHeight returns a boolean if a field has been set.

### GetFrameRate

`func (o *CreatePostRequestMediaItemsInner) GetFrameRate() float32`

GetFrameRate returns the FrameRate field if non-nil, zero value otherwise.

### GetFrameRateOk

`func (o *CreatePostRequestMediaItemsInner) GetFrameRateOk() (*float32, bool)`

GetFrameRateOk returns a tuple with the FrameRate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFrameRate

`func (o *CreatePostRequestMediaItemsInner) SetFrameRate(v float32)`

SetFrameRate sets FrameRate field to given value.

### HasFrameRate

`func (o *CreatePostRequestMediaItemsInner) HasFrameRate() bool`

HasFrameRate returns a boolean if a field has been set.

### GetFrameCount

`func (o *CreatePostRequestMediaItemsInner) GetFrameCount() int32`

GetFrameCount returns the FrameCount field if non-nil, zero value otherwise.

### GetFrameCountOk

`func (o *CreatePostRequestMediaItemsInner) GetFrameCountOk() (*int32, bool)`

GetFrameCountOk returns a tuple with the FrameCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFrameCount

`func (o *CreatePostRequestMediaItemsInner) SetFrameCount(v int32)`

SetFrameCount sets FrameCount field to given value.

### HasFrameCount

`func (o *CreatePostRequestMediaItemsInner) HasFrameCount() bool`

HasFrameCount returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


