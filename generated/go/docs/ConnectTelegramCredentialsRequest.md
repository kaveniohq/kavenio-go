# ConnectTelegramCredentialsRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ProfileId** | **NullableString** |  | 
**BotToken** | **string** |  | 
**ChatId** | Pointer to **string** |  | [optional] 
**DisplayName** | Pointer to **string** |  | [optional] 
**ApiBaseUrl** | Pointer to **string** |  | [optional] 

## Methods

### NewConnectTelegramCredentialsRequest

`func NewConnectTelegramCredentialsRequest(profileId NullableString, botToken string, ) *ConnectTelegramCredentialsRequest`

NewConnectTelegramCredentialsRequest instantiates a new ConnectTelegramCredentialsRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewConnectTelegramCredentialsRequestWithDefaults

`func NewConnectTelegramCredentialsRequestWithDefaults() *ConnectTelegramCredentialsRequest`

NewConnectTelegramCredentialsRequestWithDefaults instantiates a new ConnectTelegramCredentialsRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetProfileId

`func (o *ConnectTelegramCredentialsRequest) GetProfileId() string`

GetProfileId returns the ProfileId field if non-nil, zero value otherwise.

### GetProfileIdOk

`func (o *ConnectTelegramCredentialsRequest) GetProfileIdOk() (*string, bool)`

GetProfileIdOk returns a tuple with the ProfileId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProfileId

`func (o *ConnectTelegramCredentialsRequest) SetProfileId(v string)`

SetProfileId sets ProfileId field to given value.


### SetProfileIdNil

`func (o *ConnectTelegramCredentialsRequest) SetProfileIdNil(b bool)`

 SetProfileIdNil sets the value for ProfileId to be an explicit nil

### UnsetProfileId
`func (o *ConnectTelegramCredentialsRequest) UnsetProfileId()`

UnsetProfileId ensures that no value is present for ProfileId, not even an explicit nil
### GetBotToken

`func (o *ConnectTelegramCredentialsRequest) GetBotToken() string`

GetBotToken returns the BotToken field if non-nil, zero value otherwise.

### GetBotTokenOk

`func (o *ConnectTelegramCredentialsRequest) GetBotTokenOk() (*string, bool)`

GetBotTokenOk returns a tuple with the BotToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBotToken

`func (o *ConnectTelegramCredentialsRequest) SetBotToken(v string)`

SetBotToken sets BotToken field to given value.


### GetChatId

`func (o *ConnectTelegramCredentialsRequest) GetChatId() string`

GetChatId returns the ChatId field if non-nil, zero value otherwise.

### GetChatIdOk

`func (o *ConnectTelegramCredentialsRequest) GetChatIdOk() (*string, bool)`

GetChatIdOk returns a tuple with the ChatId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChatId

`func (o *ConnectTelegramCredentialsRequest) SetChatId(v string)`

SetChatId sets ChatId field to given value.

### HasChatId

`func (o *ConnectTelegramCredentialsRequest) HasChatId() bool`

HasChatId returns a boolean if a field has been set.

### GetDisplayName

`func (o *ConnectTelegramCredentialsRequest) GetDisplayName() string`

GetDisplayName returns the DisplayName field if non-nil, zero value otherwise.

### GetDisplayNameOk

`func (o *ConnectTelegramCredentialsRequest) GetDisplayNameOk() (*string, bool)`

GetDisplayNameOk returns a tuple with the DisplayName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplayName

`func (o *ConnectTelegramCredentialsRequest) SetDisplayName(v string)`

SetDisplayName sets DisplayName field to given value.

### HasDisplayName

`func (o *ConnectTelegramCredentialsRequest) HasDisplayName() bool`

HasDisplayName returns a boolean if a field has been set.

### GetApiBaseUrl

`func (o *ConnectTelegramCredentialsRequest) GetApiBaseUrl() string`

GetApiBaseUrl returns the ApiBaseUrl field if non-nil, zero value otherwise.

### GetApiBaseUrlOk

`func (o *ConnectTelegramCredentialsRequest) GetApiBaseUrlOk() (*string, bool)`

GetApiBaseUrlOk returns a tuple with the ApiBaseUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiBaseUrl

`func (o *ConnectTelegramCredentialsRequest) SetApiBaseUrl(v string)`

SetApiBaseUrl sets ApiBaseUrl field to given value.

### HasApiBaseUrl

`func (o *ConnectTelegramCredentialsRequest) HasApiBaseUrl() bool`

HasApiBaseUrl returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


