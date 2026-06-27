# ListAccounts200ResponseAnyOfDataAccountsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **NullableString** |  | 
**OrganizationId** | **string** |  | 
**ProfileId** | **NullableString** |  | 
**Platform** | **string** |  | 
**ProviderAccountId** | **string** |  | 
**Username** | Pointer to **string** |  | [optional] 
**DisplayName** | Pointer to **string** |  | [optional] 
**ProfilePicture** | Pointer to **string** |  | [optional] 
**ProfileUrl** | Pointer to **string** |  | [optional] 
**ParentAccountId** | Pointer to **NullableString** |  | [optional] 
**Enabled** | **bool** |  | 
**IsActive** | **bool** |  | 
**Status** | **string** |  | 
**TokenExpiresAt** | Pointer to **string** |  | [optional] 
**Scopes** | **[]string** |  | 
**Permissions** | **[]string** |  | 
**Metadata** | **map[string]interface{}** |  | 
**Readiness** | Pointer to [**ListFacebookPages200ResponseAnyOfDataReadiness**](ListFacebookPages200ResponseAnyOfDataReadiness.md) |  | [optional] 
**AdAccountsCacheExpiresAt** | Pointer to **string** |  | [optional] 
**LastError** | Pointer to **string** |  | [optional] 
**LastHealthCheckedAt** | Pointer to **string** |  | [optional] 
**CreatedBy** | **string** |  | 
**CreatedAt** | **string** |  | 
**UpdatedAt** | **string** |  | 

## Methods

### NewListAccounts200ResponseAnyOfDataAccountsInner

`func NewListAccounts200ResponseAnyOfDataAccountsInner(id NullableString, organizationId string, profileId NullableString, platform string, providerAccountId string, enabled bool, isActive bool, status string, scopes []string, permissions []string, metadata map[string]interface{}, createdBy string, createdAt string, updatedAt string, ) *ListAccounts200ResponseAnyOfDataAccountsInner`

NewListAccounts200ResponseAnyOfDataAccountsInner instantiates a new ListAccounts200ResponseAnyOfDataAccountsInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListAccounts200ResponseAnyOfDataAccountsInnerWithDefaults

`func NewListAccounts200ResponseAnyOfDataAccountsInnerWithDefaults() *ListAccounts200ResponseAnyOfDataAccountsInner`

NewListAccounts200ResponseAnyOfDataAccountsInnerWithDefaults instantiates a new ListAccounts200ResponseAnyOfDataAccountsInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) SetId(v string)`

SetId sets Id field to given value.


### SetIdNil

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) SetIdNil(b bool)`

 SetIdNil sets the value for Id to be an explicit nil

### UnsetId
`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) UnsetId()`

UnsetId ensures that no value is present for Id, not even an explicit nil
### GetOrganizationId

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetOrganizationId() string`

GetOrganizationId returns the OrganizationId field if non-nil, zero value otherwise.

### GetOrganizationIdOk

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetOrganizationIdOk() (*string, bool)`

GetOrganizationIdOk returns a tuple with the OrganizationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganizationId

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) SetOrganizationId(v string)`

SetOrganizationId sets OrganizationId field to given value.


### GetProfileId

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetProfileId() string`

GetProfileId returns the ProfileId field if non-nil, zero value otherwise.

### GetProfileIdOk

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetProfileIdOk() (*string, bool)`

GetProfileIdOk returns a tuple with the ProfileId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProfileId

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) SetProfileId(v string)`

SetProfileId sets ProfileId field to given value.


### SetProfileIdNil

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) SetProfileIdNil(b bool)`

 SetProfileIdNil sets the value for ProfileId to be an explicit nil

### UnsetProfileId
`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) UnsetProfileId()`

UnsetProfileId ensures that no value is present for ProfileId, not even an explicit nil
### GetPlatform

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetPlatform() string`

GetPlatform returns the Platform field if non-nil, zero value otherwise.

### GetPlatformOk

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetPlatformOk() (*string, bool)`

GetPlatformOk returns a tuple with the Platform field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlatform

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) SetPlatform(v string)`

SetPlatform sets Platform field to given value.


