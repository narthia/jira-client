# @narthia/jira-client

## 4.0.0

### Major Changes

- 8866fe7: Synced jira-platform-v2, jira-platform-v3, jira-service-desk, and jira-software with upstream Atlassian OpenAPI specs. This release includes breaking changes to workflow draft fields and custom-field default-value payloads.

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

## 3.2.0

### Minor Changes

- 424c242: Synced jira-platform-v2, jira-platform-v3 with upstream Atlassian OpenAPI specs.

  - Added 67 export(s).
  - Changed 12 existing export signature(s).

  Added:

  - `./jira-platform-v2/services/issue-custom-field-contexts#setContextDefaultValues`
  - `./jira-platform-v2/services/jql#getAuditEntries`
  - `./jira-platform-v2/services/policies#addPolicyToProjects`
  - `./jira-platform-v2/services/policies#createPoliciesService`
  - `./jira-platform-v2/services/policies#getPolicyState`
  - `./jira-platform-v2/services/policies#getProjectRules`
  - `./jira-platform-v2/services/policies#listPolicies`
  - `./jira-platform-v2/services/policies#removePolicyFromProjects`
  - `./jira-platform-v2/services/policies#setProjectPolicies`
  - `./jira-platform-v2/services/policies#validatePolicyApplication`
  - `./jira-platform-v2#AddIssueTypesToContext`
  - `./jira-platform-v2#AuditEntry`
  - `./jira-platform-v2#AuditPage`
  - `./jira-platform-v2#AuditUser`
  - `./jira-platform-v2#AuditUserAvatarUrls`
  - `./jira-platform-v2#BulkPolicyOperationResponse`
  - `./jira-platform-v2#BulkProjectPolicyRequest`
  - `./jira-platform-v2#CustomFieldContextDefaultValueLongText`
  - `./jira-platform-v2#CustomFieldContextDefaultValuesUpdate`
  - `./jira-platform-v2#ErrorResponse`
  - `./jira-platform-v2#IssueTypeDefaultValueUpdate`
  - `./jira-platform-v2#PolicyApplicationViolation`
  - `./jira-platform-v2#PolicySummary`
  - `./jira-platform-v2#PolicySummaryResponse`
  - `./jira-platform-v2#ProjectResult`
  - `./jira-platform-v2#SetProjectPoliciesRequest`
  - `./jira-platform-v2#StatePolicyDocument`
  - `./jira-platform-v2#StatePolicyRule`
  - `./jira-platform-v2#ValidatePolicyRequest`
  - `./jira-platform-v3/services/agents#createAgentsService`
  - `./jira-platform-v3/services/agents#startBatch`
  - `./jira-platform-v3/services/agents#startUniform`
  - `./jira-platform-v3/services/issue-custom-field-contexts#setContextDefaultValues`
  - `./jira-platform-v3/services/jql#getAuditEntries`
  - `./jira-platform-v3/services/policies#addPolicyToProjects`
  - `./jira-platform-v3/services/policies#createPoliciesService`
  - `./jira-platform-v3/services/policies#getPolicyState`
  - `./jira-platform-v3/services/policies#getProjectRules`
  - `./jira-platform-v3/services/policies#listPolicies`
  - `./jira-platform-v3/services/policies#removePolicyFromProjects`
  - `./jira-platform-v3/services/policies#setProjectPolicies`
  - `./jira-platform-v3/services/policies#validatePolicyApplication`
  - `./jira-platform-v3#AddIssueTypesToContext`
  - `./jira-platform-v3#AuditEntry`
  - `./jira-platform-v3#AuditPage`
  - `./jira-platform-v3#AuditUser`
  - `./jira-platform-v3#AuditUserAvatarUrls`
  - `./jira-platform-v3#BulkAgentSessionInvocation`
  - `./jira-platform-v3#BulkAgentSessionItemError`
  - `./jira-platform-v3#BulkAgentSessionOutcome`
  - `./jira-platform-v3#BulkAgentSessionsResponse`
  - `./jira-platform-v3#BulkPolicyOperationResponse`
  - `./jira-platform-v3#BulkProjectPolicyRequest`
  - `./jira-platform-v3#BulkStartAgentSessionsBatchRequest`
  - `./jira-platform-v3#BulkStartUniformAgentSessionsRequest`
  - `./jira-platform-v3#CustomFieldContextDefaultValueLongText`
  - `./jira-platform-v3#CustomFieldContextDefaultValuesUpdate`
  - `./jira-platform-v3#ErrorResponse`
  - `./jira-platform-v3#IssueTypeDefaultValueUpdate`
  - `./jira-platform-v3#PolicyApplicationViolation`
  - `./jira-platform-v3#PolicySummary`
  - `./jira-platform-v3#PolicySummaryResponse`
  - `./jira-platform-v3#ProjectResult`
  - `./jira-platform-v3#SetProjectPoliciesRequest`
  - `./jira-platform-v3#StatePolicyDocument`
  - `./jira-platform-v3#StatePolicyRule`
  - `./jira-platform-v3#ValidatePolicyRequest`

  Changed:

  - `./jira-platform-v2/services/issue-custom-field-contexts#addIssueTypesToContext`
  - `./jira-platform-v2/services/issue-custom-field-contexts#createIssueCustomFieldContextsService`
  - `./jira-platform-v2/services/jql#createJqlService`
  - `./jira-platform-v2/services/labels#createLabelsService`
  - `./jira-platform-v2/services/labels#getAllLabels`
  - `./jira-platform-v2#createPlatformV2Sdk`
  - `./jira-platform-v3/services/issue-custom-field-contexts#addIssueTypesToContext`
  - `./jira-platform-v3/services/issue-custom-field-contexts#createIssueCustomFieldContextsService`
  - `./jira-platform-v3/services/jql#createJqlService`
  - `./jira-platform-v3/services/labels#createLabelsService`
  - `./jira-platform-v3/services/labels#getAllLabels`
  - `./jira-platform-v3#createPlatformV3Sdk`

  `createPlatformV2Sdk` and `createPlatformV3Sdk` expose new `policies` services (list, inspect, apply, and validate project policies) and `jql.getAuditEntries` for paginated invalid-JQL access logs. jira-platform-v3 also adds an `agents` service (`startBatch`, `startUniform`) for bulk agent session invocation.

  `setContextDefaultValues` updates custom-field default values per context and issue type (EAP-only). `addIssueTypesToContext` now takes `AddIssueTypesToContext`, supporting optional `isAnyIssueType`, `defaultValue`, and revised any-issue-type mapping behaviour. `CustomFieldContextDefaultValueLongText` covers plain-text paragraph field defaults.

  `getAllLabels` accepts optional `query` (case-insensitive prefix filter) and `scope` (`RECENT_PROJECTS` or `ALL_BROWSEABLE_PROJECTS`). Field association scheme operation docs now document request body limits (100 fields / 50 schemes per item).

