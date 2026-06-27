# CreatePostRequestPlatformsInnerOneOfPlatformSpecificData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ReplyToTweetId** | Pointer to **string** |  | [optional] 
**QuoteTweetId** | Pointer to **string** |  | [optional] 
**MediaIds** | Pointer to **[]string** |  | [optional] 
**ReplySettings** | Pointer to **string** |  | [optional] 
**ThreadItems** | Pointer to [**[]CreatePostRequestPlatformsInnerOneOfPlatformSpecificDataThreadItemsInner**](CreatePostRequestPlatformsInnerOneOfPlatformSpecificDataThreadItemsInner.md) |  | [optional] 
**Poll** | Pointer to [**CreatePostRequestPlatformsInnerOneOfPlatformSpecificDataPoll**](CreatePostRequestPlatformsInnerOneOfPlatformSpecificDataPoll.md) |  | [optional] 
**LongVideo** | Pointer to **bool** |  | [optional] 
**PaidPartnership** | Pointer to **bool** |  | [optional] 
**MadeWithAi** | Pointer to **bool** |  | [optional] 
**FirstComment** | Pointer to **string** |  | [optional] 
**SensitiveMedia** | Pointer to [**ListPosts200ResponseAnyOfDataPostsInnerTargetsInnerPlatformSpecificDataAnyOfSensitiveMedia**](ListPosts200ResponseAnyOfDataPostsInnerTargetsInnerPlatformSpecificDataAnyOfSensitiveMedia.md) |  | [optional] 

## Methods

### NewCreatePostRequestPlatformsInnerOneOfPlatformSpecificData

`func NewCreatePostRequestPlatformsInnerOneOfPlatformSpecificData() *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData`

NewCreatePostRequestPlatformsInnerOneOfPlatformSpecificData instantiates a new CreatePostRequestPlatformsInnerOneOfPlatformSpecificData object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreatePostRequestPlatformsInnerOneOfPlatformSpecificDataWithDefaults

`func NewCreatePostRequestPlatformsInnerOneOfPlatformSpecificDataWithDefaults() *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData`

NewCreatePostRequestPlatformsInnerOneOfPlatformSpecificDataWithDefaults instantiates a new CreatePostRequestPlatformsInnerOneOfPlatformSpecificData object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetReplyToTweetId

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) GetReplyToTweetId() string`

GetReplyToTweetId returns the ReplyToTweetId field if non-nil, zero value otherwise.

### GetReplyToTweetIdOk

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) GetReplyToTweetIdOk() (*string, bool)`

GetReplyToTweetIdOk returns a tuple with the ReplyToTweetId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReplyToTweetId

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) SetReplyToTweetId(v string)`

SetReplyToTweetId sets ReplyToTweetId field to given value.

### HasReplyToTweetId

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) HasReplyToTweetId() bool`

HasReplyToTweetId returns a boolean if a field has been set.

### GetQuoteTweetId

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) GetQuoteTweetId() string`

GetQuoteTweetId returns the QuoteTweetId field if non-nil, zero value otherwise.

### GetQuoteTweetIdOk

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) GetQuoteTweetIdOk() (*string, bool)`

GetQuoteTweetIdOk returns a tuple with the QuoteTweetId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQuoteTweetId

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) SetQuoteTweetId(v string)`

SetQuoteTweetId sets QuoteTweetId field to given value.

### HasQuoteTweetId

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) HasQuoteTweetId() bool`

HasQuoteTweetId returns a boolean if a field has been set.

### GetMediaIds

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) GetMediaIds() []string`

GetMediaIds returns the MediaIds field if non-nil, zero value otherwise.

### GetMediaIdsOk

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) GetMediaIdsOk() (*[]string, bool)`

GetMediaIdsOk returns a tuple with the MediaIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMediaIds

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) SetMediaIds(v []string)`

SetMediaIds sets MediaIds field to given value.

### HasMediaIds

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) HasMediaIds() bool`

HasMediaIds returns a boolean if a field has been set.

### GetReplySettings

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) GetReplySettings() string`

GetReplySettings returns the ReplySettings field if non-nil, zero value otherwise.

### GetReplySettingsOk

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) GetReplySettingsOk() (*string, bool)`

GetReplySettingsOk returns a tuple with the ReplySettings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReplySettings

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) SetReplySettings(v string)`

SetReplySettings sets ReplySettings field to given value.

### HasReplySettings

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) HasReplySettings() bool`

HasReplySettings returns a boolean if a field has been set.

