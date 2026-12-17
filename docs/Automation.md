

# Automation

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **String** |  |  [optional]
**name** | **String** |  |  [optional]
**status** | [**StatusEnum**](#StatusEnum) |  |  [optional]
**trigger** | [**TriggerEnum**](#TriggerEnum) |  |  [optional]
**statusFilters** | [**List&lt;StatusFiltersEnum&gt;**](#List&lt;StatusFiltersEnum&gt;) | translation key statuses used to filter keys that are added to jobs |  [optional]
**projectId** | **String** |  |  [optional]
**projectIds** | **List&lt;String&gt;** | All project IDs the automation applies to. Returned alongside the singular &#x60;project_id&#x60; for backwards compatibility. |  [optional]
**jobTemplateId** | **String** |  |  [optional]
**jobOwnerId** | **String** | User ID of the job owner that newly created jobs are assigned to. |  [optional]
**includeOnlyUpdatedLocales** | **Boolean** | When &#x60;true&#x60;, the automation only acts on locales that changed since its last run. |  [optional]
**includeBranches** | **Boolean** | When true, the automation targets branches of the configured projects in addition to the main project. Requires the designated job owner to have permission to create jobs in branches for every configured project.  |  [optional]
**tags** | **List&lt;String&gt;** |  |  [optional]
**cronSchedule** | **String** |  |  [optional]
**timeZone** | **String** |  |  [optional]
**minimumKeyCount** | **Integer** | Minimum number of keys a scheduled run needs to create a job. Only set for &#x60;schedule&#x60; automations. |  [optional]
**createdAt** | [**OffsetDateTime**](OffsetDateTime.md) |  |  [optional]
**updatedAt** | [**OffsetDateTime**](OffsetDateTime.md) |  |  [optional]



## Enum: StatusEnum

Name | Value
---- | -----
INACTIVE | &quot;inactive&quot;
ACTIVE | &quot;active&quot;
ERROR | &quot;error&quot;



## Enum: TriggerEnum

Name | Value
---- | -----
SCHEDULE | &quot;schedule&quot;
UPLOAD | &quot;upload&quot;
UPLOAD_BATCH | &quot;upload_batch&quot;



## Enum: List&lt;StatusFiltersEnum&gt;

Name | Value
---- | -----
UNVERIFIED | &quot;unverified&quot;
UNTRANSLATED | &quot;untranslated&quot;
READY_FOR_REVIEW | &quot;ready_for_review&quot;