## 3.1.0

### Minor Changes

- 4678578: Synced jira-platform-v2, jira-platform-v3 with upstream Atlassian OpenAPI specs.

  - Added 12 export(s).
  - Changed 4 existing export signature(s).

  Added:

  - `./jira-platform-v2/services/issue-panels#getBulkPinStatus`
  - `./jira-platform-v3/services/issue-panels#getBulkPinStatus`
  - `./jira-platform-v2/services/workflows#copyWorkflow`
  - `./jira-platform-v3/services/workflows#copyWorkflow`
  - `./jira-platform-v2#ForgePanelProjectPinStatus`
  - `./jira-platform-v2#ForgePanelProjectPinStatusRequest`
  - `./jira-platform-v2#ForgePanelProjectPinStatusResponse`
  - `./jira-platform-v2#WorkflowCopyRequest`
  - `./jira-platform-v3#ForgePanelProjectPinStatus`
  - `./jira-platform-v3#ForgePanelProjectPinStatusRequest`
  - `./jira-platform-v3#ForgePanelProjectPinStatusResponse`
  - `./jira-platform-v3#WorkflowCopyRequest`

  Changed:

  - `./jira-platform-v2/services/issue-panels#createIssuePanelsService`
  - `./jira-platform-v3/services/issue-panels#createIssuePanelsService`
  - `./jira-platform-v2/services/workflows#createWorkflowsService`
  - `./jira-platform-v3/services/workflows#createWorkflowsService`

  `getBulkPinStatus` reads the pin status of a Forge issue panel across multiple projects (synchronous bulk status). `copyWorkflow` copies an existing workflow and its statuses into a new workflow in the same scope.

  `CreateProjectDetails.projectTypeKey` now includes `customer_service` for Jira Customer Service projects. Issue search docs clarify that checking issues against JQL accepts up to 10 JQL queries and 50 issue IDs. Project and `getProject` docs clarify that `properties` in responses only includes keys requested via the `properties` query parameter.

## 3.0.4

### Patch Changes

