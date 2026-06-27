# ListFacebookPages200ResponseAnyOfData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccountId** | **NullableString** |  | 
**Pages** | [**[]ListFacebookPages200ResponseAnyOfDataPagesInner**](ListFacebookPages200ResponseAnyOfDataPagesInner.md) |  | 
**SelectedPageId** | Pointer to **string** |  | [optional] 
**FetchedAt** | Pointer to **string** |  | [optional] 
**Readiness** | Pointer to [**ListFacebookPages200ResponseAnyOfDataReadiness**](ListFacebookPages200ResponseAnyOfDataReadiness.md) |  | [optional] 

## Methods

### NewListFacebookPages200ResponseAnyOfData

`func NewListFacebookPages200ResponseAnyOfData(accountId NullableString, pages []ListFacebookPages200ResponseAnyOfDataPagesInner, ) *ListFacebookPages200ResponseAnyOfData`

NewListFacebookPages200ResponseAnyOfData instantiates a new ListFacebookPages200ResponseAnyOfData object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListFacebookPages200ResponseAnyOfDataWithDefaults

`func NewListFacebookPages200ResponseAnyOfDataWithDefaults() *ListFacebookPages200ResponseAnyOfData`

NewListFacebookPages200ResponseAnyOfDataWithDefaults instantiates a new ListFacebookPages200ResponseAnyOfData object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAccountId

`func (o *ListFacebookPages200ResponseAnyOfData) GetAccountId() string`

GetAccountId returns the AccountId field if non-nil, zero value otherwise.

### GetAccountIdOk

`func (o *ListFacebookPages200ResponseAnyOfData) GetAccountIdOk() (*string, bool)`

GetAccountIdOk returns a tuple with the AccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountId

`func (o *ListFacebookPages200ResponseAnyOfData) SetAccountId(v string)`

SetAccountId sets AccountId field to given value.


### SetAccountIdNil

`func (o *ListFacebookPages200ResponseAnyOfData) SetAccountIdNil(b bool)`

 SetAccountIdNil sets the value for AccountId to be an explicit nil

### UnsetAccountId
`func (o *ListFacebookPages200ResponseAnyOfData) UnsetAccountId()`

UnsetAccountId ensures that no value is present for AccountId, not even an explicit nil
### GetPages

`func (o *ListFacebookPages200ResponseAnyOfData) GetPages() []ListFacebookPages200ResponseAnyOfDataPagesInner`

GetPages returns the Pages field if non-nil, zero value otherwise.

### GetPagesOk

`func (o *ListFacebookPages200ResponseAnyOfData) GetPagesOk() (*[]ListFacebookPages200ResponseAnyOfDataPagesInner, bool)`

GetPagesOk returns a tuple with the Pages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPages

`func (o *ListFacebookPages200ResponseAnyOfData) SetPages(v []ListFacebookPages200ResponseAnyOfDataPagesInner)`

SetPages sets Pages field to given value.


### GetSelectedPageId

`func (o *ListFacebookPages200ResponseAnyOfData) GetSelectedPageId() string`

GetSelectedPageId returns the SelectedPageId field if non-nil, zero value otherwise.

### GetSelectedPageIdOk

`func (o *ListFacebookPages200ResponseAnyOfData) GetSelectedPageIdOk() (*string, bool)`

GetSelectedPageIdOk returns a tuple with the SelectedPageId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSelectedPageId

`func (o *ListFacebookPages200ResponseAnyOfData) SetSelectedPageId(v string)`

SetSelectedPageId sets SelectedPageId field to given value.

### HasSelectedPageId

`func (o *ListFacebookPages200ResponseAnyOfData) HasSelectedPageId() bool`

HasSelectedPageId returns a boolean if a field has been set.

### GetFetchedAt

`func (o *ListFacebookPages200ResponseAnyOfData) GetFetchedAt() string`

GetFetchedAt returns the FetchedAt field if non-nil, zero value otherwise.

### GetFetchedAtOk

`func (o *ListFacebookPages200ResponseAnyOfData) GetFetchedAtOk() (*string, bool)`

GetFetchedAtOk returns a tuple with the FetchedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFetchedAt

`func (o *ListFacebookPages200ResponseAnyOfData) SetFetchedAt(v string)`

SetFetchedAt sets FetchedAt field to given value.

### HasFetchedAt

`func (o *ListFacebookPages200ResponseAnyOfData) HasFetchedAt() bool`

HasFetchedAt returns a boolean if a field has been set.

### GetReadiness

`func (o *ListFacebookPages200ResponseAnyOfData) GetReadiness() ListFacebookPages200ResponseAnyOfDataReadiness`

GetReadiness returns the Readiness field if non-nil, zero value otherwise.

### GetReadinessOk

`func (o *ListFacebookPages200ResponseAnyOfData) GetReadinessOk() (*ListFacebookPages200ResponseAnyOfDataReadiness, bool)`

GetReadinessOk returns a tuple with the Readiness field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReadiness

`func (o *ListFacebookPages200ResponseAnyOfData) SetReadiness(v ListFacebookPages200ResponseAnyOfDataReadiness)`

SetReadiness sets Readiness field to given value.

### HasReadiness

`func (o *ListFacebookPages200ResponseAnyOfData) HasReadiness() bool`

HasReadiness returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


