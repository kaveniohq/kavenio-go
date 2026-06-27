# ListInstagramAccounts200ResponseAnyOfData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccountId** | **NullableString** |  | 
**Accounts** | [**[]ListInstagramAccounts200ResponseAnyOfDataAccountsInner**](ListInstagramAccounts200ResponseAnyOfDataAccountsInner.md) |  | 
**SelectedInstagramAccountId** | Pointer to **string** |  | [optional] 
**FetchedAt** | Pointer to **string** |  | [optional] 
**Readiness** | Pointer to [**ListFacebookPages200ResponseAnyOfDataReadiness**](ListFacebookPages200ResponseAnyOfDataReadiness.md) |  | [optional] 

## Methods

### NewListInstagramAccounts200ResponseAnyOfData

`func NewListInstagramAccounts200ResponseAnyOfData(accountId NullableString, accounts []ListInstagramAccounts200ResponseAnyOfDataAccountsInner, ) *ListInstagramAccounts200ResponseAnyOfData`

NewListInstagramAccounts200ResponseAnyOfData instantiates a new ListInstagramAccounts200ResponseAnyOfData object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListInstagramAccounts200ResponseAnyOfDataWithDefaults

`func NewListInstagramAccounts200ResponseAnyOfDataWithDefaults() *ListInstagramAccounts200ResponseAnyOfData`

NewListInstagramAccounts200ResponseAnyOfDataWithDefaults instantiates a new ListInstagramAccounts200ResponseAnyOfData object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAccountId

`func (o *ListInstagramAccounts200ResponseAnyOfData) GetAccountId() string`

GetAccountId returns the AccountId field if non-nil, zero value otherwise.

### GetAccountIdOk

`func (o *ListInstagramAccounts200ResponseAnyOfData) GetAccountIdOk() (*string, bool)`

GetAccountIdOk returns a tuple with the AccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountId

`func (o *ListInstagramAccounts200ResponseAnyOfData) SetAccountId(v string)`

SetAccountId sets AccountId field to given value.


### SetAccountIdNil

`func (o *ListInstagramAccounts200ResponseAnyOfData) SetAccountIdNil(b bool)`

 SetAccountIdNil sets the value for AccountId to be an explicit nil

### UnsetAccountId
`func (o *ListInstagramAccounts200ResponseAnyOfData) UnsetAccountId()`

UnsetAccountId ensures that no value is present for AccountId, not even an explicit nil
### GetAccounts

`func (o *ListInstagramAccounts200ResponseAnyOfData) GetAccounts() []ListInstagramAccounts200ResponseAnyOfDataAccountsInner`

GetAccounts returns the Accounts field if non-nil, zero value otherwise.

### GetAccountsOk

`func (o *ListInstagramAccounts200ResponseAnyOfData) GetAccountsOk() (*[]ListInstagramAccounts200ResponseAnyOfDataAccountsInner, bool)`

GetAccountsOk returns a tuple with the Accounts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccounts

`func (o *ListInstagramAccounts200ResponseAnyOfData) SetAccounts(v []ListInstagramAccounts200ResponseAnyOfDataAccountsInner)`

SetAccounts sets Accounts field to given value.


### GetSelectedInstagramAccountId

`func (o *ListInstagramAccounts200ResponseAnyOfData) GetSelectedInstagramAccountId() string`

GetSelectedInstagramAccountId returns the SelectedInstagramAccountId field if non-nil, zero value otherwise.

### GetSelectedInstagramAccountIdOk

`func (o *ListInstagramAccounts200ResponseAnyOfData) GetSelectedInstagramAccountIdOk() (*string, bool)`

GetSelectedInstagramAccountIdOk returns a tuple with the SelectedInstagramAccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSelectedInstagramAccountId

`func (o *ListInstagramAccounts200ResponseAnyOfData) SetSelectedInstagramAccountId(v string)`

SetSelectedInstagramAccountId sets SelectedInstagramAccountId field to given value.

### HasSelectedInstagramAccountId

`func (o *ListInstagramAccounts200ResponseAnyOfData) HasSelectedInstagramAccountId() bool`

HasSelectedInstagramAccountId returns a boolean if a field has been set.

### GetFetchedAt

`func (o *ListInstagramAccounts200ResponseAnyOfData) GetFetchedAt() string`

GetFetchedAt returns the FetchedAt field if non-nil, zero value otherwise.

### GetFetchedAtOk

`func (o *ListInstagramAccounts200ResponseAnyOfData) GetFetchedAtOk() (*string, bool)`

GetFetchedAtOk returns a tuple with the FetchedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFetchedAt

`func (o *ListInstagramAccounts200ResponseAnyOfData) SetFetchedAt(v string)`

SetFetchedAt sets FetchedAt field to given value.

### HasFetchedAt

`func (o *ListInstagramAccounts200ResponseAnyOfData) HasFetchedAt() bool`

HasFetchedAt returns a boolean if a field has been set.

### GetReadiness

`func (o *ListInstagramAccounts200ResponseAnyOfData) GetReadiness() ListFacebookPages200ResponseAnyOfDataReadiness`

GetReadiness returns the Readiness field if non-nil, zero value otherwise.

### GetReadinessOk

`func (o *ListInstagramAccounts200ResponseAnyOfData) GetReadinessOk() (*ListFacebookPages200ResponseAnyOfDataReadiness, bool)`

GetReadinessOk returns a tuple with the Readiness field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReadiness

`func (o *ListInstagramAccounts200ResponseAnyOfData) SetReadiness(v ListFacebookPages200ResponseAnyOfDataReadiness)`

SetReadiness sets Readiness field to given value.

### HasReadiness

`func (o *ListInstagramAccounts200ResponseAnyOfData) HasReadiness() bool`

HasReadiness returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


