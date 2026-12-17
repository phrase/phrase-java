

# AutomationsCreateParameters1

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **String** | name of the automation |  [optional]
**trigger** | [**TriggerEnum**](#TriggerEnum) |  |  [optional]
**projectIds** | **List&lt;String&gt;** | List of project IDs to associate with the automation. Providing more than one project ID requires the &#x60;advanced_job_automation&#x60; plan feature; accounts without this feature receive a 422 response with error field &#x60;project_ids&#x60;.  |  [optional]
**jobTemplateId** | **String** | id of job template that the automation uses to create jobs from |  [optional]
**statusFilters** | [**List&lt;StatusFiltersEnum&gt;**](#List&lt;StatusFiltersEnum&gt;) | translation key statuses used to filter keys that are added to jobs |  [optional]
**tags** | **List&lt;String&gt;** | used to filter which keys are added to jobs |  [optional]
**cronSchedule** | **String** | along with time_zone, specifies when the scheduled automation is supposed to run |  [optional]
**minimumKeyCount** | **Integer** | Only for &#x60;schedule&#x60; automations. A scheduled run that would add fewer keys than this to a job is skipped; its event has &#x60;skip_reason: below_minimum_key_count&#x60;. Between 1 and 500000. Defaults to 1.  |  [optional]
**timeZone** | **String** | along with cron_schedule, specifies when the scheduled automation is supposed to run |  [optional]
**jobOwnerId** | **String** | User ID of the job owner that newly created jobs are assigned to.  |  [optional]
**includeOnlyUpdatedLocales** | **Boolean** | When &#x60;true&#x60;, the automation only acts on locales that changed since its last run.  |  [optional]
**includeBranches** | **Boolean** | When true, the automation also runs against branches of the configured projects. The designated job owner must have permission to create jobs in branches for every configured project; otherwise the request is rejected with 403.  |  [optional]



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



