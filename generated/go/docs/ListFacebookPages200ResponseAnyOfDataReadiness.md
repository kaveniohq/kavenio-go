# ListFacebookPages200ResponseAnyOfDataReadiness

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Platform** | **string** |  | 
**Ready** | **bool** |  | 
**Status** | **string** |  | 
**CheckedAt** | Pointer to **string** |  | [optional] 
**ReconnectRecommended** | Pointer to **bool** |  | [optional] 
**SelectedDestinationId** | Pointer to **string** |  | [optional] 
**SelectedDestinationName** | Pointer to **string** |  | [optional] 
**MissingScopes** | Pointer to **[]string** |  | [optional] 
**MissingPermissions** | Pointer to **[]string** |  | [optional] 
**MissingDestinations** | Pointer to **[]string** |  | [optional] 
**Issues** | Pointer to [**[]ListFacebookPages200ResponseAnyOfDataReadinessIssuesInner**](ListFacebookPages200ResponseAnyOfDataReadinessIssuesInner.md) |  | [optional] 
**Capabilities** | Pointer to [**[]ListFacebookPages200ResponseAnyOfDataReadinessCapabilitiesInner**](ListFacebookPages200ResponseAnyOfDataReadinessCapabilitiesInner.md) |  | [optional] 

## Methods

### NewListFacebookPages200ResponseAnyOfDataReadiness

`func NewListFacebookPages200ResponseAnyOfDataReadiness(platform string, ready bool, status string, ) *ListFacebookPages200ResponseAnyOfDataReadiness`

NewListFacebookPages200ResponseAnyOfDataReadiness instantiates a new ListFacebookPages200ResponseAnyOfDataReadiness object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListFacebookPages200ResponseAnyOfDataReadinessWithDefaults

`func NewListFacebookPages200ResponseAnyOfDataReadinessWithDefaults() *ListFacebookPages200ResponseAnyOfDataReadiness`

NewListFacebookPages200ResponseAnyOfDataReadinessWithDefaults instantiates a new ListFacebookPages200ResponseAnyOfDataReadiness object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPlatform

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) GetPlatform() string`

GetPlatform returns the Platform field if non-nil, zero value otherwise.

### GetPlatformOk

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) GetPlatformOk() (*string, bool)`

GetPlatformOk returns a tuple with the Platform field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlatform

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) SetPlatform(v string)`

SetPlatform sets Platform field to given value.


### GetReady

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) GetReady() bool`

GetReady returns the Ready field if non-nil, zero value otherwise.

### GetReadyOk

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) GetReadyOk() (*bool, bool)`

GetReadyOk returns a tuple with the Ready field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReady

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) SetReady(v bool)`

SetReady sets Ready field to given value.


### GetStatus

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetCheckedAt

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) GetCheckedAt() string`

GetCheckedAt returns the CheckedAt field if non-nil, zero value otherwise.

### GetCheckedAtOk

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) GetCheckedAtOk() (*string, bool)`

GetCheckedAtOk returns a tuple with the CheckedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCheckedAt

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) SetCheckedAt(v string)`

SetCheckedAt sets CheckedAt field to given value.

### HasCheckedAt

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) HasCheckedAt() bool`

HasCheckedAt returns a boolean if a field has been set.

### GetReconnectRecommended

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) GetReconnectRecommended() bool`

GetReconnectRecommended returns the ReconnectRecommended field if non-nil, zero value otherwise.

### GetReconnectRecommendedOk

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) GetReconnectRecommendedOk() (*bool, bool)`

GetReconnectRecommendedOk returns a tuple with the ReconnectRecommended field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReconnectRecommended

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) SetReconnectRecommended(v bool)`

SetReconnectRecommended sets ReconnectRecommended field to given value.

### HasReconnectRecommended

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) HasReconnectRecommended() bool`

HasReconnectRecommended returns a boolean if a field has been set.

### GetSelectedDestinationId

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) GetSelectedDestinationId() string`

GetSelectedDestinationId returns the SelectedDestinationId field if non-nil, zero value otherwise.

### GetSelectedDestinationIdOk

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) GetSelectedDestinationIdOk() (*string, bool)`

