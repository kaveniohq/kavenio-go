# SelectLinkedInOrganizationRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccountId** | **NullableString** |  | 
**ProfileId** | **NullableString** |  | 
**OrganizationUrn** | **string** |  | 
**DisplayName** | Pointer to **string** |  | [optional] 

## Methods

### NewSelectLinkedInOrganizationRequest

`func NewSelectLinkedInOrganizationRequest(accountId NullableString, profileId NullableString, organizationUrn string, ) *SelectLinkedInOrganizationRequest`

NewSelectLinkedInOrganizationRequest instantiates a new SelectLinkedInOrganizationRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSelectLinkedInOrganizationRequestWithDefaults

`func NewSelectLinkedInOrganizationRequestWithDefaults() *SelectLinkedInOrganizationRequest`

NewSelectLinkedInOrganizationRequestWithDefaults instantiates a new SelectLinkedInOrganizationRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAccountId

`func (o *SelectLinkedInOrganizationRequest) GetAccountId() string`

GetAccountId returns the AccountId field if non-nil, zero value otherwise.

### GetAccountIdOk

`func (o *SelectLinkedInOrganizationRequest) GetAccountIdOk() (*string, bool)`

GetAccountIdOk returns a tuple with the AccountId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountId

`func (o *SelectLinkedInOrganizationRequest) SetAccountId(v string)`

SetAccountId sets AccountId field to given value.


### SetAccountIdNil

`func (o *SelectLinkedInOrganizationRequest) SetAccountIdNil(b bool)`

 SetAccountIdNil sets the value for AccountId to be an explicit nil

### UnsetAccountId
`func (o *SelectLinkedInOrganizationRequest) UnsetAccountId()`

UnsetAccountId ensures that no value is present for AccountId, not even an explicit nil
### GetProfileId

`func (o *SelectLinkedInOrganizationRequest) GetProfileId() string`

GetProfileId returns the ProfileId field if non-nil, zero value otherwise.

### GetProfileIdOk

`func (o *SelectLinkedInOrganizationRequest) GetProfileIdOk() (*string, bool)`

GetProfileIdOk returns a tuple with the ProfileId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProfileId

`func (o *SelectLinkedInOrganizationRequest) SetProfileId(v string)`

SetProfileId sets ProfileId field to given value.


### SetProfileIdNil

`func (o *SelectLinkedInOrganizationRequest) SetProfileIdNil(b bool)`

 SetProfileIdNil sets the value for ProfileId to be an explicit nil

### UnsetProfileId
`func (o *SelectLinkedInOrganizationRequest) UnsetProfileId()`

UnsetProfileId ensures that no value is present for ProfileId, not even an explicit nil
### GetOrganizationUrn

`func (o *SelectLinkedInOrganizationRequest) GetOrganizationUrn() string`

GetOrganizationUrn returns the OrganizationUrn field if non-nil, zero value otherwise.

### GetOrganizationUrnOk

`func (o *SelectLinkedInOrganizationRequest) GetOrganizationUrnOk() (*string, bool)`

GetOrganizationUrnOk returns a tuple with the OrganizationUrn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganizationUrn

`func (o *SelectLinkedInOrganizationRequest) SetOrganizationUrn(v string)`

SetOrganizationUrn sets OrganizationUrn field to given value.


### GetDisplayName

`func (o *SelectLinkedInOrganizationRequest) GetDisplayName() string`

GetDisplayName returns the DisplayName field if non-nil, zero value otherwise.

### GetDisplayNameOk

`func (o *SelectLinkedInOrganizationRequest) GetDisplayNameOk() (*string, bool)`

GetDisplayNameOk returns a tuple with the DisplayName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplayName

`func (o *SelectLinkedInOrganizationRequest) SetDisplayName(v string)`

SetDisplayName sets DisplayName field to given value.

### HasDisplayName

`func (o *SelectLinkedInOrganizationRequest) HasDisplayName() bool`

HasDisplayName returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


