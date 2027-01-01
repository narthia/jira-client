---
"@narthia/jira-client": major
---

Synced jira-platform-v2, jira-platform-v3, jira-service-desk, and jira-software with upstream Atlassian OpenAPI specs. This release includes breaking changes to workflow draft fields and custom-field default-value payloads.

- Added 82 export(s).
- Changed 66 existing export(s): 38 callable/service exports and 28 type definitions.

Added:

- `./jira-platform-v3/services/agents#getRepositories`
- `./jira-platform-v3/services/agents#searchAgentSessions`
- `./jira-platform-v2#ContextDefaultValueUpdate`
- `./jira-platform-v2#IssueTypeDefaultValueCascadingOptionPayload`
- `./jira-platform-v2#IssueTypeDefaultValueDatePickerPayload`
- `./jira-platform-v2#IssueTypeDefaultValueDateTimePickerPayload`
- `./jira-platform-v2#IssueTypeDefaultValueFloatPayload`
- `./jira-platform-v2#IssueTypeDefaultValueForgeDateFieldPayload`
- `./jira-platform-v2#IssueTypeDefaultValueForgeDateTimeFieldPayload`
- `./jira-platform-v2#IssueTypeDefaultValueForgeGroupFieldPayload`
- `./jira-platform-v2#IssueTypeDefaultValueForgeMultiGroupFieldPayload`
- `./jira-platform-v2#IssueTypeDefaultValueForgeMultiStringFieldPayload`
- `./jira-platform-v2#IssueTypeDefaultValueForgeMultiUserFieldPayload`
- `./jira-platform-v2#IssueTypeDefaultValueForgeNumberFieldPayload`
- `./jira-platform-v2#IssueTypeDefaultValueForgeObjectFieldPayload`
- `./jira-platform-v2#IssueTypeDefaultValueForgeStringFieldPayload`
- `./jira-platform-v2#IssueTypeDefaultValueForgeUserFieldPayload`
- `./jira-platform-v2#IssueTypeDefaultValueLabelsPayload`
- `./jira-platform-v2#IssueTypeDefaultValueLongTextPayload`
- `./jira-platform-v2#IssueTypeDefaultValueMultiUserPickerPayload`
- `./jira-platform-v2#IssueTypeDefaultValueMultipleGroupPickerPayload`
- `./jira-platform-v2#IssueTypeDefaultValueMultipleOptionPayload`
- `./jira-platform-v2#IssueTypeDefaultValueMultipleVersionPayload`
- `./jira-platform-v2#IssueTypeDefaultValuePayload`
- `./jira-platform-v2#IssueTypeDefaultValueProjectPayload`
- `./jira-platform-v2#IssueTypeDefaultValueReadOnlyPayload`
- `./jira-platform-v2#IssueTypeDefaultValueSingleGroupPickerPayload`
- `./jira-platform-v2#IssueTypeDefaultValueSingleOptionPayload`
- `./jira-platform-v2#IssueTypeDefaultValueSingleUserPickerPayload`
- `./jira-platform-v2#IssueTypeDefaultValueSingleVersionPayload`
- `./jira-platform-v2#IssueTypeDefaultValueTextAreaPayload`
- `./jira-platform-v2#IssueTypeDefaultValueTextFieldPayload`
- `./jira-platform-v2#IssueTypeDefaultValueUrlPayload`
- `./jira-platform-v2#WorkflowChangeSummary`
- `./jira-platform-v3#AgentSessionModelOption`
- `./jira-platform-v3#AgentSessionModelSelection`
- `./jira-platform-v3#AgentSessionPendingInteraction`
- `./jira-platform-v3#AgentSessionPendingQuestion`
- `./jira-platform-v3#AgentSessionQuestionOption`
- `./jira-platform-v3#AgentSessionRepositories`
- `./jira-platform-v3#AgentSessionRepositoriesAgent`
- `./jira-platform-v3#AgentSessionRepositoryChoice`
- `./jira-platform-v3#AgentSessionRepositorySearch`
- `./jira-platform-v3#AgentSessionRepositorySelection`
- `./jira-platform-v3#AgentSessionSearchRequest`
- `./jira-platform-v3#AgentSessionSearchResponse`
- `./jira-platform-v3#AgentSessionSearchWorkItem`
- `./jira-platform-v3#AgentSessionSearchWorkItemError`
- `./jira-platform-v3#AgentSessionSearchWorkItemResult`
- `./jira-platform-v3#AgentSessionSummary`
- `./jira-platform-v3#ContextDefaultValueUpdate`
- `./jira-platform-v3#IssueTypeDefaultValueCascadingOptionPayload`
- `./jira-platform-v3#IssueTypeDefaultValueDatePickerPayload`
- `./jira-platform-v3#IssueTypeDefaultValueDateTimePickerPayload`
- `./jira-platform-v3#IssueTypeDefaultValueFloatPayload`
- `./jira-platform-v3#IssueTypeDefaultValueForgeDateFieldPayload`
- `./jira-platform-v3#IssueTypeDefaultValueForgeDateTimeFieldPayload`
- `./jira-platform-v3#IssueTypeDefaultValueForgeGroupFieldPayload`
- `./jira-platform-v3#IssueTypeDefaultValueForgeMultiGroupFieldPayload`
- `./jira-platform-v3#IssueTypeDefaultValueForgeMultiStringFieldPayload`
- `./jira-platform-v3#IssueTypeDefaultValueForgeMultiUserFieldPayload`
- `./jira-platform-v3#IssueTypeDefaultValueForgeNumberFieldPayload`
- `./jira-platform-v3#IssueTypeDefaultValueForgeObjectFieldPayload`
- `./jira-platform-v3#IssueTypeDefaultValueForgeStringFieldPayload`
- `./jira-platform-v3#IssueTypeDefaultValueForgeUserFieldPayload`
- `./jira-platform-v3#IssueTypeDefaultValueLabelsPayload`
- `./jira-platform-v3#IssueTypeDefaultValueLongTextPayload`
- `./jira-platform-v3#IssueTypeDefaultValueMultiUserPickerPayload`
- `./jira-platform-v3#IssueTypeDefaultValueMultipleGroupPickerPayload`
- `./jira-platform-v3#IssueTypeDefaultValueMultipleOptionPayload`
- `./jira-platform-v3#IssueTypeDefaultValueMultipleVersionPayload`
- `./jira-platform-v3#IssueTypeDefaultValuePayload`
- `./jira-platform-v3#IssueTypeDefaultValueProjectPayload`
- `./jira-platform-v3#IssueTypeDefaultValueReadOnlyPayload`
- `./jira-platform-v3#IssueTypeDefaultValueSingleGroupPickerPayload`
- `./jira-platform-v3#IssueTypeDefaultValueSingleOptionPayload`
- `./jira-platform-v3#IssueTypeDefaultValueSingleUserPickerPayload`
- `./jira-platform-v3#IssueTypeDefaultValueSingleVersionPayload`
- `./jira-platform-v3#IssueTypeDefaultValueTextAreaPayload`
- `./jira-platform-v3#IssueTypeDefaultValueTextFieldPayload`
- `./jira-platform-v3#IssueTypeDefaultValueUrlPayload`
- `./jira-platform-v3#WorkflowChangeSummary`

