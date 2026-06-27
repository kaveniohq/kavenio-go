# CheckAccountHealth200ResponseAnyOfData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Account** | [**ListAccounts200ResponseAnyOfDataAccountsInner**](ListAccounts200ResponseAnyOfDataAccountsInner.md) |  | 
**Healthy** | **bool** |  | 
**CheckedAt** | **string** |  | 
**Issues** | [**[]ListFacebookPages200ResponseAnyOfDataReadinessIssuesInner**](ListFacebookPages200ResponseAnyOfDataReadinessIssuesInner.md) |  | 
**Readiness** | Pointer to [**ListFacebookPages200ResponseAnyOfDataReadiness**](ListFacebookPages200ResponseAnyOfDataReadiness.md) |  | [optional] 

## Methods

### NewCheckAccountHealth200ResponseAnyOfData

`func NewCheckAccountHealth200ResponseAnyOfData(account ListAccounts200ResponseAnyOfDataAccountsInner, healthy bool, checkedAt string, issues []ListFacebookPages200ResponseAnyOfDataReadinessIssuesInner, ) *CheckAccountHealth200ResponseAnyOfData`

NewCheckAccountHealth200ResponseAnyOfData instantiates a new CheckAccountHealth200ResponseAnyOfData object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCheckAccountHealth200ResponseAnyOfDataWithDefaults

`func NewCheckAccountHealth200ResponseAnyOfDataWithDefaults() *CheckAccountHealth200ResponseAnyOfData`

NewCheckAccountHealth200ResponseAnyOfDataWithDefaults instantiates a new CheckAccountHealth200ResponseAnyOfData object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAccount

`func (o *CheckAccountHealth200ResponseAnyOfData) GetAccount() ListAccounts200ResponseAnyOfDataAccountsInner`

GetAccount returns the Account field if non-nil, zero value otherwise.

### GetAccountOk

`func (o *CheckAccountHealth200ResponseAnyOfData) GetAccountOk() (*ListAccounts200ResponseAnyOfDataAccountsInner, bool)`

GetAccountOk returns a tuple with the Account field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccount

`func (o *CheckAccountHealth200ResponseAnyOfData) SetAccount(v ListAccounts200ResponseAnyOfDataAccountsInner)`

SetAccount sets Account field to given value.


### GetHealthy

`func (o *CheckAccountHealth200ResponseAnyOfData) GetHealthy() bool`

GetHealthy returns the Healthy field if non-nil, zero value otherwise.

### GetHealthyOk

`func (o *CheckAccountHealth200ResponseAnyOfData) GetHealthyOk() (*bool, bool)`

GetHealthyOk returns a tuple with the Healthy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHealthy

`func (o *CheckAccountHealth200ResponseAnyOfData) SetHealthy(v bool)`

SetHealthy sets Healthy field to given value.


### GetCheckedAt

`func (o *CheckAccountHealth200ResponseAnyOfData) GetCheckedAt() string`

GetCheckedAt returns the CheckedAt field if non-nil, zero value otherwise.

### GetCheckedAtOk

`func (o *CheckAccountHealth200ResponseAnyOfData) GetCheckedAtOk() (*string, bool)`

GetCheckedAtOk returns a tuple with the CheckedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCheckedAt

`func (o *CheckAccountHealth200ResponseAnyOfData) SetCheckedAt(v string)`

SetCheckedAt sets CheckedAt field to given value.


### GetIssues

`func (o *CheckAccountHealth200ResponseAnyOfData) GetIssues() []ListFacebookPages200ResponseAnyOfDataReadinessIssuesInner`

GetIssues returns the Issues field if non-nil, zero value otherwise.

### GetIssuesOk

`func (o *CheckAccountHealth200ResponseAnyOfData) GetIssuesOk() (*[]ListFacebookPages200ResponseAnyOfDataReadinessIssuesInner, bool)`

GetIssuesOk returns a tuple with the Issues field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIssues

`func (o *CheckAccountHealth200ResponseAnyOfData) SetIssues(v []ListFacebookPages200ResponseAnyOfDataReadinessIssuesInner)`

SetIssues sets Issues field to given value.


### GetReadiness

`func (o *CheckAccountHealth200ResponseAnyOfData) GetReadiness() ListFacebookPages200ResponseAnyOfDataReadiness`

GetReadiness returns the Readiness field if non-nil, zero value otherwise.

### GetReadinessOk

`func (o *CheckAccountHealth200ResponseAnyOfData) GetReadinessOk() (*ListFacebookPages200ResponseAnyOfDataReadiness, bool)`

GetReadinessOk returns a tuple with the Readiness field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReadiness

`func (o *CheckAccountHealth200ResponseAnyOfData) SetReadiness(v ListFacebookPages200ResponseAnyOfDataReadiness)`

SetReadiness sets Readiness field to given value.

### HasReadiness

`func (o *CheckAccountHealth200ResponseAnyOfData) HasReadiness() bool`

HasReadiness returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


