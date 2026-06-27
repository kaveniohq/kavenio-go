# ListYouTubeChannels200ResponseAnyOfData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccountId** | **NullableString** |  | 
**Channels** | [**[]ListYouTubeChannels200ResponseAnyOfDataChannelsInner**](ListYouTubeChannels200ResponseAnyOfDataChannelsInner.md) |  | 
**SelectedChannelId** | Pointer to **string** |  | [optional] 
**FetchedAt** | Pointer to **string** |  | [optional] 
**Readiness** | Pointer to [**ListFacebookPages200ResponseAnyOfDataReadiness**](ListFacebookPages200ResponseAnyOfDataReadiness.md) |  | [optional] 

## Methods

### NewListYouTubeChannels200ResponseAnyOfData

`func NewListYouTubeChannels200ResponseAnyOfData(accountId NullableString, channels []ListYouTubeChannels200ResponseAnyOfDataChannelsInner, ) *ListYouTubeChannels200ResponseAnyOfData`

NewListYouTubeChannels200ResponseAnyOfData instantiates a new ListYouTubeChannels200ResponseAnyOfData object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListYouTubeChannels200ResponseAnyOfDataWithDefaults

`func NewListYouTubeChannels200ResponseAnyOfDataWithDefaults() *ListYouTubeChannels200ResponseAnyOfData`

NewListYouTubeChannels200ResponseAnyOfDataWithDefaults instantiates a new ListYouTubeChannels200ResponseAnyOfData object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAccountId

`func (o *ListYouTubeChannels200ResponseAnyOfData) GetAccountId() string`

GetAccountId returns the AccountId field if non-nil, zero value otherwise.

### GetAccountIdOk

`func (o *ListYouTubeChannels200ResponseAnyOfData) GetAccountIdOk() (*string, bool)`

GetAccountIdOk returns a tuple with the AccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountId

`func (o *ListYouTubeChannels200ResponseAnyOfData) SetAccountId(v string)`

SetAccountId sets AccountId field to given value.


### SetAccountIdNil

`func (o *ListYouTubeChannels200ResponseAnyOfData) SetAccountIdNil(b bool)`

 SetAccountIdNil sets the value for AccountId to be an explicit nil

### UnsetAccountId
`func (o *ListYouTubeChannels200ResponseAnyOfData) UnsetAccountId()`

UnsetAccountId ensures that no value is present for AccountId, not even an explicit nil
### GetChannels

`func (o *ListYouTubeChannels200ResponseAnyOfData) GetChannels() []ListYouTubeChannels200ResponseAnyOfDataChannelsInner`

GetChannels returns the Channels field if non-nil, zero value otherwise.

### GetChannelsOk

`func (o *ListYouTubeChannels200ResponseAnyOfData) GetChannelsOk() (*[]ListYouTubeChannels200ResponseAnyOfDataChannelsInner, bool)`

GetChannelsOk returns a tuple with the Channels field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChannels

`func (o *ListYouTubeChannels200ResponseAnyOfData) SetChannels(v []ListYouTubeChannels200ResponseAnyOfDataChannelsInner)`

SetChannels sets Channels field to given value.


### GetSelectedChannelId

`func (o *ListYouTubeChannels200ResponseAnyOfData) GetSelectedChannelId() string`

GetSelectedChannelId returns the SelectedChannelId field if non-nil, zero value otherwise.

### GetSelectedChannelIdOk

`func (o *ListYouTubeChannels200ResponseAnyOfData) GetSelectedChannelIdOk() (*string, bool)`

GetSelectedChannelIdOk returns a tuple with the SelectedChannelId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSelectedChannelId

`func (o *ListYouTubeChannels200ResponseAnyOfData) SetSelectedChannelId(v string)`

SetSelectedChannelId sets SelectedChannelId field to given value.

### HasSelectedChannelId

`func (o *ListYouTubeChannels200ResponseAnyOfData) HasSelectedChannelId() bool`

HasSelectedChannelId returns a boolean if a field has been set.

### GetFetchedAt

`func (o *ListYouTubeChannels200ResponseAnyOfData) GetFetchedAt() string`

GetFetchedAt returns the FetchedAt field if non-nil, zero value otherwise.

### GetFetchedAtOk

`func (o *ListYouTubeChannels200ResponseAnyOfData) GetFetchedAtOk() (*string, bool)`

GetFetchedAtOk returns a tuple with the FetchedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFetchedAt

`func (o *ListYouTubeChannels200ResponseAnyOfData) SetFetchedAt(v string)`

SetFetchedAt sets FetchedAt field to given value.

### HasFetchedAt

`func (o *ListYouTubeChannels200ResponseAnyOfData) HasFetchedAt() bool`

HasFetchedAt returns a boolean if a field has been set.

### GetReadiness

`func (o *ListYouTubeChannels200ResponseAnyOfData) GetReadiness() ListFacebookPages200ResponseAnyOfDataReadiness`

GetReadiness returns the Readiness field if non-nil, zero value otherwise.

### GetReadinessOk

`func (o *ListYouTubeChannels200ResponseAnyOfData) GetReadinessOk() (*ListFacebookPages200ResponseAnyOfDataReadiness, bool)`

GetReadinessOk returns a tuple with the Readiness field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReadiness

`func (o *ListYouTubeChannels200ResponseAnyOfData) SetReadiness(v ListFacebookPages200ResponseAnyOfDataReadiness)`

SetReadiness sets Readiness field to given value.

### HasReadiness

`func (o *ListYouTubeChannels200ResponseAnyOfData) HasReadiness() bool`

HasReadiness returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