- 99278cc: Added optional `includeArchivedProjects` to jira-platform-v3 issue search and `scope` to project template status payloads.

  - Changed 4 existing export signature(s).

  Changed:

  - `./jira-platform-v3/services/issue-search#searchAndReconsileIssuesUsingJql`
  - `./jira-platform-v3#SearchAndReconcileRequestBean`
  - `./jira-platform-v2/types/project-templates#StatusPayload`
  - `./jira-platform-v3/types/project-templates#StatusPayload`

  `searchAndReconsileIssuesUsingJql` and `SearchAndReconcileRequestBean` in jira-platform-v3 now accept optional `includeArchivedProjects` to also return issues from archived projects. Archived projects are excluded by default; setting this to `true` includes them alongside active projects and still requires _Browse projects_ on the archived project.

  `StatusPayload` now accepts optional `scope` set to `GLOBAL` to make a status shared across projects. Leave unset for the default project-scoped behaviour.

## 3.0.3

### Patch Changes

- 6ef6b03: Added optional `includeArchivedProjects` to jira-platform-v2 issue search.

  - Changed 2 existing export signature(s).

  Changed:

  - `./jira-platform-v2/services/issue-search#searchAndReconsileIssuesUsingJql`
  - `./jira-platform-v2#SearchAndReconcileRequestBean`

  `searchAndReconsileIssuesUsingJql` and `SearchAndReconcileRequestBean` now accept optional `includeArchivedProjects` to also return issues from archived projects. Archived projects are excluded by default; setting this to `true` includes them alongside active projects and still requires _Browse projects_ on the archived project.

## 3.0.2

### Patch Changes

- df4e37d: Synced jira-platform-v2, jira-platform-v3, jira-service-desk with upstream Atlassian OpenAPI specs.

  - Changed 5 existing export signature(s).

  Changed:

  - `./jira-platform-v2/types/common#Project`
  - `./jira-platform-v2/types/common#ProjectDetails`
  - `./jira-platform-v3/types/common#Project`
  - `./jira-platform-v3/types/common#ProjectDetails`
  - `./jira-service-desk/types/servicedesk#ProjectDetails`

  `projectTypeKey` now includes `product_discovery` for Jira Product Discovery projects. Workflow validator JSDoc documents the optional `errorMessage` parameter for `fieldMatchesRegularExpression` rules.

## 3.0.1

### Patch Changes

- 850e419: Synced jira-platform-v2, jira-platform-v3 with upstream Atlassian OpenAPI specs.

  - Changed 2 existing export signature(s).

  Changed:

  - `./jira-platform-v2/types/ui-modifications-apps#UiModificationContextDetails`
  - `./jira-platform-v3/types/ui-modifications-apps#UiModificationContextDetails`

  `UiModificationContextDetails.viewType` now includes Agent view variants (`GICAgentView`, `IssueViewAgentView`, `IssueTransitionAgentView`), with updated context docs for optional `requestTypeId` scoping. `createUser` JSDoc clarifies 201/400 response behavior when granting Jira product access.

## 3.0.0

### Major Changes

- 449db57: Synced client, jira-platform-v2, jira-platform-v3, jira-service-desk with upstream Atlassian OpenAPI specs.

  - Added 5 export(s).
  - Changed 2 existing export signature(s).

  Changed:

  - `./client#ApiError`
  - `./jira-service-desk/services/request#createRequestService`

  Added:

  - `./jira-platform-v2#LimitExceededResponseBean`
  - `./jira-platform-v3#LimitExceededResponseBean`
  - `./jira-service-desk/services/request#validateCustomerRequest`
  - `./jira-service-desk#RequestFieldValidationErrorDto`
  - `./jira-service-desk#RequestValidationResultDto`

## 2.2.0

### Minor Changes

- f20fd25: Synced jira-platform-v2, jira-platform-v3 with upstream Atlassian OpenAPI specs.

  - Added 2 export(s).

  Added:

  - `./jira-platform-v2/services/issues#getIssueAdfLimitReport`
  - `./jira-platform-v3/services/issues#getIssueAdfLimitReport`

## 2.1.0

### Minor Changes