### GetProviderAccountId

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetProviderAccountId() string`

GetProviderAccountId returns the ProviderAccountId field if non-nil, zero value otherwise.

### GetProviderAccountIdOk

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetProviderAccountIdOk() (*string, bool)`

GetProviderAccountIdOk returns a tuple with the ProviderAccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProviderAccountId

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) SetProviderAccountId(v string)`

SetProviderAccountId sets ProviderAccountId field to given value.


### GetUsername

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetUsername() string`

GetUsername returns the Username field if non-nil, zero value otherwise.

### GetUsernameOk

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetUsernameOk() (*string, bool)`

GetUsernameOk returns a tuple with the Username field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsername

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) SetUsername(v string)`

SetUsername sets Username field to given value.

### HasUsername

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) HasUsername() bool`

HasUsername returns a boolean if a field has been set.

### GetDisplayName

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetDisplayName() string`

GetDisplayName returns the DisplayName field if non-nil, zero value otherwise.

### GetDisplayNameOk

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetDisplayNameOk() (*string, bool)`

GetDisplayNameOk returns a tuple with the DisplayName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplayName

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) SetDisplayName(v string)`

SetDisplayName sets DisplayName field to given value.

### HasDisplayName

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) HasDisplayName() bool`

HasDisplayName returns a boolean if a field has been set.

### GetProfilePicture

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetProfilePicture() string`

GetProfilePicture returns the ProfilePicture field if non-nil, zero value otherwise.

### GetProfilePictureOk

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetProfilePictureOk() (*string, bool)`

GetProfilePictureOk returns a tuple with the ProfilePicture field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProfilePicture

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) SetProfilePicture(v string)`

SetProfilePicture sets ProfilePicture field to given value.

### HasProfilePicture

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) HasProfilePicture() bool`

HasProfilePicture returns a boolean if a field has been set.

### GetProfileUrl

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetProfileUrl() string`

GetProfileUrl returns the ProfileUrl field if non-nil, zero value otherwise.

### GetProfileUrlOk

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetProfileUrlOk() (*string, bool)`

GetProfileUrlOk returns a tuple with the ProfileUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProfileUrl

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) SetProfileUrl(v string)`

SetProfileUrl sets ProfileUrl field to given value.

### HasProfileUrl

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) HasProfileUrl() bool`

HasProfileUrl returns a boolean if a field has been set.

### GetParentAccountId

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetParentAccountId() string`

GetParentAccountId returns the ParentAccountId field if non-nil, zero value otherwise.

### GetParentAccountIdOk

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetParentAccountIdOk() (*string, bool)`

GetParentAccountIdOk returns a tuple with the ParentAccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetParentAccountId

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) SetParentAccountId(v string)`

SetParentAccountId sets ParentAccountId field to given value.

### HasParentAccountId

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) HasParentAccountId() bool`

HasParentAccountId returns a boolean if a field has been set.

### SetParentAccountIdNil

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) SetParentAccountIdNil(b bool)`

 SetParentAccountIdNil sets the value for ParentAccountId to be an explicit nil

### UnsetParentAccountId
`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) UnsetParentAccountId()`

UnsetParentAccountId ensures that no value is present for ParentAccountId, not even an explicit nil
### GetEnabled

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.


### GetIsActive

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetIsActive() bool`

GetIsActive returns the IsActive field if non-nil, zero value otherwise.

### GetIsActiveOk

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetIsActiveOk() (*bool, bool)`

GetIsActiveOk returns a tuple with the IsActive field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsActive

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) SetIsActive(v bool)`

SetIsActive sets IsActive field to given value.


### GetStatus

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetTokenExpiresAt

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetTokenExpiresAt() string`

GetTokenExpiresAt returns the TokenExpiresAt field if non-nil, zero value otherwise.

### GetTokenExpiresAtOk

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetTokenExpiresAtOk() (*string, bool)`

GetTokenExpiresAtOk returns a tuple with the TokenExpiresAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTokenExpiresAt

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) SetTokenExpiresAt(v string)`

SetTokenExpiresAt sets TokenExpiresAt field to given value.

### HasTokenExpiresAt

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) HasTokenExpiresAt() bool`

HasTokenExpiresAt returns a boolean if a field has been set.

### GetScopes

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetScopes() []string`

GetScopes returns the Scopes field if non-nil, zero value otherwise.

