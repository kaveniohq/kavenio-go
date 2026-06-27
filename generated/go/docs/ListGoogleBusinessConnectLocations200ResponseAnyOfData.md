# ListGoogleBusinessConnectLocations200ResponseAnyOfData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccountId** | **NullableString** |  | 
**Locations** | [**[]ListGoogleBusinessConnectLocations200ResponseAnyOfDataLocationsInner**](ListGoogleBusinessConnectLocations200ResponseAnyOfDataLocationsInner.md) |  | 
**SelectedLocationId** | Pointer to **string** |  | [optional] 
**NextPageToken** | Pointer to **string** |  | [optional] 
**HasMore** | Pointer to **bool** |  | [optional] 
**FetchedAt** | Pointer to **string** |  | [optional] 

## Methods

### NewListGoogleBusinessConnectLocations200ResponseAnyOfData

`func NewListGoogleBusinessConnectLocations200ResponseAnyOfData(accountId NullableString, locations []ListGoogleBusinessConnectLocations200ResponseAnyOfDataLocationsInner, ) *ListGoogleBusinessConnectLocations200ResponseAnyOfData`

NewListGoogleBusinessConnectLocations200ResponseAnyOfData instantiates a new ListGoogleBusinessConnectLocations200ResponseAnyOfData object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListGoogleBusinessConnectLocations200ResponseAnyOfDataWithDefaults

`func NewListGoogleBusinessConnectLocations200ResponseAnyOfDataWithDefaults() *ListGoogleBusinessConnectLocations200ResponseAnyOfData`

NewListGoogleBusinessConnectLocations200ResponseAnyOfDataWithDefaults instantiates a new ListGoogleBusinessConnectLocations200ResponseAnyOfData object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAccountId

`func (o *ListGoogleBusinessConnectLocations200ResponseAnyOfData) GetAccountId() string`

GetAccountId returns the AccountId field if non-nil, zero value otherwise.

### GetAccountIdOk

`func (o *ListGoogleBusinessConnectLocations200ResponseAnyOfData) GetAccountIdOk() (*string, bool)`

GetAccountIdOk returns a tuple with the AccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountId

`func (o *ListGoogleBusinessConnectLocations200ResponseAnyOfData) SetAccountId(v string)`

SetAccountId sets AccountId field to given value.


### SetAccountIdNil

`func (o *ListGoogleBusinessConnectLocations200ResponseAnyOfData) SetAccountIdNil(b bool)`

 SetAccountIdNil sets the value for AccountId to be an explicit nil

### UnsetAccountId
`func (o *ListGoogleBusinessConnectLocations200ResponseAnyOfData) UnsetAccountId()`

UnsetAccountId ensures that no value is present for AccountId, not even an explicit nil
### GetLocations

`func (o *ListGoogleBusinessConnectLocations200ResponseAnyOfData) GetLocations() []ListGoogleBusinessConnectLocations200ResponseAnyOfDataLocationsInner`

GetLocations returns the Locations field if non-nil, zero value otherwise.

### GetLocationsOk

`func (o *ListGoogleBusinessConnectLocations200ResponseAnyOfData) GetLocationsOk() (*[]ListGoogleBusinessConnectLocations200ResponseAnyOfDataLocationsInner, bool)`

GetLocationsOk returns a tuple with the Locations field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocations

`func (o *ListGoogleBusinessConnectLocations200ResponseAnyOfData) SetLocations(v []ListGoogleBusinessConnectLocations200ResponseAnyOfDataLocationsInner)`

SetLocations sets Locations field to given value.


### GetSelectedLocationId

`func (o *ListGoogleBusinessConnectLocations200ResponseAnyOfData) GetSelectedLocationId() string`

GetSelectedLocationId returns the SelectedLocationId field if non-nil, zero value otherwise.

### GetSelectedLocationIdOk

`func (o *ListGoogleBusinessConnectLocations200ResponseAnyOfData) GetSelectedLocationIdOk() (*string, bool)`

GetSelectedLocationIdOk returns a tuple with the SelectedLocationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSelectedLocationId

`func (o *ListGoogleBusinessConnectLocations200ResponseAnyOfData) SetSelectedLocationId(v string)`

SetSelectedLocationId sets SelectedLocationId field to given value.

### HasSelectedLocationId

`func (o *ListGoogleBusinessConnectLocations200ResponseAnyOfData) HasSelectedLocationId() bool`

HasSelectedLocationId returns a boolean if a field has been set.

### GetNextPageToken

`func (o *ListGoogleBusinessConnectLocations200ResponseAnyOfData) GetNextPageToken() string`

GetNextPageToken returns the NextPageToken field if non-nil, zero value otherwise.

### GetNextPageTokenOk

`func (o *ListGoogleBusinessConnectLocations200ResponseAnyOfData) GetNextPageTokenOk() (*string, bool)`

GetNextPageTokenOk returns a tuple with the NextPageToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextPageToken

`func (o *ListGoogleBusinessConnectLocations200ResponseAnyOfData) SetNextPageToken(v string)`

SetNextPageToken sets NextPageToken field to given value.

### HasNextPageToken

`func (o *ListGoogleBusinessConnectLocations200ResponseAnyOfData) HasNextPageToken() bool`

HasNextPageToken returns a boolean if a field has been set.

### GetHasMore

`func (o *ListGoogleBusinessConnectLocations200ResponseAnyOfData) GetHasMore() bool`

GetHasMore returns the HasMore field if non-nil, zero value otherwise.

### GetHasMoreOk

`func (o *ListGoogleBusinessConnectLocations200ResponseAnyOfData) GetHasMoreOk() (*bool, bool)`

GetHasMoreOk returns a tuple with the HasMore field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasMore

`func (o *ListGoogleBusinessConnectLocations200ResponseAnyOfData) SetHasMore(v bool)`

SetHasMore sets HasMore field to given value.

### HasHasMore

`func (o *ListGoogleBusinessConnectLocations200ResponseAnyOfData) HasHasMore() bool`

HasHasMore returns a boolean if a field has been set.

### GetFetchedAt

`func (o *ListGoogleBusinessConnectLocations200ResponseAnyOfData) GetFetchedAt() string`

GetFetchedAt returns the FetchedAt field if non-nil, zero value otherwise.

### GetFetchedAtOk

`func (o *ListGoogleBusinessConnectLocations200ResponseAnyOfData) GetFetchedAtOk() (*string, bool)`

GetFetchedAtOk returns a tuple with the FetchedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFetchedAt

`func (o *ListGoogleBusinessConnectLocations200ResponseAnyOfData) SetFetchedAt(v string)`

SetFetchedAt sets FetchedAt field to given value.

### HasFetchedAt

`func (o *ListGoogleBusinessConnectLocations200ResponseAnyOfData) HasFetchedAt() bool`

HasFetchedAt returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