Changed callable/service exports:

- `./jira-platform-v2/services/field-schemes#createFieldSchemesService`
- `./jira-platform-v2/services/field-schemes#searchFieldAssociationSchemeProjects`
- `./jira-platform-v2/services/issue-custom-field-options#createIssueCustomFieldOptionsService`
- `./jira-platform-v2/services/issue-custom-field-options#getOptionsForContext`
- `./jira-platform-v2/services/issues#assignIssue`
- `./jira-platform-v2/services/issues#createIssue`
- `./jira-platform-v2/services/issues#createIssues`
- `./jira-platform-v2/services/issues#createIssuesService`
- `./jira-platform-v2/services/issues#deleteIssue`
- `./jira-platform-v2/services/issues#doTransition`
- `./jira-platform-v2/services/jql#createJqlService`
- `./jira-platform-v2/services/jql#getFieldAutoCompleteForQueryString`
- `./jira-platform-v2/services/projects#createProjectsService`
- `./jira-platform-v2/services/projects#searchProjects`
- `./jira-platform-v2/services/workflow-transition-rules#createWorkflowTransitionRulesService`
- `./jira-platform-v2/services/workflow-transition-rules#getWorkflowTransitionRuleConfigurations`
- `./jira-platform-v2#createPlatformV2Sdk`
- `./jira-platform-v3/services/agents#createAgentsService`
- `./jira-platform-v3/services/field-schemes#createFieldSchemesService`
- `./jira-platform-v3/services/field-schemes#searchFieldAssociationSchemeProjects`
- `./jira-platform-v3/services/issue-custom-field-options#createIssueCustomFieldOptionsService`
- `./jira-platform-v3/services/issue-custom-field-options#getOptionsForContext`
- `./jira-platform-v3/services/issues#assignIssue`
- `./jira-platform-v3/services/issues#createIssue`
- `./jira-platform-v3/services/issues#createIssues`
- `./jira-platform-v3/services/issues#createIssuesService`
- `./jira-platform-v3/services/issues#deleteIssue`
- `./jira-platform-v3/services/issues#doTransition`
- `./jira-platform-v3/services/jql#createJqlService`
- `./jira-platform-v3/services/jql#getFieldAutoCompleteForQueryString`
- `./jira-platform-v3/services/projects#createProjectsService`
- `./jira-platform-v3/services/projects#searchProjects`
- `./jira-platform-v3/services/workflow-transition-rules#createWorkflowTransitionRulesService`
- `./jira-platform-v3/services/workflow-transition-rules#getWorkflowTransitionRuleConfigurations`
- `./jira-platform-v3#createPlatformV3Sdk`
- `./jira-service-desk/services/request#createRequestService`
- `./jira-service-desk/services/request#getCustomerRequests`
- `./jira-service-desk#createServiceDeskSdk`