### GetThreadItems

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) GetThreadItems() []CreatePostRequestPlatformsInnerOneOfPlatformSpecificDataThreadItemsInner`

GetThreadItems returns the ThreadItems field if non-nil, zero value otherwise.

### GetThreadItemsOk

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) GetThreadItemsOk() (*[]CreatePostRequestPlatformsInnerOneOfPlatformSpecificDataThreadItemsInner, bool)`

GetThreadItemsOk returns a tuple with the ThreadItems field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetThreadItems

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) SetThreadItems(v []CreatePostRequestPlatformsInnerOneOfPlatformSpecificDataThreadItemsInner)`

SetThreadItems sets ThreadItems field to given value.

### HasThreadItems

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) HasThreadItems() bool`

HasThreadItems returns a boolean if a field has been set.

### GetPoll

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) GetPoll() CreatePostRequestPlatformsInnerOneOfPlatformSpecificDataPoll`

GetPoll returns the Poll field if non-nil, zero value otherwise.

### GetPollOk

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) GetPollOk() (*CreatePostRequestPlatformsInnerOneOfPlatformSpecificDataPoll, bool)`

GetPollOk returns a tuple with the Poll field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPoll

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) SetPoll(v CreatePostRequestPlatformsInnerOneOfPlatformSpecificDataPoll)`

SetPoll sets Poll field to given value.

### HasPoll

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) HasPoll() bool`

HasPoll returns a boolean if a field has been set.

### GetLongVideo

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) GetLongVideo() bool`

GetLongVideo returns the LongVideo field if non-nil, zero value otherwise.

### GetLongVideoOk

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) GetLongVideoOk() (*bool, bool)`

GetLongVideoOk returns a tuple with the LongVideo field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLongVideo

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) SetLongVideo(v bool)`

SetLongVideo sets LongVideo field to given value.

### HasLongVideo

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) HasLongVideo() bool`

HasLongVideo returns a boolean if a field has been set.

### GetPaidPartnership

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) GetPaidPartnership() bool`

GetPaidPartnership returns the PaidPartnership field if non-nil, zero value otherwise.

### GetPaidPartnershipOk

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) GetPaidPartnershipOk() (*bool, bool)`

GetPaidPartnershipOk returns a tuple with the PaidPartnership field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPaidPartnership

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) SetPaidPartnership(v bool)`

SetPaidPartnership sets PaidPartnership field to given value.

### HasPaidPartnership

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) HasPaidPartnership() bool`

HasPaidPartnership returns a boolean if a field has been set.

### GetMadeWithAi

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) GetMadeWithAi() bool`

GetMadeWithAi returns the MadeWithAi field if non-nil, zero value otherwise.

### GetMadeWithAiOk

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) GetMadeWithAiOk() (*bool, bool)`

GetMadeWithAiOk returns a tuple with the MadeWithAi field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMadeWithAi

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) SetMadeWithAi(v bool)`

SetMadeWithAi sets MadeWithAi field to given value.

### HasMadeWithAi

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) HasMadeWithAi() bool`

HasMadeWithAi returns a boolean if a field has been set.

### GetFirstComment

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) GetFirstComment() string`

GetFirstComment returns the FirstComment field if non-nil, zero value otherwise.

### GetFirstCommentOk

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) GetFirstCommentOk() (*string, bool)`

GetFirstCommentOk returns a tuple with the FirstComment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirstComment

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) SetFirstComment(v string)`

SetFirstComment sets FirstComment field to given value.

### HasFirstComment

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) HasFirstComment() bool`

HasFirstComment returns a boolean if a field has been set.

### GetSensitiveMedia

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) GetSensitiveMedia() ListPosts200ResponseAnyOfDataPostsInnerTargetsInnerPlatformSpecificDataAnyOfSensitiveMedia`

GetSensitiveMedia returns the SensitiveMedia field if non-nil, zero value otherwise.

### GetSensitiveMediaOk

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) GetSensitiveMediaOk() (*ListPosts200ResponseAnyOfDataPostsInnerTargetsInnerPlatformSpecificDataAnyOfSensitiveMedia, bool)`

GetSensitiveMediaOk returns a tuple with the SensitiveMedia field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSensitiveMedia

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) SetSensitiveMedia(v ListPosts200ResponseAnyOfDataPostsInnerTargetsInnerPlatformSpecificDataAnyOfSensitiveMedia)`

SetSensitiveMedia sets SensitiveMedia field to given value.

### HasSensitiveMedia

`func (o *CreatePostRequestPlatformsInnerOneOfPlatformSpecificData) HasSensitiveMedia() bool`

HasSensitiveMedia returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


