

# ScreenshotUpdateParameters

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**branch** | **String** | specify the branch to use |  [optional]
**name** | **String** | Display name of the screenshot. Must be unique within the project (case-insensitive). Must not be empty. Omit to leave unchanged. |  [optional]
**description** | **String** | Description of the screenshot. Send an empty string or &#x60;null&#x60; to clear the value; omit the field to leave it unchanged. The Phrase CLI drops &#x60;null&#x60; values before sending, so use an empty string there. |  [optional]
**filename** | [**File**](File.md) | Ignored. The image file of an existing screenshot cannot be changed; delete the screenshot and create a new one instead. |  [optional]



