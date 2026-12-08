

# ProjectDetails

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **String** |  |  [optional]
**name** | **String** |  |  [optional]
**slug** | **String** |  |  [optional]
**mainFormat** | **String** |  |  [optional]
**projectImageUrl** | **String** |  |  [optional]
**media** | **String** |  |  [optional]
**account** | [**Account**](Account.md) |  |  [optional]
**space** | [**Space1**](Space1.md) |  |  [optional]
**pointOfContact** | [**UserPreview**](UserPreview.md) |  |  [optional]
**createdAt** | [**OffsetDateTime**](OffsetDateTime.md) |  |  [optional]
**updatedAt** | [**OffsetDateTime**](OffsetDateTime.md) |  |  [optional]
**sharesTranslationMemory** | **Boolean** |  |  [optional]
**machineTranslationEnabled** | **Boolean** |  |  [optional]
**zeroPluralFormEnabled** | **Boolean** |  |  [optional]
**enableAllDataTypeTranslationKeysForTranslators** | **Boolean** |  |  [optional]
**enableIcuMessageFormat** | **Boolean** |  |  [optional]
**enableBranching** | **Boolean** |  |  [optional]
**protectMasterBranch** | **Boolean** |  |  [optional]
**autotranslateEnabled** | **Boolean** |  |  [optional]
**autotranslateCheckNewTranslationKeys** | **Boolean** |  |  [optional]
**autotranslateCheckNewUploads** | **Boolean** |  |  [optional]
**autotranslateCheckNewLocales** | **Boolean** |  |  [optional]
**autotranslateMarkAsUnverified** | **Boolean** |  |  [optional]
**autotranslateUseMachineTranslation** | **Boolean** |  |  [optional]
**autotranslateUseTranslationMemory** | **Boolean** |  |  [optional]
**autotranslateOverwriteUnverifiedTranslations** | **Boolean** |  |  [optional]
**fallbackForUnverifiedTranslations** | **Boolean** |  |  [optional]
**autocompleteJobEnabled** | **Boolean** |  |  [optional]
**defaultEncoding** | **String** |  |  [optional]
**cldrVersion** | **String** |  |  [optional]
**translationKeysSortCollation** | [**TranslationKeysSortCollationEnum**](#TranslationKeysSortCollationEnum) |  |  [optional]
**jobLockingEnabled** | **Boolean** |  |  [optional]
**placeholderStyles** | **List&lt;String&gt;** |  |  [optional]
**branch** | [**Branch**](Branch.md) |  |  [optional]
**note** | [**Note**](Note.md) |  |  [optional]
**contentGroupId** | **String** | Identifier of the Content group connected to this project. Returns null when no content group is set. For branch projects, the value is inherited from the main project.  |  [optional]



## Enum: TranslationKeysSortCollationEnum

Name | Value
---- | -----
GENERAL_CI | &quot;general_ci&quot;
UNICODE_CI | &quot;unicode_ci&quot;