Changed type exports:

- `./jira-platform-v2#AddIssueTypesToContext`
- `./jira-platform-v2#CreateProjectDetails`
- `./jira-platform-v2#CreateSchedulingRequest`
- `./jira-platform-v2#CustomFieldContextDefaultValueForgeUserField`
- `./jira-platform-v2#CustomFieldContextDefaultValuesUpdate`
- `./jira-platform-v2#CustomFieldContextSingleUserPickerDefaults`
- `./jira-platform-v2#GetSchedulingResponse`
- `./jira-platform-v2#IssueTypeDefaultValue`
- `./jira-platform-v2#IssueTypeDefaultValueUpdate`
- `./jira-platform-v2#ServerInformation`
- `./jira-platform-v2#WorkflowDocumentDto`
- `./jira-platform-v2#WorkflowHistoryItemDto`
- `./jira-platform-v2#WorkflowId`
- `./jira-platform-v2#WorkflowUpdate`
- `./jira-platform-v3#AddIssueTypesToContext`
- `./jira-platform-v3#CreateProjectDetails`
- `./jira-platform-v3#CreateSchedulingRequest`
- `./jira-platform-v3#CustomFieldContextDefaultValueForgeUserField`
- `./jira-platform-v3#CustomFieldContextDefaultValuesUpdate`
- `./jira-platform-v3#CustomFieldContextSingleUserPickerDefaults`
- `./jira-platform-v3#GetSchedulingResponse`
- `./jira-platform-v3#IssueTypeDefaultValue`
- `./jira-platform-v3#IssueTypeDefaultValueUpdate`
- `./jira-platform-v3#ServerInformation`
- `./jira-platform-v3#WorkflowDocumentDto`
- `./jira-platform-v3#WorkflowHistoryItemDto`
- `./jira-platform-v3#WorkflowId`
- `./jira-platform-v3#WorkflowUpdate`

**Breaking: workflow draft support was removed.** `getWorkflowTransitionRuleConfigurations` and its service method no longer accept `draft`, and `WorkflowId` no longer includes `draft`. Remove the field from affected calls and workflow rule payloads.

