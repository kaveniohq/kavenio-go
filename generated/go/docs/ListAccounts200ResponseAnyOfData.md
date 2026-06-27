# ListAccounts200ResponseAnyOfData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Accounts** | [**[]ListAccounts200ResponseAnyOfDataAccountsInner**](ListAccounts200ResponseAnyOfDataAccountsInner.md) |  | 
**NextCursor** | Pointer to **string** |  | [optional] 

## Methods

### NewListAccounts200ResponseAnyOfData

`func NewListAccounts200ResponseAnyOfData(accounts []ListAccounts200ResponseAnyOfDataAccountsInner, ) *ListAccounts200ResponseAnyOfData`

NewListAccounts200ResponseAnyOfData instantiates a new ListAccounts200ResponseAnyOfData object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListAccounts200ResponseAnyOfDataWithDefaults

`func NewListAccounts200ResponseAnyOfDataWithDefaults() *ListAccounts200ResponseAnyOfData`

NewListAccounts200ResponseAnyOfDataWithDefaults instantiates a new ListAccounts200ResponseAnyOfData object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAccounts

`func (o *ListAccounts200ResponseAnyOfData) GetAccounts() []ListAccounts200ResponseAnyOfDataAccountsInner`

GetAccounts returns the Accounts field if non-nil, zero value otherwise.

### GetAccountsOk

`func (o *ListAccounts200ResponseAnyOfData) GetAccountsOk() (*[]ListAccounts200ResponseAnyOfDataAccountsInner, bool)`

GetAccountsOk returns a tuple with the Accounts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccounts

`func (o *ListAccounts200ResponseAnyOfData) SetAccounts(v []ListAccounts200ResponseAnyOfDataAccountsInner)`

SetAccounts sets Accounts field to given value.


### GetNextCursor

`func (o *ListAccounts200ResponseAnyOfData) GetNextCursor() string`

GetNextCursor returns the NextCursor field if non-nil, zero value otherwise.

### GetNextCursorOk

`func (o *ListAccounts200ResponseAnyOfData) GetNextCursorOk() (*string, bool)`

GetNextCursorOk returns a tuple with the NextCursor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextCursor

`func (o *ListAccounts200ResponseAnyOfData) SetNextCursor(v string)`

SetNextCursor sets NextCursor field to given value.

### HasNextCursor

`func (o *ListAccounts200ResponseAnyOfData) HasNextCursor() bool`

HasNextCursor returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