GetSelectedDestinationIdOk returns a tuple with the SelectedDestinationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSelectedDestinationId

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) SetSelectedDestinationId(v string)`

SetSelectedDestinationId sets SelectedDestinationId field to given value.

### HasSelectedDestinationId

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) HasSelectedDestinationId() bool`

HasSelectedDestinationId returns a boolean if a field has been set.

### GetSelectedDestinationName

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) GetSelectedDestinationName() string`

GetSelectedDestinationName returns the SelectedDestinationName field if non-nil, zero value otherwise.

### GetSelectedDestinationNameOk

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) GetSelectedDestinationNameOk() (*string, bool)`

GetSelectedDestinationNameOk returns a tuple with the SelectedDestinationName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSelectedDestinationName

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) SetSelectedDestinationName(v string)`

SetSelectedDestinationName sets SelectedDestinationName field to given value.

### HasSelectedDestinationName

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) HasSelectedDestinationName() bool`

HasSelectedDestinationName returns a boolean if a field has been set.

### GetMissingScopes

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) GetMissingScopes() []string`

GetMissingScopes returns the MissingScopes field if non-nil, zero value otherwise.

### GetMissingScopesOk

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) GetMissingScopesOk() (*[]string, bool)`

GetMissingScopesOk returns a tuple with the MissingScopes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMissingScopes

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) SetMissingScopes(v []string)`

SetMissingScopes sets MissingScopes field to given value.

### HasMissingScopes

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) HasMissingScopes() bool`

HasMissingScopes returns a boolean if a field has been set.

### GetMissingPermissions

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) GetMissingPermissions() []string`

GetMissingPermissions returns the MissingPermissions field if non-nil, zero value otherwise.

### GetMissingPermissionsOk

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) GetMissingPermissionsOk() (*[]string, bool)`

GetMissingPermissionsOk returns a tuple with the MissingPermissions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMissingPermissions

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) SetMissingPermissions(v []string)`

SetMissingPermissions sets MissingPermissions field to given value.

### HasMissingPermissions

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) HasMissingPermissions() bool`

HasMissingPermissions returns a boolean if a field has been set.

### GetMissingDestinations

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) GetMissingDestinations() []string`

GetMissingDestinations returns the MissingDestinations field if non-nil, zero value otherwise.

### GetMissingDestinationsOk

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) GetMissingDestinationsOk() (*[]string, bool)`

GetMissingDestinationsOk returns a tuple with the MissingDestinations field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMissingDestinations

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) SetMissingDestinations(v []string)`

SetMissingDestinations sets MissingDestinations field to given value.

### HasMissingDestinations

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) HasMissingDestinations() bool`

HasMissingDestinations returns a boolean if a field has been set.

### GetIssues

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) GetIssues() []ListFacebookPages200ResponseAnyOfDataReadinessIssuesInner`

GetIssues returns the Issues field if non-nil, zero value otherwise.

### GetIssuesOk

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) GetIssuesOk() (*[]ListFacebookPages200ResponseAnyOfDataReadinessIssuesInner, bool)`

GetIssuesOk returns a tuple with the Issues field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIssues

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) SetIssues(v []ListFacebookPages200ResponseAnyOfDataReadinessIssuesInner)`

SetIssues sets Issues field to given value.

### HasIssues

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) HasIssues() bool`

HasIssues returns a boolean if a field has been set.

### GetCapabilities

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) GetCapabilities() []ListFacebookPages200ResponseAnyOfDataReadinessCapabilitiesInner`

GetCapabilities returns the Capabilities field if non-nil, zero value otherwise.

### GetCapabilitiesOk

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) GetCapabilitiesOk() (*[]ListFacebookPages200ResponseAnyOfDataReadinessCapabilitiesInner, bool)`

GetCapabilitiesOk returns a tuple with the Capabilities field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCapabilities

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) SetCapabilities(v []ListFacebookPages200ResponseAnyOfDataReadinessCapabilitiesInner)`

SetCapabilities sets Capabilities field to given value.

### HasCapabilities

`func (o *ListFacebookPages200ResponseAnyOfDataReadiness) HasCapabilities() bool`

HasCapabilities returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