**Breaking: custom-field defaults now use typed payloads grouped by context.** `CustomFieldContextDefaultValuesUpdate` now requires `contexts: ContextDefaultValueUpdate[]`; each group carries `contextId`, required `defaultValues`, and an optional `mode` of `merge` or `replace`. `IssueTypeDefaultValueUpdate` no longer carries `contextId`, adds `operation` (`set` or `removeOverride`), and accepts `IssueTypeDefaultValuePayload | null`. `IssueTypeDefaultValue.value` accepts the same typed payload or `null`. Callers of `setContextDefaultValues` need to move `contextId` from each default item into its enclosing context group and use the typed payload that matches the custom field. The new payload types cover single and multiple option, user, group, and version pickers; cascading options; date and date-time fields; URL, project, number, label, text, and read-only fields; and the corresponding Forge field types. `userFilter` is now optional on `CustomFieldContextDefaultValueForgeUserField` and `CustomFieldContextSingleUserPickerDefaults`, and `UserFilter`, `versionOrder`, and the singular default-value endpoint are documented as deprecated.

**Breaking: `AddIssueTypesToContext` no longer accepts `defaultValue`.** `isAnyIssueType` now replaces context applicability with all issue types and is mutually exclusive with `issueTypeIds`.

**Breaking: `CreateProjectDetails.projectTemplateKey` no longer includes `com.atlassian.servicedesk:simplified-it-service-management-operations`.** Callers using that removed template key need to select another supported template.

`jira-platform-v3` adds `searchAgentSessions` and `getRepositories` to the `agents` service. `searchAgentSessions` lists public summaries of supported agent sessions for 1 to 20 work items with an independent cursor per work item. `getRepositories` returns verified repository choices or validates a selected repository for a pending repository question. `createAgentsService` and `createPlatformV3Sdk` expose both methods, and 16 `AgentSession*` types describe session summaries, pending interactions and questions, model options, repository search and selection state, cursors, and per-work-item errors.

Both Jira platform SDKs add optional request fields. `searchFieldAssociationSchemeProjects` accepts `query` for case-insensitive project name, key, or ID matching. `getOptionsForContext` accepts `query` for case-insensitive literal option-value matching. `getFieldAutoCompleteForQueryString` accepts the experimental `maxResults` hint, capped at 50 with a default of 15. `searchProjects` accepts the experimental `nullsLast` flag when ordering by `lastIssueUpdatedTime` with `expand=insight`. The issue services accept `notifyUsers` on `createIssue`, `createIssues`, `deleteIssue`, `assignIssue`, and `doTransition`, plus experimental `preferFieldAssociatedErrors` on `createIssue` and `doTransition`. These flags are sent as query parameters and excluded from JSON request bodies.

`jira-service-desk` `getCustomerRequests` accepts optional `serviceDeskIds?: string[]` to filter by up to 100 service desks. It cannot be combined with `serviceDeskId`; `requestTypeId` can be used with either `serviceDeskId` or a single `serviceDeskIds` entry.

`CreateSchedulingRequest.inferredDates` and `GetSchedulingResponse.inferredDates` now include `AnySprintDates`. `ServerInformation` adds `displayUrlCSMHelpSeeker`. `WorkflowUpdate` adds `changeSummary`, and `WorkflowDocumentDto` and `WorkflowHistoryItemDto` return it as `WorkflowChangeSummary`.

Generated JSDoc was refreshed across the affected SDKs. New deprecation and lifecycle notices include: Audit Records is deprecated in favor of the Workspace Events API; `getDefaultEditor` is deprecated because the legacy workflow editor was removed and it always returns `NEW`; workflow history is retained for 365 days; new `groupCF` and `groupCustomField` grants that use deprecated field types return `400 Bad Request`; anonymous Jira expression evaluation is deprecated for removal on June 7, 2027; and Jira Software's offset-paginated board, backlog, epic, and sprint issue endpoints are marked for removal on January 30, 2027 in favor of the enhanced token-paginated endpoints.