- 0a63823: Shared transports + Atlassian Forge support (breaking). Transports are no longer per-SDK; there is now a single shared set imported from the top-level `transports/*` subpath.

  Upgraded `@narthia/openapi-sdk-generator` to `^1.2.0`, which emits one shared transport set for all SDKs instead of a copy under each. The `http` transport keeps its typed `{ email, apiToken }` auth; a new `forge` transport runs the same SDKs inside an [Atlassian Forge](https://developer.atlassian.com/platform/forge/) app (backed by the optional `@forge/api` peer dependency).

  **Breaking: the transport import path moved.**

  ```ts
  // before (2.x)
  import { http } from "@narthia/jira-client/jira-platform-v3/transports/http";

  // after
  import { http } from "@narthia/jira-client/transports/http";
  ```

  The per-SDK `@narthia/jira-client/<sdk>/transports/*` subpaths are removed; use `@narthia/jira-client/transports/http` (and `@narthia/jira-client/transports/forge`) instead. The transport shape is unchanged - only the import specifier changes.

  **New: Forge transport.** Forge owns URL resolution and auth, so there's no `baseUrl`/`auth` - just the identity to run as:

  ```ts
  import { forge, forgeAs } from "@narthia/jira-client/transports/forge";

  const jira = createPlatformV3Sdk({ transport: forge({ as: "app" }) });

  // per-call override via the method's second argument
  await jira.issues.getIssue({ issueIdOrKey: "PROJ-123" }, forgeAs("user"));
  ```

  `@forge/api` is an optional peer dependency, required only when using the `forge` transport.

## 2.0.0

### Major Changes

- 5586d2d: Transport-owned configuration (breaking). `baseUrl` and `auth` now live **on the transport** instead of the SDK factory config, and `transport` is required.

  Upgraded `@narthia/openapi-sdk-generator` to `^1.0.0`, whose major release moves backend-specific settings onto the transport. The factory config now carries only cross-cutting options (`headers`, `onRequest`, `onResponse`); where the request goes and how it authenticates are configured on the `http` transport you pass in.

  **Migration**

  - Wrap `baseUrl` + `auth` in the `http` transport and pass it as `transport`.
  - Import `http` from the SDK's own `transports/http` subpath - its `auth` is typed to Jira's `{ email, apiToken }` scheme (previously the transport was `httpTransport` from the shared `@narthia/jira-client/transports/http` subpath, which no longer exists).

  ```ts
  // before
  import { createPlatformV3Sdk } from "@narthia/jira-client/jira-platform-v3";

  const jira = createPlatformV3Sdk({
    baseUrl: "https://your-domain.atlassian.net",
    auth: { email, apiToken },
  });

  // after
  import { createPlatformV3Sdk } from "@narthia/jira-client/jira-platform-v3";
  import { http } from "@narthia/jira-client/jira-platform-v3/transports/http";

  const jira = createPlatformV3Sdk({
    transport: http({
      baseUrl: "https://your-domain.atlassian.net",
      auth: { email, apiToken },
    }),
  });
  ```

  The deep-import path changes the same way: build the context with `createClient` from `<sdk>/config` and pass it the same `http` transport. `fetch` and `fetchOptions` are now options of `http(...)` rather than of a separate transport factory.

## 1.1.3

### Patch Changes

- f32d766: Drop Atlassian's volatile build id from the generated API-version JSDoc.

  Upgraded `@narthia/openapi-sdk-generator` to `^0.6.0` and enabled its
  `normalizeVersion` option, so each SDK factory now documents `API version
1001.0.0` instead of `1001.0.0-SNAPSHOT-<git-sha>`. The suffix was a per-deploy
  build id (different across CDN edges, unrelated to the API), so removing it makes
  the generated output deterministic. No public API changes.

## 1.1.2

### Patch Changes

- Synced with upstream Atlassian OpenAPI specs (jira-platform-v2).

  No public API changes - regenerated from updated spec content (descriptions, docs, or non-surface details).

## 1.1.1

### Patch Changes

- d4f2546: Docs: state the release cadence as "within 24 hours" of an upstream spec change.

  This accompanies a new automated spec-sync pipeline (repo tooling, not shipped in
  the package) that fetches the four Atlassian OpenAPI specs daily, regenerates the
  SDK when they change, derives the semver bump from the package's own exported API
  surface, and publishes - holding major bumps for human review.

## 1.1.0

### Minor Changes

- ea751c2: Added a `config` subpath to each SDK, exposing that SDK's own `createClient`.

  Deep-import users previously had to build a client context with the core runtime `createClient` from `@narthia/jira-client/client`, which takes the raw `{ type: "basic", username, password }` auth shape. Each SDK now exports its own `createClient`, which accepts the same `{ email, apiToken }` auth the SDK factory does:

  ```ts
  import { createClient } from "@narthia/jira-client/jira-platform-v3/config";
  import { getIssue } from "@narthia/jira-client/jira-platform-v3/services/issues";

  const ctx = createClient({
    baseUrl: "https://your-domain.atlassian.net",
    auth: { email, apiToken },
  });

  const issue = await getIssue(ctx, { issueIdOrKey: "PROJ-123" });
  ```

  New subpaths, one per SDK:

  - `@narthia/jira-client/jira-platform-v2/config`
  - `@narthia/jira-client/jira-platform-v3/config`
  - `@narthia/jira-client/jira-service-desk/config`
  - `@narthia/jira-client/jira-software/config`

  Each exports `createClient` and `ApiError`, plus that SDK's `SdkConfig`, `ClientContext`, `ClientConfig`, and `Transport` types. These files already shipped in `dist` but no subpath reached them.

  `@narthia/jira-client/client` is unchanged and still available for the generic runtime client.

## 1.0.0

### Major Changes

- 27312c6: Added per-service subpath exports for tree-shaking, plus a root entry and public transports.

  **Deep-import a single operation.** Every operation now ships as a standalone module under `<sdk>/services/*`, so you can pull in one endpoint instead of a whole SDK:

  ```ts
  import { createClient } from "@narthia/jira-client/client";
  import { getIssue } from "@narthia/jira-client/jira-platform-v3/services/issues";

  const ctx = createClient({
    baseUrl,
    auth: { type: "basic", username: email, password: apiToken },
  });
  const issue = await getIssue(ctx, { issueIdOrKey: "PROJ-123" });
  ```

  Bundling `createPlatformV3Sdk` costs roughly 171 KB minified; importing `getIssue` on its own is roughly 0.2 KB. Each service module also exports its `create<Name>Service` factory if you want a bound group without the full SDK.

  **New exports:**

  - `.` - package metadata (`packageName`, `subpaths`, `poke`). The root subpath previously pointed at a file that was never built.
  - `<sdk>/services/*` - standalone operations and service factories for all four SDKs.
  - `transports/*` - `httpTransport` and `HttpTransportOptions`, so a custom `fetch` or `fetchOptions` can be supplied. It shipped in `dist` before but was untyped and unreachable.

  **Output layout now mirrors the source tree.** Shared types previously landed in 185 hash-named chunks at the root of `dist`; they now sit at stable paths such as `dist/jira-platform-v3/types/issues.d.mts`. Bundled output is byte-identical, and no public subpath changed.

  **Docs and metadata.** The README has been rewritten for the current generated API: it documents `create<Name>Sdk` factories, the `ApiError` throwing model (methods return data directly, with no `success` flag), configuration, hooks, transports, and links to Atlassian's reference for each API. The package description and keywords no longer claim CJS or Atlassian Forge support; the client is ESM-only and has no Forge-specific entry point.

## 0.4.0

### Minor Changes

- 8ce07e3: Added Jira Software APIs

## 0.3.1

### Patch Changes

- 9d4afb5: Added JSM services in main method

## 0.3.0

### Minor Changes

- 9ad2184: Added Jira Service Management rest api

## 0.2.9

### Patch Changes

- b389ac4: Exported default and forge jira client types

## 0.2.8

### Patch Changes

- f37927f: updated getBulkChangelogs method to accept individual parameters

## 0.2.7

### Patch Changes

- db788ea: Updated dependecies to latest version.

## 0.2.6

### Patch Changes

- 74b6139: Added SECURITY.md to outline security policies, reporting procedures, and best practices and enhanced README.md with a security section linking to SECURITY.md and detailing network access.

## 0.2.5

### Patch Changes

- 5f3d13e: Added jsdoc to jiraclient class

## 0.2.4

### Patch Changes

- 5b601b0: Fixed some jira type issues

## 0.2.3

### Patch Changes

- 484261c: Using getters instead of public property and added caching to getter services.

## 0.2.2

### Patch Changes

- 644b886: Updated Readme

## 0.2.1

### Patch Changes

- 6c7dfd3: Flattened parameters in searchAndReconsileIssuesUsingJqlPost

## 0.2.0

### Minor Changes

- a232021: Generated type defs and docs from OpenApi Schema and Added all rest api's from Jira Platform

## 0.1.2

### Patch Changes

- 6177edb: Made asUser default for forge type and updated readme on information about headers

## 0.1.1

### Patch Changes

- aec4756: Removed function and Added Class export

## 0.1.0

### Initial Release

- a3da6d0: Initial Release