### GetScopesOk

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetScopesOk() (*[]string, bool)`

GetScopesOk returns a tuple with the Scopes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScopes

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) SetScopes(v []string)`

SetScopes sets Scopes field to given value.


### GetPermissions

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetPermissions() []string`

GetPermissions returns the Permissions field if non-nil, zero value otherwise.

### GetPermissionsOk

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetPermissionsOk() (*[]string, bool)`

GetPermissionsOk returns a tuple with the Permissions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPermissions

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) SetPermissions(v []string)`

SetPermissions sets Permissions field to given value.


### GetMetadata

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetMetadata() map[string]interface{}`

GetMetadata returns the Metadata field if non-nil, zero value otherwise.

### GetMetadataOk

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetMetadataOk() (*map[string]interface{}, bool)`

GetMetadataOk returns a tuple with the Metadata field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMetadata

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) SetMetadata(v map[string]interface{})`

SetMetadata sets Metadata field to given value.


### GetReadiness

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetReadiness() ListFacebookPages200ResponseAnyOfDataReadiness`

GetReadiness returns the Readiness field if non-nil, zero value otherwise.

### GetReadinessOk

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetReadinessOk() (*ListFacebookPages200ResponseAnyOfDataReadiness, bool)`

GetReadinessOk returns a tuple with the Readiness field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReadiness

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) SetReadiness(v ListFacebookPages200ResponseAnyOfDataReadiness)`

SetReadiness sets Readiness field to given value.

### HasReadiness

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) HasReadiness() bool`

HasReadiness returns a boolean if a field has been set.

### GetAdAccountsCacheExpiresAt

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetAdAccountsCacheExpiresAt() string`

GetAdAccountsCacheExpiresAt returns the AdAccountsCacheExpiresAt field if non-nil, zero value otherwise.

### GetAdAccountsCacheExpiresAtOk

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetAdAccountsCacheExpiresAtOk() (*string, bool)`

GetAdAccountsCacheExpiresAtOk returns a tuple with the AdAccountsCacheExpiresAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdAccountsCacheExpiresAt

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) SetAdAccountsCacheExpiresAt(v string)`

SetAdAccountsCacheExpiresAt sets AdAccountsCacheExpiresAt field to given value.

### HasAdAccountsCacheExpiresAt

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) HasAdAccountsCacheExpiresAt() bool`

HasAdAccountsCacheExpiresAt returns a boolean if a field has been set.

### GetLastError

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetLastError() string`

GetLastError returns the LastError field if non-nil, zero value otherwise.

### GetLastErrorOk

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetLastErrorOk() (*string, bool)`

GetLastErrorOk returns a tuple with the LastError field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastError

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) SetLastError(v string)`

SetLastError sets LastError field to given value.

### HasLastError

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) HasLastError() bool`

HasLastError returns a boolean if a field has been set.

### GetLastHealthCheckedAt

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetLastHealthCheckedAt() string`

GetLastHealthCheckedAt returns the LastHealthCheckedAt field if non-nil, zero value otherwise.

### GetLastHealthCheckedAtOk

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetLastHealthCheckedAtOk() (*string, bool)`

GetLastHealthCheckedAtOk returns a tuple with the LastHealthCheckedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastHealthCheckedAt

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) SetLastHealthCheckedAt(v string)`

SetLastHealthCheckedAt sets LastHealthCheckedAt field to given value.

### HasLastHealthCheckedAt

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) HasLastHealthCheckedAt() bool`

HasLastHealthCheckedAt returns a boolean if a field has been set.

### GetCreatedBy

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetCreatedBy() string`

GetCreatedBy returns the CreatedBy field if non-nil, zero value otherwise.

### GetCreatedByOk

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetCreatedByOk() (*string, bool)`

GetCreatedByOk returns a tuple with the CreatedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedBy

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) SetCreatedBy(v string)`

SetCreatedBy sets CreatedBy field to given value.


### GetCreatedAt

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.


### GetUpdatedAt

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetUpdatedAt() string`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) GetUpdatedAtOk() (*string, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *ListAccounts200ResponseAnyOfDataAccountsInner) SetUpdatedAt(v string)`

SetUpdatedAt sets UpdatedAt field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


