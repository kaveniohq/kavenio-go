# ListYouTubePlaylists200ResponseAnyOfData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccountId** | **NullableString** |  | 
**ChannelId** | **string** |  | 
**Playlists** | [**[]ListYouTubePlaylists200ResponseAnyOfDataPlaylistsInner**](ListYouTubePlaylists200ResponseAnyOfDataPlaylistsInner.md) |  | 
**FetchedAt** | Pointer to **string** |  | [optional] 

## Methods

### NewListYouTubePlaylists200ResponseAnyOfData

`func NewListYouTubePlaylists200ResponseAnyOfData(accountId NullableString, channelId string, playlists []ListYouTubePlaylists200ResponseAnyOfDataPlaylistsInner, ) *ListYouTubePlaylists200ResponseAnyOfData`

NewListYouTubePlaylists200ResponseAnyOfData instantiates a new ListYouTubePlaylists200ResponseAnyOfData object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListYouTubePlaylists200ResponseAnyOfDataWithDefaults

`func NewListYouTubePlaylists200ResponseAnyOfDataWithDefaults() *ListYouTubePlaylists200ResponseAnyOfData`

NewListYouTubePlaylists200ResponseAnyOfDataWithDefaults instantiates a new ListYouTubePlaylists200ResponseAnyOfData object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAccountId

`func (o *ListYouTubePlaylists200ResponseAnyOfData) GetAccountId() string`

GetAccountId returns the AccountId field if non-nil, zero value otherwise.

### GetAccountIdOk

`func (o *ListYouTubePlaylists200ResponseAnyOfData) GetAccountIdOk() (*string, bool)`

GetAccountIdOk returns a tuple with the AccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountId

`func (o *ListYouTubePlaylists200ResponseAnyOfData) SetAccountId(v string)`

SetAccountId sets AccountId field to given value.


### SetAccountIdNil

`func (o *ListYouTubePlaylists200ResponseAnyOfData) SetAccountIdNil(b bool)`

 SetAccountIdNil sets the value for AccountId to be an explicit nil

### UnsetAccountId
`func (o *ListYouTubePlaylists200ResponseAnyOfData) UnsetAccountId()`

UnsetAccountId ensures that no value is present for AccountId, not even an explicit nil
### GetChannelId

`func (o *ListYouTubePlaylists200ResponseAnyOfData) GetChannelId() string`

GetChannelId returns the ChannelId field if non-nil, zero value otherwise.

### GetChannelIdOk

`func (o *ListYouTubePlaylists200ResponseAnyOfData) GetChannelIdOk() (*string, bool)`

GetChannelIdOk returns a tuple with the ChannelId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChannelId

`func (o *ListYouTubePlaylists200ResponseAnyOfData) SetChannelId(v string)`

SetChannelId sets ChannelId field to given value.


### GetPlaylists

`func (o *ListYouTubePlaylists200ResponseAnyOfData) GetPlaylists() []ListYouTubePlaylists200ResponseAnyOfDataPlaylistsInner`

GetPlaylists returns the Playlists field if non-nil, zero value otherwise.

### GetPlaylistsOk

`func (o *ListYouTubePlaylists200ResponseAnyOfData) GetPlaylistsOk() (*[]ListYouTubePlaylists200ResponseAnyOfDataPlaylistsInner, bool)`

GetPlaylistsOk returns a tuple with the Playlists field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlaylists

`func (o *ListYouTubePlaylists200ResponseAnyOfData) SetPlaylists(v []ListYouTubePlaylists200ResponseAnyOfDataPlaylistsInner)`

SetPlaylists sets Playlists field to given value.


### GetFetchedAt

`func (o *ListYouTubePlaylists200ResponseAnyOfData) GetFetchedAt() string`

GetFetchedAt returns the FetchedAt field if non-nil, zero value otherwise.

### GetFetchedAtOk

`func (o *ListYouTubePlaylists200ResponseAnyOfData) GetFetchedAtOk() (*string, bool)`

GetFetchedAtOk returns a tuple with the FetchedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFetchedAt

`func (o *ListYouTubePlaylists200ResponseAnyOfData) SetFetchedAt(v string)`

SetFetchedAt sets FetchedAt field to given value.

### HasFetchedAt

`func (o *ListYouTubePlaylists200ResponseAnyOfData) HasFetchedAt() bool`

HasFetchedAt returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


