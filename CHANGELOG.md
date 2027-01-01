# Changelog

All notable changes per release. Versions follow [semver](https://semver.org).

## v0.48.0, 2027-01-01

- Changed the inline `Settings` type of `AgentConfig`, `PostV1AgentJSONBody`, `PutV1AgentByAgentIdJSONBody`, their request body aliases and `UpdateAgentDraftInput`, and the inline `Agents` type of `Conversation`. The inline `JSON200` and `GetJSON200` types of `GetV1CallResponse`, `GetV1CallByCallIdResponse`, `PostV1CallResponse`, `GetV1ChatResponse`, `GetV1ChatByIdResponse` and `PostV1ChatResponse` changed too. Code that builds or assigns these structs by type must be updated.
- Added voice isolation settings: `VoiceIsolationMode` (`OFF`, `ON`) and `VoiceIsolationProvider` (`NEARFIELD`) on `AgentSettings` and `AgentVersionResponse`, `VoiceIsolation` on `AgentOptions`, and matching enums for `AgentConfig` settings, `UpdateAgentDraftInput` and the agent request bodies.
- Added `ConversationAgentVoiceIsolation` with `ConversationAgentVoiceIsolationStatus` (`OFF`, `ON`, `STEPPED_ASIDE`) for conversation agents.
- Added `AgentModelSwitch` with `AgentModelSwitchSettingsGroup` and `AgentModelSwitchSettingsOutcome` enums, the `AgentModelSwitch_Settings_Keep_Value` union with its `As`, `From` and `Merge` methods, and `AgentUpdate.ModelSwitch`.
- Added `WhenUnchanged` (`KEEP`, `SAVE`, `SAVE_BRANCH`) to `ConfigSource`, and `KeptConfigSource` with `ConfigApplyResponse.KeptSources`.

## v0.47.0, 2026-12-31

- Changed the inline `Settings` type of `AgentConfig`, `PostV1AgentJSONBody`, `PutV1AgentByAgentIdJSONBody`, their request body aliases and `UpdateAgentDraftInput`, and the inline types of `ImprovFlowConfig.EdgeCases`, `RunPlanResponse.Metrics`, `SimulationJobFailedWebhook.Data` and `SimulationResourceGeneration.Explore`. Code that builds or assigns these structs by type must be updated.
- Added agent device tool list methods `GetV1AgentByAgentIdDeviceToolList`, `PutV1AgentByAgentIdDeviceToolList`, `PutV1AgentByAgentIdDeviceToolListWithBody` and `DeleteV1AgentByAgentIdDeviceToolList` on `Client` and `ClientInterface`, with the matching `...WithResponse` methods, `New...Request` builders and `Parse...Response` functions. Added `AgentDeviceToolList`, `AgentDeviceListTool`, `AgentDeviceToolConfig`, `AgentDeviceToolsConfig`, `SetAgentDeviceToolListInput` and `AgentConfig.DeviceTools`.
- Added `PostV1AutoimproveJobByJobIdPullRequest` and its `WithResponse` method, `AutoimproveJobPullRequest` with `AutoimproveJobPullRequestStatus` values (`QUEUED`, `WAITING`, `OPEN`, `MERGED`, `CLOSED`, `REFUSED`, `LOST`, `WITHDRAWN`), `AutoimproveJobDetail.PullRequest`, the `PULL_REQUEST_CLOSED` dismiss reason and the `TOOL_TEST_MODE` log question kind. Added `PullRequests` and `Root` to `AgentConfigSource`, and `Root` to `ConfigSource`.
- Added `EndCallGoodbyeMode` (`MODEL_DECIDES`, `SAY_NOTHING`, `SPEAK_TEXT`) to `AgentSettings`, `AgentVersionResponse` and the agent request bodies.
- Added `MockAnswerConfig` and `FlowMockAnswerConfig` (outcomes `ANSWERS`, `FAILS`, `NO_ANSWER`, `NOT_CONNECTED`) and `MockAnswers` on `ImprovFlowConfig` and `ScriptedFlowConfig`. Added `InTests` (`MOCK`) to `ToolBody`.
- Added `AgentId`, `CustomerFlowId`, `Message` and `Outcome` to `SimulationToolFixture`, and `JSON409` and `GetJSON409` to the tool fixture delete, post and put responses.
- Added `RunsOnFlows` (`CUSTOM`, `SYSTEM`) to `RunPlanMetricRef` and the run plan response metrics, and `FailureMessage` to `SimulationJobResponse`.

## v0.46.0, 2026-12-30

- Changed `OpenaiRealtime` turn taking from one detector shape to a union. The `AgentSettingsTurnTakingOpenaiRealtimeDetector` types are removed, and `AgentSettingsTurnTakingOpenaiRealtime0` (type `pauses`) and `AgentSettingsTurnTakingOpenaiRealtime1` (type `meaning`, with `SpeechEagerness`) replace them. The same change applies to `AgentConfig`, `AgentVersionResponse`, `PostV1AgentJSONBody`, `PutV1AgentByAgentIdJSONBody` and `UpdateAgentDraftInput`. Callers must update.
- Added `SpeechEagerness` enums for the `Aircaps`, `GeminiLive`, `NovaSonic`, `Phonic` and `RimePrism` turn taking settings, `GeminiLive` speech pickup, `RimePrism` reply opener and `Soniox` end sooner values.
- Added `WhileToolRunsMode` (`MODEL_DECIDES`, `SAY_NOTHING`, `SPEAK_TEXT`), `WhileToolRunsMessage` and `WhileToolRunsAfterSeconds` to `AgentSettings`, `AgentVersionResponse` and the agent request bodies.
- Changed the inline `Settings` of `AgentConfig`, `PostV1AgentJSONBody`, `PutV1AgentByAgentIdJSONBody`, their request body aliases and `UpdateAgentDraftInput`, and the inline `TurnTaking` of `AgentSettings` and `AgentVersionResponse`. Code that builds these structs by type must be updated.
- Changed the inline `JSON200`, `JSON201` and `GetJSON200`, `GetJSON201` types of `GetV1AgentResponse`, `GetV1AgentByAgentIdResponse`, `PostV1AgentResponse` and `PutV1AgentByAgentIdResponse`.
- Added `AgentConfigSource`, `ConfigSource` and `ConfigBundle.Source`, with origin values `GIT` and `GITHUB_ACTIONS`.
- Added `ConfigOutcome` and `ConfigVersionId` to `AutoimproveJob`, and `ConfigChange`, `ConfigOutcome` and `ConfigVersionId` to `AutoimproveJobDetail`.
- Added the `ROARK_DEVICE` endpoint type to `AgentEndpointResponse` and `AgentEndpointDetailResponse`.
- Added `JSON409` and `GetJSON409` to `PutV1AgentByAgentIdPromptsResponse` and `PutV1AgentConfigByKeyResponse`.

## v0.45.0, 2026-12-29

- Changed the agent ID path parameter from `string` to `types.UUID` in `DeleteV1AgentByAgentId`, `GetV1AgentByAgentId`, `PutV1AgentByAgentId` and `PutV1AgentByAgentIdWithBody` on `Client` and `ClientInterface`, in the matching `...WithResponse` methods on `ClientWithResponses` and `ClientWithResponsesInterface`, and in `NewDeleteV1AgentByAgentIdRequest`, `NewGetV1AgentByAgentIdRequest`, `NewPutV1AgentByAgentIdRequest` and `NewPutV1AgentByAgentIdRequestWithBody`. Callers must pass a UUID.
- Added `TurnTaking` to `AgentSettings`, `AgentVersionResponse` and the `Settings` of `AgentConfig`, with per-provider detector enums (`model`, `roark`) and `AgentConfigSettingsTurnTakingOpenaiLiveSpeechEagerness` (`low`, `medium`, `high`). Added `TurnTakingInUse` to `AgentVersionResponse` and the agent responses.
- Changed the inline `Settings` struct of `AgentConfig`, `PostV1AgentJSONBody`, `PutV1AgentByAgentIdJSONBody`, their request body aliases and `UpdateAgentDraftInput`. Code that builds these structs by type must be updated.
- Changed the inline `Draft` struct of `AgentUpdate`: it now has `Kept`. Added `AgentUpdateDraftOutcomeUNCHANGED`.
- Changed the inline `Agents` item struct of `Conversation` and `IssueConversation`, which now has `Deleted`.
- Changed the inline `JSON200`, `JSON201` and `GetJSON200`, `GetJSON201` types on the agent, call and chat response types, such as `GetV1AgentResponse`, `GetV1CallResponse`, `GetV1ChatResponse`, `PostV1AgentResponse`, `PostV1CallResponse` and `PostV1ChatResponse`.
- Added `JSON400` and `GetJSON400` to `DeleteV1AgentByAgentIdResponse`.

## v0.44.0, 2026-12-29

- Removed `PostV1AgentBuild` and `PostV1AgentBuildWithBody` on `Client`, `PostV1AgentBuildWithResponse` and `PostV1AgentBuildWithBodyWithResponse` on `ClientWithResponses`, the same methods on `ClientInterface` and `ClientWithResponsesInterface`, plus `NewPostV1AgentBuildRequest`, `NewPostV1AgentBuildRequestWithBody`, `ParsePostV1AgentBuildResponse`, `PostV1AgentBuildJSONBody` and the related `PostV1AgentBuild201...` and `PostV1AgentBuildJSONBody...` enum types. The agent build endpoint is gone.
- Added `GetV1AgentOptions` and `GetV1AgentOptionsWithResponse` with the `AgentOptions` and `AgentVoiceOption` types (with `AgentVoiceOptionAge` and `AgentVoiceOptionGender`).
- Added `AgentSettings` and `AgentUpdate` types, with enums for background noise, first message mode, interruption mode, modalities, device tool source and update outcome. Added `AgentDraftState` and `AgentUpdateDraftOutcome`.
- Added `Language`, `SetUpMetrics`, `SetUpTests`, `Settings` and `Tools` to `AgentConfig`, including `AgentConfig_Settings_SubAgents_ModelConfigs_Item` with cascade and speech-to-speech model configs.
- Added `IsError` to each item of `ToolInvocations` in `AppendToolInvocationsRequest`, `CallCreate` and `ChatCreate`. The element struct type changed, so code that builds these structs by type must be updated.
- Changed the inline response types of `GetJSON200` and `JSON200` on the `GetV1Agent`, `GetV1AgentByAgentId`, `GetV1Call`, `GetV1CallByCallId`, `GetV1Chat` and `GetV1ChatById` responses, and of `PostV1AgentResponse`, `PutV1AgentByAgentIdResponse`, `PostV1CallResponse` and `PostV1ChatResponse`.
- Added `CallCreateAgentModelsKind` and `ConversationAgentModelKind` enums with `LLM`, `SPEECH_TO_SPEECH`, `STT` and `TTS` values. `Conversation` is no longer comparable with `==`.

## v0.43.1, 2026-12-27

- Added `WaitMs` to `GetV1WebVoiceSessionsBySessionIdParams`, sent as the `waitMs` query parameter (at most 10000). `GetV1WebVoiceSessionsBySessionId` and its request builder now hold the request until the agent's offer arrives, the session ends, or the time passes. Without it the call answers at once as before.
- Updated the doc comments of `GetV1WebVoiceSessionsBySessionId` and `PostV1WebVoiceSessionsBySessionIdConnect` to describe waiting with `waitMs` instead of polling.

## v0.43.0, 2026-12-26

- Changed `PostV1WebVoiceSessionsBySessionIdConnect` and `PostV1WebVoiceSessionsBySessionIdConnectWithResponse` on `Client`, `ClientWithResponses`, `ClientInterface` and `ClientWithResponsesInterface`: they now take a `PostV1WebVoiceSessionsBySessionIdConnectJSONRequestBody` argument before the editors. `NewPostV1WebVoiceSessionsBySessionIdConnectRequest` takes the same new argument. Callers and custom implementations of the interfaces must be updated.
- Added `PostV1WebVoiceSessionsBySessionIdConnectWithBody`, `PostV1WebVoiceSessionsBySessionIdConnectWithBodyWithResponse` and `NewPostV1WebVoiceSessionsBySessionIdConnectRequestWithBody`, plus the `WebVoiceConnectInput` type with `Context` and `Tools`.
- Added `AgentDeviceSessionTool` and `AgentDeviceSessionToolParametersType` for device session tools.
- Added `Context`, `Timezone`, `Tools` and `UtcOffsetMinutes` to `CreateAgentDeviceConversationInput`.
- Added `BackendReasoningEffort` (`low`, `medium`, `high`) to `AgentSpeechToSpeechConfig`. The inline `SpeechToSpeech` struct in `UpdateAgentDraftInputSettingsSubAgentsModelConfigs1` and the inline `Settings` struct in `UpdateAgentDraftInput` changed to match.
- Added `DeviceToolSource` (`AGENT`, `DEVICE`) to `AgentVersionResponse` and to `UpdateAgentDraftInput` settings.
- Added `Template` to `PostV1AgentBuildJSONBody` and `PostV1AgentBuildJSONRequestBody`, with the value `HOME_ASSISTANT`.

## v0.42.0, 2026-12-25

- Changed `AgentConversationCreated` from an alias of `AgentWebConversationCreated` to a union type, with `AsAgentWebConversationCreated`, `AsAgentDeviceConversationCreated`, `FromAgentWebConversationCreated`, `FromAgentDeviceConversationCreated`, `Discriminator` and `ValueByDiscriminator`. Code that reads fields directly must call an `As` method first. The new `AgentDeviceConversationCreated` type is the device variant.
- Changed `CreateAgentConversationInput` from an alias of `CreateAgentWebConversationInput` to a union type with `FromCreateAgentWebConversationInput` and `FromCreateAgentDeviceConversationInput`. `CreateAgentWebConversationInput` no longer has `AllowedOrigins`, `Channel`, `ClientTokenTtlSeconds` or `Modality` as before, so callers that set them must be updated. Added `CreateAgentDeviceConversationInput` and `AgentDeviceJoin`.
- Added web voice sessions: `PostV1WebVoiceSessions`, `GetV1WebVoiceSessionsBySessionId`, `PostV1WebVoiceSessionsBySessionIdAnswer` (plus `WithBody`), `PostV1WebVoiceSessionsBySessionIdConnect` and `PostV1WebVoiceSessionsBySessionIdEnd`, each with a `WithResponse` variant, and the types `WebVoiceSessionOpened`, `WebVoiceSessionState`, `WebVoiceIceServer` and `WebVoiceOk`. All are added to `ClientInterface` and `ClientWithResponsesInterface`, so custom implementations of those interfaces must add them.
- Added the device tool handler `ToolDeviceHandler` with `FromToolDeviceHandler` and `MergeToolDeviceHandler` on `ToolHandler`, plus `ToolDevice`, `ToolDeviceBody` and `ToolDeviceMessages`, and `Device` on `ToolBody` and `ToolResponse`.
- Changed the inline `Autoimprove` structs in the agent responses (`GetV1AgentResponse`, `GetV1AgentByAgentIdResponse`, `PostV1AgentResponse`, `PostV1AgentBuildResponse`, `PutV1AgentByAgentIdResponse`, with `JSON200`, `JSON201` and getters) and in `PutV1AgentByAgentIdJSONBody` and `PutV1AgentByAgentIdJSONRequestBody`. `Autopilot` now has a `GoLive` setting (`DEPLOY_SKIP_TESTS`, `DEPLOY_THEN_TEST`, `TEST_THEN_DEPLOY`).
- Changed the inline `Data` structs in `GetV1CallResponse` and `GetV1CallByCallIdResponse`, which now include `InterfaceType` (`DEVICE`, `PHONE`, `WEB`). Added `GetV1CallParams.InterfaceType`.
- Added `JSON402` and `GetJSON402` to `PostV1AgentByAgentIdConversationsResponse`.
- Added the issue setup kinds `IssueSetupKindAGENTSYNC` and `IssueSetupKindCALENDARCREDENTIAL`.

## v0.41.0, 2026-12-23

- Changed the inline `Autoimprove` struct of `AgentConfig`: `Locked` is now a pointer to a slice (`*[]AgentConfigAutoimproveLocked`) with `omitempty`, and the struct has a new optional `Autopilot` field (`AgentConfigAutoimproveAutopilot`, values `OFF`, `PREPARE`). Code that builds or reads `Locked` must be updated.
- Changed the `Autoimprove` structs in the agent responses (`GetV1AgentResponse`, `GetV1AgentByAgentIdResponse`, `PostV1AgentResponse`, `PostV1AgentBuildResponse`, `PutV1AgentByAgentIdResponse`, with their `JSON200`, `JSON201` and getters). They now include `Autopilot` (`OFF`, `PREPARE`, `FIX_AND_GO_LIVE`) and `GoLive` (`DEPLOY_SKIP_TESTS`, `DEPLOY_THEN_TEST`, `TEST_THEN_DEPLOY`).
- Changed `Autoimprove` on `PutV1AgentByAgentIdJSONBody` and `PutV1AgentByAgentIdJSONRequestBody`, which now has `Autopilot` and `GoLive` fields.
- Added issue actions: `PostV1IssueByIssueIdNotAnIssue` (plus `WithBody` and `WithResponse` variants, with `PostV1IssueByIssueIdNotAnIssueJSONRequestBody` and `MarkIssueNotAnIssueInput`) and `PostV1IssueByIssueIdReopen` with `PostV1IssueByIssueIdReopenWithResponse`. Added the `IssueMarkedNotAnIssue` type.
- Added voice compliance: `GetV1VoiceCompliance` and `PutV1VoiceCompliance` (plus `WithBody` and `WithResponse` variants), with `VoiceComplianceResponse`, `UpdateVoiceComplianceRequest` and `PutV1VoiceComplianceJSONRequestBody`.
- Added `ResolutionReason` to `GetV1IssueParams`, `Setup` (`IssueSetup`) on `Issue` and `IssueDetail`, and `Note` on `IssueResolution`.
- Changed the inline `Document` structs of `LiveReportDocument` and `LiveReportDocumentDetail`, and the `Failure` struct of `ModelMigrationRun`. Code that builds them from named struct types must be checked.
- Added all of the new methods to `ClientInterface` and `ClientWithResponsesInterface`, so custom implementations of those interfaces must add them.

## v0.40.0, 2026-12-22

- Added knowledge base update and delete: `PutV1KnowledgeBaseById` (plus `WithBody` and `WithResponse` variants, with `PutV1KnowledgeBaseByIdJSONRequestBody`) and `DeleteV1KnowledgeBaseById` with `DeleteV1KnowledgeBaseByIdWithResponse`. All are also added to `ClientInterface` and `ClientWithResponsesInterface`, so custom implementations of those interfaces must add them.
- Changed the inline `Data` structs of `GetV1KnowledgeBaseResponse`, `GetV1KnowledgeBaseByIdResponse` and `PostV1KnowledgeBaseResponse` (`JSON200`, `JSON201` and their getters), which now include `Indexed` and `IndexFailed`.
- Added `KnowledgeBases` on `AgentConfig`, `AgentVersionResponse` and the `UpdateAgentDraftInput.Settings` struct, with the new `AgentKnowledgeBaseInput` and `AgentVersionKnowledgeBase` types. The inline `Settings` struct type changed, so code that builds it from a named struct type must be checked.
- Added `KnowledgeBaseConfig` as a resource variant with `FromKnowledgeBaseConfig` and `MergeKnowledgeBaseConfig` on `ProjectConfig_Resources_Item` and `ConfigBundleResources0`.
- Added the call transfer webhooks `CallTransferStartedWebhook`, `CallTransferConnectedWebhook` and `CallTransferFailedWebhook`, with `From` and `Merge` methods on `WebhookEventJSONBody`.
- Added the tool handler variant `ToolHandler2` with `FromToolHandler2` and `MergeToolHandler2` on `ToolHandler`, and the new `ToolTransferBody` type.

## v0.39.0, 2026-12-21

- Changed `PostV1AutoimproveJobByJobIdRollback`, `PostV1AutoimproveJobByJobIdRollbackWithResponse` and `NewPostV1AutoimproveJobByJobIdRollbackRequest` to take a request body of the new type `PostV1AutoimproveJobByJobIdRollbackJSONRequestBody` (an alias of `RollBackAutoimproveJobInput`, which has an optional `ReopenIssue`). Existing callers must pass the new argument. Custom implementations of `ClientInterface` and `ClientWithResponsesInterface` must update the signature and add the new `WithBody` methods.
- Added `PostV1AutoimproveJobByJobIdRollbackWithBody`, `PostV1AutoimproveJobByJobIdRollbackWithBodyWithResponse` and `NewPostV1AutoimproveJobByJobIdRollbackRequestWithBody`.
- Changed the inline `Data` struct of `IssueOpenedWebhook` and `IssueResolvedWebhook`, which now includes checks (`IssueCheckCount`) and reopen details (`Reopened`, `PreviousResolvedAt`).
- Added `Issue.Checks` and `IssueDetail.Checks` with the new `IssueCheckCount` type.
- Added `AutoimproveJob.IssueReopenedAt` and `AutoimproveJobDetail.IssueReopenedAt`, and `OpensIssues` on `CreateThresholdInput`.
- Added `ModelMigrationEstimate.Duration` (`ModelMigrationEstimateDuration`) and `ModelMigrationEstimate.HandoverToSelfPromptKeys`.
- Added `ModelMigrationReplaySet.AwaitingUpload`, `ModelMigrationRun.CatchingUpTo` (`ModelMigrationRunCatchingUpTo`) and `ModelMigrationRun.TimeLimitStop`, with the new reason, done stages and stopped-in enums.

## v0.38.0, 2026-12-20

- Added auto optimization on the client: `PostV1SimulationAutoOptimization` (plus `WithBody` and `WithResponse` variants), `GetV1SimulationAutoOptimization`, `GetV1SimulationAutoOptimizationByAutoOptimizationId` and `PostV1SimulationAutoOptimizationByAutoOptimizationIdCancel`, each with a `WithResponse` variant. All are also added to `ClientInterface` and `ClientWithResponsesInterface`, so custom implementations of those interfaces must add them.
- Added the auto optimization types `AutoOptimization`, `AutoOptimizationRound`, `AutoOptimizationQuestion`, `ListAutoOptimizationsResponse`, `StartAutoOptimizationInput`, the `StartAutoOptimizationFromConfig`, `StartAutoOptimizationFromPlanId` and `StartAutoOptimizationFromTemplate` variants, `GetV1SimulationAutoOptimizationParams` and their status, round kind, end reason and capabilities enums.
- Changed `PostV1ModelMigrationByMigrationIdContinueJSONRequestBody` from `ModelMigrationSpendCapInput` to the new `ModelMigrationContinueInput`, which has an optional `SpendCapUsdMicros`. Callers of `PostV1ModelMigrationByMigrationIdContinue`, `PostV1ModelMigrationByMigrationIdContinueWithResponse` and `NewPostV1ModelMigrationByMigrationIdContinueRequest` must pass the new type.
- Added `JSON503` and `GetJSON503` to the model migration response types, for example `PostV1ModelMigrationResponse`, `GetV1ModelMigrationResponse` and `PostV1ModelMigrationByMigrationIdFinishResponse`.
- Added `ModelMigrationEstimate.CreditCoversCap`, `ModelMigrationEstimate.CreditNotShownReason` (`BILLING_READ_REQUIRED`) and `ModelMigrationEstimate.ReplaySetCheckOutOfDate`.
- Added `ModelMigrationReplaySet.CheckOutOfDate`, `ModelMigrationRun.FinishRequestedAt` and `ModelMigrationPlatformAnswersInput.HandoverToSelf` (`CARRIES_ON`, `NOT_KNOWN`, `REFUSED`).
- Added `ModelMigrationSimulationQuestion.ToolNames`, `OtherToolNames` and `RouterAnswer`, with the kinds `ENDING_TOOL`, `ROUTE` and `SIGNAL_RECORD_TOOLS`.
- Changed the inline struct shapes of `ModelMigrationEstimate.Passes`, `ModelMigrationRun.Failure`, `ModelMigrationRun.StageResults` and `ModelMigrationRun.Stops`. `Failure` has a new `ResultCause` with `ModelMigrationRunFailureResultCauseCause` and `ModelMigrationRunFailureResultCauseStage` values, and `StageResults` has new drop reasons in `ModelMigrationRunStageResultsDropsReason`.

## v0.37.0, 2026-12-19

- Added `GetV1ModelMigrationByMigrationIdDownloadByKind` and `GetV1ModelMigrationByMigrationIdDownloadByKindWithResponse` on the client, with `GetV1ModelMigrationByMigrationIdDownloadByKindParamsKind` (`CHANGE_LIST`, `PROMPTS`, `RERUN_KIT`, `TRANSCRIPTS`). Both are also added to `ClientInterface` and `ClientWithResponsesInterface`, so custom implementations of those interfaces must add them.
- Added `ModelMigrationResult.Downloads` with the new `ModelMigrationDownloadLink` and `ModelMigrationResultDownloadsKind` types.
- Added `Autoimprove` with a `Locked` list to `AgentConfig` and to the agent create, get, update and build responses, with the new `AgentConfigAutoimproveLocked` enum (`CALL_SETTINGS`, `LANGUAGE`, `LLM_MODEL`, `OTHER`, `PROMPT`, `SUBAGENTS`, `TOOLS`, `TRANSCRIBER`, `TURN_TAKING`, `VOICE`).
- Added the `BUILD_LLM`, `BUILD_PLATFORM_FEE`, `BUILD_STT`, `BUILD_TELEPHONY` and `BUILD_TTS` sources to `CallCostLineSource` and `CostBreakdownItemSource`.
- Added `IssueConversation.IsTest` and `ModelMigrationRunFailureCodePROVIDEROUTOFCREDIT`.
- Changed the inline struct shapes of `JSON200` and `JSON201` on `GetV1AgentResponse`, `GetV1AgentByAgentIdResponse`, `PostV1AgentResponse`, `PostV1AgentBuildResponse`, `PutV1AgentByAgentIdResponse`, `GetV1ChatResponse`, `GetV1ChatByIdResponse` and `PostV1ChatResponse`, and on their `GetJSON200` and `GetJSON201` methods.

## v0.36.0, 2026-12-18

- Added `GetV1AgentByAgentIdAutoimproveSuite` and `GetV1AgentByAgentIdAutoimproveSuiteWithResponse` on the client, with the new types `AgentAutoimproveSuite`, `AutoimproveSuiteCase` and `AutoimproveSuiteChange` and their kind, severity, outcome and decided-by enums.
- Added `PostV1ModelMigrationByMigrationIdQuestionByQuestionIdAnswer` (plus `WithBody` and `WithResponse` variants) and `DeleteV1ModelMigrationByMigrationIdQuestionByQuestionIdAnswer` (plus `WithResponse`), with the new `AnswerModelMigrationQuestionInput` type.
- Added `SavedTestsCasesChecked`, `SavedTestsCasesTotal` and `SavedTestsRetryRunPlanJobId` to `AutoimproveJob` and `AutoimproveJobDetail`.
- Added `Facts` and `QuestionKind` (`AutoimproveLogEntryQuestionKind`, value `FACT`) to `AutoimproveLogEntry`. The struct is no longer comparable with `==`.
- Changed `CreateAutoimproveJobInput.ObjectiveLabel` from `string` to `*string` and `ObjectiveMetricDefinitionId` from `uuid.UUID` to `*types.UUID`.
- Changed the inline struct shapes of `ModelMigration.ComparedSettings` (new `HelperReasoningEffort`), `ModelMigrationDetail.ComparedSettings`, `ModelMigrationEstimate.Settings`, `ModelMigrationEstimate.UnknownRecordedNames`, `ModelMigrationReplaySet.Prompts`, `ModelMigrationResult` and `ModelMigrationRun` fields.
- Changed the inline struct shapes of `IssueConversation.Cause`, `LiveReportDocument.Document`, `LiveReportDocumentDetail.Document` and `SimulationResourceGeneration.Explore`.

## v0.35.2, 2026-12-17

- Regenerated the generated code (1 file changed, 6996 insertions(+), 388 deletions(-)).
- `ClientInterface.GetV1ModelMigration`: added.
- `ClientInterface.GetV1ModelMigrationByMigrationId`: added.
- `ClientInterface.GetV1ModelMigrationModels`: added.
- `ClientInterface.GetV1ModelMigrationReplaySet`: added.
- `ClientInterface.GetV1ModelMigrationReplaySetByReplaySetId`: added.
- `ClientInterface.PostV1ModelMigration`: added.
- `ClientInterface.PostV1ModelMigrationByMigrationIdCancel`: added.
- `ClientInterface.PostV1ModelMigrationByMigrationIdContinue`: added.
- `ClientInterface.PostV1ModelMigrationByMigrationIdContinueWithBody`: added.
- `ClientInterface.PostV1ModelMigrationByMigrationIdFinish`: added.
- `ClientInterface.PostV1ModelMigrationEstimate`: added.
- `ClientInterface.PostV1ModelMigrationEstimateWithBody`: added.
- `ClientInterface.PostV1ModelMigrationReplaySet`: added.
- `ClientInterface.PostV1ModelMigrationReplaySetByReplaySetIdSubmit`: added.
- `ClientInterface.PostV1ModelMigrationReplaySetWithBody`: added.
- `ClientInterface.PostV1ModelMigrationWithBody`: added.
- `ClientInterface.PutV1ModelMigrationByMigrationIdSpendCap`: added.
- `ClientInterface.PutV1ModelMigrationByMigrationIdSpendCapWithBody`: added.
- `ClientWithResponsesInterface.GetV1ModelMigrationByMigrationIdWithResponse`: added.
- `ClientWithResponsesInterface.GetV1ModelMigrationModelsWithResponse`: added.
- `ClientWithResponsesInterface.GetV1ModelMigrationReplaySetByReplaySetIdWithResponse`: added.
- `ClientWithResponsesInterface.GetV1ModelMigrationReplaySetWithResponse`: added.
- `ClientWithResponsesInterface.GetV1ModelMigrationWithResponse`: added.
- `ClientWithResponsesInterface.PostV1ModelMigrationByMigrationIdCancelWithResponse`: added.
- `ClientWithResponsesInterface.PostV1ModelMigrationByMigrationIdContinueWithBodyWithResponse`: added.
- `ClientWithResponsesInterface.PostV1ModelMigrationByMigrationIdContinueWithResponse`: added.
- `ClientWithResponsesInterface.PostV1ModelMigrationByMigrationIdFinishWithResponse`: added.
- `ClientWithResponsesInterface.PostV1ModelMigrationEstimateWithBodyWithResponse`: added.
- `ClientWithResponsesInterface.PostV1ModelMigrationEstimateWithResponse`: added.
- `ClientWithResponsesInterface.PostV1ModelMigrationReplaySetByReplaySetIdSubmitWithResponse`: added.

## v0.35.1, 2026-12-16

- Regenerated the generated code (1 file changed, 526 insertions(+), 41 deletions(-)).
- `(*Client).PostV1AutoimproveJobByJobIdDismiss`: changed from func(context.Context, github.com/oapi-codegen/runtime/types.UUID, ...RequestEditorFn) (*net/http.Response, error) to func(context.Context, github.com/oapi-codegen/runtime/types.UUID, PostV1AutoimproveJobByJobIdDismissJSONRequestBody, ...RequestEditorFn) (*net/http.Response, error).
- `(*ClientWithResponses).PostV1AutoimproveJobByJobIdDismissWithResponse`: changed from func(context.Context, github.com/oapi-codegen/runtime/types.UUID, ...RequestEditorFn) (*PostV1AutoimproveJobByJobIdDismissResponse, error) to func(context.Context, github.com/oapi-codegen/runtime/types.UUID, PostV1AutoimproveJobByJobIdDismissJSONRequestBody, ...RequestEditorFn) (*PostV1AutoimproveJobByJobIdDismissResponse, error).
- `ClientInterface.PostV1AutoimproveJobByJobIdDismiss`: changed from func(context.Context, github.com/oapi-codegen/runtime/types.UUID, ...RequestEditorFn) (*net/http.Response, error) to func(context.Context, github.com/oapi-codegen/runtime/types.UUID, PostV1AutoimproveJobByJobIdDismissJSONRequestBody, ...RequestEditorFn) (*net/http.Response, error).
- `ClientInterface.PostV1AutoimproveJobByJobIdDismissWithBody`: added.
- `ClientWithResponsesInterface.PostV1AutoimproveJobByJobIdDismissWithBodyWithResponse`: added.
- `ClientWithResponsesInterface.PostV1AutoimproveJobByJobIdDismissWithResponse`: changed from func(context.Context, github.com/oapi-codegen/runtime/types.UUID, ...RequestEditorFn) (*PostV1AutoimproveJobByJobIdDismissResponse, error) to func(context.Context, github.com/oapi-codegen/runtime/types.UUID, PostV1AutoimproveJobByJobIdDismissJSONRequestBody, ...RequestEditorFn) (*PostV1AutoimproveJobByJobIdDismissResponse, error).
- `GetV1AgentByAgentIdResponse.GetJSON200`: changed from func() *struct{Data struct{Capabilities *[]GetV1AgentByAgentId200JSONResponseBodyDataCapabilities "json:\"capabilities\""; CreatedAt string "json:\"createdAt\""; CustomId *string "json:\"customId\""; Description *string "json:\"description\""; Id github.com/oapi-codegen/runtime/types.UUID "json:\"id\""; Industry *GetV1AgentByAgentId200JSONResponseBodyDataIndustry "json:\"industry\""; IndustryDescription *string "json:\"industryDescription\""; Name string "json:\"name\""; UpdatedAt string "json:\"updatedAt\""; WebsiteUrl *string "json:\"websiteUrl\""} "json:\"data\""} to func() *struct{Data struct{Capabilities *[]GetV1AgentByAgentId200JSONResponseBodyDataCapabilities "json:\"capabilities\""; CreatedAt string "json:\"createdAt\""; CustomId *string "json:\"customId\""; Description *string "json:\"description\""; Id github.com/oapi-codegen/runtime/types.UUID "json:\"id\""; Industry *GetV1AgentByAgentId200JSONResponseBodyDataIndustry "json:\"industry\""; IndustryDescription *string "json:\"industryDescription\""; Name string "json:\"name\""; SavedTestsPlanId *github.com/oapi-codegen/runtime/types.UUID "json:\"savedTestsPlanId\""; UpdatedAt string "json:\"updatedAt\""; WebsiteUrl *string "json:\"websiteUrl\""} "json:\"data\""}.
- `GetV1AgentByAgentIdResponse.JSON200`: changed from *struct{Data struct{Capabilities *[]GetV1AgentByAgentId200JSONResponseBodyDataCapabilities "json:\"capabilities\""; CreatedAt string "json:\"createdAt\""; CustomId *string "json:\"customId\""; Description *string "json:\"description\""; Id github.com/oapi-codegen/runtime/types.UUID "json:\"id\""; Industry *GetV1AgentByAgentId200JSONResponseBodyDataIndustry "json:\"industry\""; IndustryDescription *string "json:\"industryDescription\""; Name string "json:\"name\""; UpdatedAt string "json:\"updatedAt\""; WebsiteUrl *string "json:\"websiteUrl\""} "json:\"data\""} to *struct{Data struct{Capabilities *[]GetV1AgentByAgentId200JSONResponseBodyDataCapabilities "json:\"capabilities\""; CreatedAt string "json:\"createdAt\""; CustomId *string "json:\"customId\""; Description *string "json:\"description\""; Id github.com/oapi-codegen/runtime/types.UUID "json:\"id\""; Industry *GetV1AgentByAgentId200JSONResponseBodyDataIndustry "json:\"industry\""; IndustryDescription *string "json:\"industryDescription\""; Name string "json:\"name\""; SavedTestsPlanId *github.com/oapi-codegen/runtime/types.UUID "json:\"savedTestsPlanId\""; UpdatedAt string "json:\"updatedAt\""; WebsiteUrl *string "json:\"websiteUrl\""} "json:\"data\""}.
- `GetV1AgentResponse.GetJSON200`: changed from func() *struct{Data []struct{Capabilities *[]GetV1Agent200JSONResponseBodyDataCapabilities "json:\"capabilities\""; CreatedAt string "json:\"createdAt\""; CustomId *string "json:\"customId\""; Description *string "json:\"description\""; Id github.com/oapi-codegen/runtime/types.UUID "json:\"id\""; Industry *GetV1Agent200JSONResponseBodyDataIndustry "json:\"industry\""; IndustryDescription *string "json:\"industryDescription\""; Name string "json:\"name\""; UpdatedAt string "json:\"updatedAt\""; WebsiteUrl *string "json:\"websiteUrl\""} "json:\"data\""; Pagination struct{HasMore bool "json:\"hasMore\""; NextCursor *string "json:\"nextCursor\""; Total float64 "json:\"total\""} "json:\"pagination\""} to func() *struct{Data []struct{Capabilities *[]GetV1Agent200JSONResponseBodyDataCapabilities "json:\"capabilities\""; CreatedAt string "json:\"createdAt\""; CustomId *string "json:\"customId\""; Description *string "json:\"description\""; Id github.com/oapi-codegen/runtime/types.UUID "json:\"id\""; Industry *GetV1Agent200JSONResponseBodyDataIndustry "json:\"industry\""; IndustryDescription *string "json:\"industryDescription\""; Name string "json:\"name\""; SavedTestsPlanId *github.com/oapi-codegen/runtime/types.UUID "json:\"savedTestsPlanId\""; UpdatedAt string "json:\"updatedAt\""; WebsiteUrl *string "json:\"websiteUrl\""} "json:\"data\""; Pagination struct{HasMore bool "json:\"hasMore\""; NextCursor *string "json:\"nextCursor\""; Total float64 "json:\"total\""} "json:\"pagination\""}.
- `GetV1AgentResponse.JSON200`: changed from *struct{Data []struct{Capabilities *[]GetV1Agent200JSONResponseBodyDataCapabilities "json:\"capabilities\""; CreatedAt string "json:\"createdAt\""; CustomId *string "json:\"customId\""; Description *string "json:\"description\""; Id github.com/oapi-codegen/runtime/types.UUID "json:\"id\""; Industry *GetV1Agent200JSONResponseBodyDataIndustry "json:\"industry\""; IndustryDescription *string "json:\"industryDescription\""; Name string "json:\"name\""; UpdatedAt string "json:\"updatedAt\""; WebsiteUrl *string "json:\"websiteUrl\""} "json:\"data\""; Pagination struct{HasMore bool "json:\"hasMore\""; NextCursor *string "json:\"nextCursor\""; Total float64 "json:\"total\""} "json:\"pagination\""} to *struct{Data []struct{Capabilities *[]GetV1Agent200JSONResponseBodyDataCapabilities "json:\"capabilities\""; CreatedAt string "json:\"createdAt\""; CustomId *string "json:\"customId\""; Description *string "json:\"description\""; Id github.com/oapi-codegen/runtime/types.UUID "json:\"id\""; Industry *GetV1Agent200JSONResponseBodyDataIndustry "json:\"industry\""; IndustryDescription *string "json:\"industryDescription\""; Name string "json:\"name\""; SavedTestsPlanId *github.com/oapi-codegen/runtime/types.UUID "json:\"savedTestsPlanId\""; UpdatedAt string "json:\"updatedAt\""; WebsiteUrl *string "json:\"websiteUrl\""} "json:\"data\""; Pagination struct{HasMore bool "json:\"hasMore\""; NextCursor *string "json:\"nextCursor\""; Total float64 "json:\"total\""} "json:\"pagination\""}.
- `ImprovCustomerFlow.Agents`: changed from []struct{Capabilities *[]ImprovCustomerFlowAgentsCapabilities "json:\"capabilities\""; CreatedAt string "json:\"createdAt\""; CustomId *string "json:\"customId\""; Description *string "json:\"description\""; Id github.com/oapi-codegen/runtime/types.UUID "json:\"id\""; Industry *ImprovCustomerFlowAgentsIndustry "json:\"industry\""; IndustryDescription *string "json:\"industryDescription\""; Name string "json:\"name\""; UpdatedAt string "json:\"updatedAt\""; WebsiteUrl *string "json:\"websiteUrl\""} to []struct{Capabilities *[]ImprovCustomerFlowAgentsCapabilities "json:\"capabilities\""; CreatedAt string "json:\"createdAt\""; CustomId *string "json:\"customId\""; Description *string "json:\"description\""; Id github.com/oapi-codegen/runtime/types.UUID "json:\"id\""; Industry *ImprovCustomerFlowAgentsIndustry "json:\"industry\""; IndustryDescription *string "json:\"industryDescription\""; Name string "json:\"name\""; SavedTestsPlanId *github.com/oapi-codegen/runtime/types.UUID "json:\"savedTestsPlanId\""; UpdatedAt string "json:\"updatedAt\""; WebsiteUrl *string "json:\"websiteUrl\""}.
- `NewPostV1AutoimproveJobByJobIdDismissRequest`: changed from func(string, github.com/oapi-codegen/runtime/types.UUID) (*net/http.Request, error) to func(string, github.com/oapi-codegen/runtime/types.UUID, PostV1AutoimproveJobByJobIdDismissJSONRequestBody) (*net/http.Request, error).
- `PostV1AgentBuildResponse.GetJSON201`: changed from func() *struct{Data struct{Capabilities *[]PostV1AgentBuild201JSONResponseBodyDataCapabilities "json:\"capabilities\""; CreatedAt string "json:\"createdAt\""; CustomId *string "json:\"customId\""; Description *string "json:\"description\""; Id github.com/oapi-codegen/runtime/types.UUID "json:\"id\""; Industry *PostV1AgentBuild201JSONResponseBodyDataIndustry "json:\"industry\""; IndustryDescription *string "json:\"industryDescription\""; Name string "json:\"name\""; UpdatedAt string "json:\"updatedAt\""; WebsiteUrl *string "json:\"websiteUrl\""} "json:\"data\""} to func() *struct{Data struct{Capabilities *[]PostV1AgentBuild201JSONResponseBodyDataCapabilities "json:\"capabilities\""; CreatedAt string "json:\"createdAt\""; CustomId *string "json:\"customId\""; Description *string "json:\"description\""; Id github.com/oapi-codegen/runtime/types.UUID "json:\"id\""; Industry *PostV1AgentBuild201JSONResponseBodyDataIndustry "json:\"industry\""; IndustryDescription *string "json:\"industryDescription\""; Name string "json:\"name\""; SavedTestsPlanId *github.com/oapi-codegen/runtime/types.UUID "json:\"savedTestsPlanId\""; UpdatedAt string "json:\"updatedAt\""; WebsiteUrl *string "json:\"websiteUrl\""} "json:\"data\""}.
- `PostV1AgentBuildResponse.JSON201`: changed from *struct{Data struct{Capabilities *[]PostV1AgentBuild201JSONResponseBodyDataCapabilities "json:\"capabilities\""; CreatedAt string "json:\"createdAt\""; CustomId *string "json:\"customId\""; Description *string "json:\"description\""; Id github.com/oapi-codegen/runtime/types.UUID "json:\"id\""; Industry *PostV1AgentBuild201JSONResponseBodyDataIndustry "json:\"industry\""; IndustryDescription *string "json:\"industryDescription\""; Name string "json:\"name\""; UpdatedAt string "json:\"updatedAt\""; WebsiteUrl *string "json:\"websiteUrl\""} "json:\"data\""} to *struct{Data struct{Capabilities *[]PostV1AgentBuild201JSONResponseBodyDataCapabilities "json:\"capabilities\""; CreatedAt string "json:\"createdAt\""; CustomId *string "json:\"customId\""; Description *string "json:\"description\""; Id github.com/oapi-codegen/runtime/types.UUID "json:\"id\""; Industry *PostV1AgentBuild201JSONResponseBodyDataIndustry "json:\"industry\""; IndustryDescription *string "json:\"industryDescription\""; Name string "json:\"name\""; SavedTestsPlanId *github.com/oapi-codegen/runtime/types.UUID "json:\"savedTestsPlanId\""; UpdatedAt string "json:\"updatedAt\""; WebsiteUrl *string "json:\"websiteUrl\""} "json:\"data\""}.
- `PostV1AgentResponse.GetJSON201`: changed from func() *struct{Data struct{Capabilities *[]PostV1Agent201JSONResponseBodyDataCapabilities "json:\"capabilities\""; CreatedAt string "json:\"createdAt\""; CustomId *string "json:\"customId\""; Description *string "json:\"description\""; Id github.com/oapi-codegen/runtime/types.UUID "json:\"id\""; Industry *PostV1Agent201JSONResponseBodyDataIndustry "json:\"industry\""; IndustryDescription *string "json:\"industryDescription\""; Name string "json:\"name\""; UpdatedAt string "json:\"updatedAt\""; WebsiteUrl *string "json:\"websiteUrl\""} "json:\"data\""} to func() *struct{Data struct{Capabilities *[]PostV1Agent201JSONResponseBodyDataCapabilities "json:\"capabilities\""; CreatedAt string "json:\"createdAt\""; CustomId *string "json:\"customId\""; Description *string "json:\"description\""; Id github.com/oapi-codegen/runtime/types.UUID "json:\"id\""; Industry *PostV1Agent201JSONResponseBodyDataIndustry "json:\"industry\""; IndustryDescription *string "json:\"industryDescription\""; Name string "json:\"name\""; SavedTestsPlanId *github.com/oapi-codegen/runtime/types.UUID "json:\"savedTestsPlanId\""; UpdatedAt string "json:\"updatedAt\""; WebsiteUrl *string "json:\"websiteUrl\""} "json:\"data\""}.
- `PostV1AgentResponse.JSON201`: changed from *struct{Data struct{Capabilities *[]PostV1Agent201JSONResponseBodyDataCapabilities "json:\"capabilities\""; CreatedAt string "json:\"createdAt\""; CustomId *string "json:\"customId\""; Description *string "json:\"description\""; Id github.com/oapi-codegen/runtime/types.UUID "json:\"id\""; Industry *PostV1Agent201JSONResponseBodyDataIndustry "json:\"industry\""; IndustryDescription *string "json:\"industryDescription\""; Name string "json:\"name\""; UpdatedAt string "json:\"updatedAt\""; WebsiteUrl *string "json:\"websiteUrl\""} "json:\"data\""} to *struct{Data struct{Capabilities *[]PostV1Agent201JSONResponseBodyDataCapabilities "json:\"capabilities\""; CreatedAt string "json:\"createdAt\""; CustomId *string "json:\"customId\""; Description *string "json:\"description\""; Id github.com/oapi-codegen/runtime/types.UUID "json:\"id\""; Industry *PostV1Agent201JSONResponseBodyDataIndustry "json:\"industry\""; IndustryDescription *string "json:\"industryDescription\""; Name string "json:\"name\""; SavedTestsPlanId *github.com/oapi-codegen/runtime/types.UUID "json:\"savedTestsPlanId\""; UpdatedAt string "json:\"updatedAt\""; WebsiteUrl *string "json:\"websiteUrl\""} "json:\"data\""}.
- `PutV1AgentByAgentIdResponse.GetJSON200`: changed from func() *struct{Data struct{Capabilities *[]PutV1AgentByAgentId200JSONResponseBodyDataCapabilities "json:\"capabilities\""; CreatedAt string "json:\"createdAt\""; CustomId *string "json:\"customId\""; Description *string "json:\"description\""; Id github.com/oapi-codegen/runtime/types.UUID "json:\"id\""; Industry *PutV1AgentByAgentId200JSONResponseBodyDataIndustry "json:\"industry\""; IndustryDescription *string "json:\"industryDescription\""; Name string "json:\"name\""; UpdatedAt string "json:\"updatedAt\""; WebsiteUrl *string "json:\"websiteUrl\""} "json:\"data\""} to func() *struct{Data struct{Capabilities *[]PutV1AgentByAgentId200JSONResponseBodyDataCapabilities "json:\"capabilities\""; CreatedAt string "json:\"createdAt\""; CustomId *string "json:\"customId\""; Description *string "json:\"description\""; Id github.com/oapi-codegen/runtime/types.UUID "json:\"id\""; Industry *PutV1AgentByAgentId200JSONResponseBodyDataIndustry "json:\"industry\""; IndustryDescription *string "json:\"industryDescription\""; Name string "json:\"name\""; SavedTestsPlanId *github.com/oapi-codegen/runtime/types.UUID "json:\"savedTestsPlanId\""; UpdatedAt string "json:\"updatedAt\""; WebsiteUrl *string "json:\"websiteUrl\""} "json:\"data\""}.
- `PutV1AgentByAgentIdResponse.JSON200`: changed from *struct{Data struct{Capabilities *[]PutV1AgentByAgentId200JSONResponseBodyDataCapabilities "json:\"capabilities\""; CreatedAt string "json:\"createdAt\""; CustomId *string "json:\"customId\""; Description *string "json:\"description\""; Id github.com/oapi-codegen/runtime/types.UUID "json:\"id\""; Industry *PutV1AgentByAgentId200JSONResponseBodyDataIndustry "json:\"industry\""; IndustryDescription *string "json:\"industryDescription\""; Name string "json:\"name\""; UpdatedAt string "json:\"updatedAt\""; WebsiteUrl *string "json:\"websiteUrl\""} "json:\"data\""} to *struct{Data struct{Capabilities *[]PutV1AgentByAgentId200JSONResponseBodyDataCapabilities "json:\"capabilities\""; CreatedAt string "json:\"createdAt\""; CustomId *string "json:\"customId\""; Description *string "json:\"description\""; Id github.com/oapi-codegen/runtime/types.UUID "json:\"id\""; Industry *PutV1AgentByAgentId200JSONResponseBodyDataIndustry "json:\"industry\""; IndustryDescription *string "json:\"industryDescription\""; Name string "json:\"name\""; SavedTestsPlanId *github.com/oapi-codegen/runtime/types.UUID "json:\"savedTestsPlanId\""; UpdatedAt string "json:\"updatedAt\""; WebsiteUrl *string "json:\"websiteUrl\""} "json:\"data\""}.
- `ScriptedCustomerFlow.Agents`: changed from []struct{Capabilities *[]ScriptedCustomerFlowAgentsCapabilities "json:\"capabilities\""; CreatedAt string "json:\"createdAt\""; CustomId *string "json:\"customId\""; Description *string "json:\"description\""; Id github.com/oapi-codegen/runtime/types.UUID "json:\"id\""; Industry *ScriptedCustomerFlowAgentsIndustry "json:\"industry\""; IndustryDescription *string "json:\"industryDescription\""; Name string "json:\"name\""; UpdatedAt string "json:\"updatedAt\""; WebsiteUrl *string "json:\"websiteUrl\""} to []struct{Capabilities *[]ScriptedCustomerFlowAgentsCapabilities "json:\"capabilities\""; CreatedAt string "json:\"createdAt\""; CustomId *string "json:\"customId\""; Description *string "json:\"description\""; Id github.com/oapi-codegen/runtime/types.UUID "json:\"id\""; Industry *ScriptedCustomerFlowAgentsIndustry "json:\"industry\""; IndustryDescription *string "json:\"industryDescription\""; Name string "json:\"name\""; SavedTestsPlanId *github.com/oapi-codegen/runtime/types.UUID "json:\"savedTestsPlanId\""; UpdatedAt string "json:\"updatedAt\""; WebsiteUrl *string "json:\"websiteUrl\""}.
- `VoicemailCustomerFlow.Agents`: changed from []struct{Capabilities *[]VoicemailCustomerFlowAgentsCapabilities "json:\"capabilities\""; CreatedAt string "json:\"createdAt\""; CustomId *string "json:\"customId\""; Description *string "json:\"description\""; Id github.com/oapi-codegen/runtime/types.UUID "json:\"id\""; Industry *VoicemailCustomerFlowAgentsIndustry "json:\"industry\""; IndustryDescription *string "json:\"industryDescription\""; Name string "json:\"name\""; UpdatedAt string "json:\"updatedAt\""; WebsiteUrl *string "json:\"websiteUrl\""} to []struct{Capabilities *[]VoicemailCustomerFlowAgentsCapabilities "json:\"capabilities\""; CreatedAt string "json:\"createdAt\""; CustomId *string "json:\"customId\""; Description *string "json:\"description\""; Id github.com/oapi-codegen/runtime/types.UUID "json:\"id\""; Industry *VoicemailCustomerFlowAgentsIndustry "json:\"industry\""; IndustryDescription *string "json:\"industryDescription\""; Name string "json:\"name\""; SavedTestsPlanId *github.com/oapi-codegen/runtime/types.UUID "json:\"savedTestsPlanId\""; UpdatedAt string "json:\"updatedAt\""; WebsiteUrl *string "json:\"websiteUrl\""}.
- `(*Client).PostV1AutoimproveJobByJobIdDismissWithBody`: added.
- `(*ClientWithResponses).PostV1AutoimproveJobByJobIdDismissWithBodyWithResponse`: added.
- `AutoimproveJob.DismissNote`: added.
- `AutoimproveJob.DismissReason`: added.
- `AutoimproveJob.DismissedAt`: added.
- `AutoimproveJob.DismissedByUserId`: added.
- `AutoimproveJob.Effect`: added.
- `AutoimproveJob.PromotedAt`: added.
- `AutoimproveJob.PromotedByUserId`: added.
- `AutoimproveJob.RolledBackByUserId`: added.

## v0.35.0, 2026-12-16

- Add `IssueSensitivity` to `CreateOrgProjectInput`, `UpdateOrgProjectInput`, `OrgProject` and `ProjectConfig`, with the `CreateOrgProjectInputIssueSensitivity`, `UpdateOrgProjectInputIssueSensitivity`, `OrgProjectIssueSensitivity` and `ProjectConfigIssueSensitivity` enums. Each has `HIGH`, `LOW` and `NORMAL` constants.
- Add `SimulationPlanJobAgentVersion` and `SimulationPlanJobAgentVersionSource`, with the `DRAFT`, `LIVEATSTART` and `RECORDED` constants.
- Add `GetSimulationPlanJobResponse.AgentVersions`.
- Add `AgentVersions` to the inline element type of `GetSimulationPlanJobsResponse.Data`. Code that names this anonymous struct type must change.
- Add `MetricPolicyResponse.ForAgentId`.
- Add `ExcludedAgentIds` to the inline element type of `MetricPolicyResponse.Metrics`. Code that names this anonymous struct type must change.

## v0.34.0, 2026-12-15

- Add `GetV1AgentByAgentIdTimeline` with `GetV1AgentByAgentIdTimelineParams`, `GetV1AgentByAgentIdTimelineResponse`, `AgentTimeline` and `AgentTimelineItem`, including the `AgentTimelineItemKind`, `AgentTimelineItemScope`, `AgentTimelineItemStartedByType` and `AgentTimelineItemState` enums. It has `WithResponse` variants, a request builder and a response parser.
- Add `PostV1AutoimproveJobByJobIdRollback` with `WithResponse` variants, a request builder and a response parser.
- Add `ClientInterface` and `ClientWithResponsesInterface` methods for both new endpoints. Custom implementations and mocks must add them.
- Add `PromotedVersionId`, `RolledBackAt` and `StagingBaseVersionId` to `AutoimproveJob` and `AutoimproveJobDetail`, and the `VERSION` staging kind constants.
- Change `AutoimproveJob.ObjectiveMetricDefinitionId` and `AutoimproveJobDetail.ObjectiveMetricDefinitionId` from `uuid.UUID` to `*types.UUID`. Callers must handle a pointer.
- Add `LiveReportDocumentDetail` and change `GetV1LiveReportByReportIdDocumentByDocumentIdResponse.JSON200` and `GetJSON200` to return it instead of `LiveReportDocument`. The inline `LiveReportDocument.Document` type also changed.
- Add `LiveReportDocumentTriggerFIRSTCALLS`.
- Add `SkipTestSetup` to `PostV1AgentBuildJSONBody` and `PostV1AgentBuildJSONRequestBody`.
- Add `RunPlanFlowSelection.EnvironmentOverrideId` and `SimulationPlanFlowConfig.EnvironmentOverride`.

## v0.33.0, 2026-12-11

- Add end user endpoints: `PostV1PhoneNumberEndUser`, `GetV1PhoneNumberEndUser` and `PostV1PhoneNumberEndUserDocumentUpload`, with `CreateEndUserInput`, `CreateEndUserDocumentUploadInput`, `EndUserResponse` and `EndUserDocumentUploadResponse`. Each has `WithBody` and `WithResponse` variants, request builders and response parsers.
- Add `PostV1PhoneNumberByPhoneNumberIdRefreshVerification`, `PhoneNumberResponse.VerificationStatus` and `PhoneNumberResponse.VerificationRejectionReason`.
- Add `DeleteV1AgentEndpointByEndpointId` with `DeleteAgentEndpointResponse`, and `GetV1OrgMember` with `OrgMember` and `ListOrgMembersResponse`.
- Add `ClientInterface` and `ClientWithResponsesInterface` methods for all the new endpoints. Custom implementations and mocks of these interfaces must add them.
- Add `GetJSON403` and `JSON403` to `PostV1AgentEndpointResponse` and `PutV1AgentEndpointByEndpointIdResponse`, and `UpdateAgentEndpointInput.Value`.
- Add `MaxInvalidatedRetries` to `CreateRunPlanFromConfig`, `CreateRunPlanFromTemplate`, `InlineRunPlanConfig`, `QaSimulationPlanConfig`, `RunPlanResponse`, `RunSimulationFromTemplate`, `SimulationPlanConfig` and `UpdateRunPlanInput`.
- Add `CodeSwitching`, `KnowledgeBaseDocumentIds`, `Languages`, `ScreeningExpectedResponses`, `ToolDefinitionIds` and `VoicemailExpectedScript` to `CreateRunPlanFromTemplate` and `RunSimulationFromTemplate`.
- Remove `SimulationRunGroupReportDocument.Autopilot` and its `SimulationRunGroupReportDocumentAutopilotNotReproduced*` types. Use the new `SimulationRunGroupReportDocument.AutoOptimization` and its `SimulationRunGroupReportDocumentAutoOptimizationNotReproduced*` types.
- Remove `JSON409` and `GetJSON409` from `DeleteV1OrgProjectByProjectIdMemberByMemberIdResponse` and `PutV1OrgProjectByProjectIdMemberByMemberIdResponse`.
- Raise the `go` directive in `go.mod` to 1.26.12, which fixes three Go standard library vulnerabilities reported by `govulncheck`.

## v0.32.0, 2026-12-10

- Change `GetV1PhoneNumberAllowance`, `GetV1PhoneNumberAllowanceWithResponse` and `NewGetV1PhoneNumberAllowanceRequest` to take a new `*GetV1PhoneNumberAllowanceParams` argument. The same change applies to `ClientInterface` and `ClientWithResponsesInterface`. Callers and mocks must be updated; pass `nil` for the old behavior.
- Add `GetV1PhoneNumberAllowanceParams.Country` with the `GetV1PhoneNumberAllowanceParamsCountry` enum (`CA`, `MT`, `US`).
- Add `GetV1PhoneNumberAllowanceResponse.JSON400` and `GetJSON400`, and `PhoneNumberAllowanceResponse.FreeUsed`.
- Add Malta (`MT`) support: `CreatePhoneNumberInputCountryMT`, `PhoneNumberAutoPickInputCountryMT` and `GetV1PhoneNumberAvailableParamsCountryMT`.
- Remove `SimulationJobInvalidationReasonHARNESSFAULT` and add `SimulationJobInvalidationReasonROARKISSUE`.
- Add `MetricDefinitionId` to the anonymous `SimulationRunGroupReportDocument.Scorecard` struct. Code that builds or assigns this struct must be updated.
- Update doc comments for retries, invalidation and phone number allowance.

## v0.31.0, 2026-12-09

- Add `PatchV1IssueByIssueId` (with `UpdateIssueInput`, `PatchV1IssueByIssueIdJSONRequestBody`) and `PostV1IssueByIssueIdMerge` (with `MergeIssuesInput`, `PostV1IssueByIssueIdMergeJSONRequestBody`) to `Client` and `ClientWithResponses`, including the `WithBody` and `WithResponse` variants, request builders and response parsers.
- Add `ClientInterface` and `ClientWithResponsesInterface` methods for the two new issue endpoints. Custom implementations and mocks of these interfaces must add them.
- Add `GetV1IssueParams.Scope` (`GetV1IssueParamsScope`: `LIVE`, `SIMULATED`), and `Issue.Scope` and `IssueDetail.Scope` with the `IssueScope` and `IssueDetailScope` enums.
- Add `Issue.Alerts`, `Issue.Cause`, `Issue.MergedIntoIssueId`, `IssueDetail.Alerts`, `IssueDetail.Cause`, `IssueDetail.MergedIntoIssueId` and `IssueConversation.Cause`.
- Add `IssueResolutionReasonMERGED` and `IssueResolutionReasonGROUPEDBYCAUSE`.
- Add `SimulationJobInvalidationReasonHARNESSFAULT`.
- Add `SimulationRunDebriefReport.AcknowledgedThemes`, `SimulationRunGroupReportDocument.Acknowledged` and `SimulationRunGroupReportDocument.Autopilot`, with their enum types.
- Add an `IssueStatus` field (`OPEN`, `ACKED`, `RESOLVED`) to debrief themes.
- Change the anonymous struct types of `SimulationRunDebriefReport.Themes`, `SimulationRunGroupReportDocument.Issues`, `SimulationRunGroupReportDocument.SmallerItems` and `LiveReportDocument.Document`. Code that builds or assigns these structs must be updated.

## v0.30.0, 2026-12-08

- Add `AlertThresholdTrigger.ResolveWhen` with the `AlertThresholdTriggerResolveWhen` enum (`CHECKS_PASS`, `NO_FAILURES_FOR`).
- Add `Issue.Resolution` and `IssueDetail.Resolution` (`IssueResolution`), with the `IssueResolutionReason` enum (`ALERT_CHANGED`, `CALLS_PASSED`, `CHECKS_PASSED`, `MANUAL`, `NO_FAILURES`, `QUIET`, `REGRADED`).
- Add the optional `AgentId` field to `GetV1CustomerFlowParams`.
- Add `SimulationRunDebriefReport.Questions` and `SimulationRunGroupReportDocument.Questions`, with the `...QuestionsImpact` enums (`LOW`, `MEDIUM`, `HIGH`, `CRITICAL`).
- Add a `Source` field (`CHECK` or `REVIEW`) to report themes, issues and smaller items: `SimulationRunDebriefReportThemesSource`, `SimulationRunGroupReportDocumentIssuesSource`, `SimulationRunGroupReportDocumentSmallerItemsSource` and `LiveReportDocumentDocumentThemesSource`.
- Add a suggested metric to debrief themes, with the `SimulationRunDebriefReportThemesSuggestedMetricKind` (`ADD_METRIC`, `CREATE_METRIC`) and `SimulationRunDebriefReportThemesSuggestedMetricStatus` (`PROPOSED`, `APPLIED`, `DISMISSED`) enums.
- Change the anonymous struct types of `LiveReportDocument.Document`, `SimulationRunDebriefReport.Themes`, `SimulationRunGroupReportDocument.Issues` and `SimulationRunGroupReportDocument.SmallerItems`: their elements gain new fields. Code that builds or assigns the old struct types must change.

## v0.29.1, 2026-12-05

- Add the `AZURE` LLM and speech-to-speech provider: `AgentConfigLlmProviderAZURE`, `AgentLlmConfigProviderAZURE`, `AgentSpeechToSpeechConfigProviderAZURE`, `PostV1AgentBuildJSONBodyLlmProviderAZURE`, `UpdateAgentDraftInputSettingsSubAgentsModelConfigs0LlmProviderAZURE` and `UpdateAgentDraftInputSettingsSubAgentsModelConfigs1SpeechToSpeechProviderAZURE`. Each matching `Valid()` method accepts the new value.

## v0.29.0, 2026-12-04

- Add the `AIRCAPS` speech-to-text provider: `AgentConfigSttProviderAIRCAPS`, `AgentSttConfigProviderAIRCAPS`, `PostV1AgentBuildJSONBodySttProviderAIRCAPS` and `UpdateAgentDraftInputSettingsSubAgentsModelConfigs0SttProviderAIRCAPS`.
- Add `SimulationRunGroup.History` (`SimulationRunGroupHistoryPoint`) and `SimulationRunGroup.RunAggregates` (`SimulationRunGroupRunAggregates`).
- Add the `ParticipantRole` enums with `AGENT` and `CUSTOMER` values for the history point, run aggregate and report document aggregates, plus the matching `IsCore` enums.
- Change the anonymous struct type of `SimulationRunGroupReportDocument.Aggregates`: its elements gain the optional `MetricDefinitionId` and `ParticipantRole` fields. Code that builds or assigns the old struct type must change.

## v0.28.0, 2026-12-03

- Add pronunciation list endpoints: `GetV1MetricPronunciationLists`, `PostV1MetricPronunciationLists`, `GetV1MetricPronunciationListsByListId`, `PutV1MetricPronunciationListsByListId`, `PutV1MetricPronunciationListsByListIdEntries` and `DeleteV1MetricPronunciationListsByListId`, with `WithBody` and `WithResponse` variants. Add `CreatePronunciationListInput`, `GetV1MetricPronunciationListsParams`, `PronunciationList` config helpers on `ProjectConfig_Resources_Item` and `ConfigBundleResources0`, and the `PronunciationList` change kinds on `ConfigApplyChangeKind` and `ConfigDiffChangeKind`. Add `Pronunciation` to `CollectorMetricConfig`.
- Add `PostV1MetricCollectionJobsEstimate` and the `MetricCollectionJobEstimate` type. Add `SourceValues` (`MEASURE`, `STORED`) to `CreateMetricCollectionJobInput`.
- Add `FlowSequences` to `CreateRunPlanFromTemplate`.
- Add condition types `CALLDIRECTION`, `CALLENDEDSTATUS` and `CALLDURATION` to metric policy and filter conditions.
- Add accents and languages `VN`, `TA`, `TE` and `VI` to improv flow variant persona and handoff persona enums.
- Breaking: `Filters` on `AlertThresholdTrigger` and `CollectorConfig` now holds conditions as `AlertThresholdTrigger_Filters_Conditions_Item` and `CollectorConfig_Filters_Conditions_Item`, a union of `...Conditions0` and `...Conditions1`. The old `...FiltersConditionsOperator` and `...FiltersConditionsType` types and their constants are removed.
- Breaking: the `SimulationFlowSequenceRun` type, its status enum and its step outcome enum changed definition, so code that names them must change.

## v0.27.0, 2026-12-02

- Add an `OffScript` field to transcript entries in `GetV1CallByCallIdTranscriptResponse.JSON200` and `GetV1ChatByIdTranscriptResponse.JSON200`. It holds `Action` (`ADAPT`, `HANGUP`, `HANGUP_INVALIDATE`, `MOVE_ON`), `Cause` (`AGENT_PRESSED`, `AGENT_SAID`, `SILENCE`), `Part` (`ATTEMPT`, `REACTION`), `Reaction` (`REPEAT`, `RESPOND`, `SAY`, `STAY_SILENT`), `Attempt`, `MaxAttempts`, `OccurredAt` and `Step`, each with its own generated enum type. The anonymous struct types behind both `JSON200` fields and their `GetJSON200` methods change, so code that names them must change.
- Add `RequiredData` (`AGENT_RECORDING`, `AGENT_TOOL_INVOCATIONS`, `AGENT_TRACES`, `AGENT_TRANSCRIPT`) and `LimitRange` to `CreateThresholdResponse`, `ThresholdMetricResponse`, `FormulaMetricResponse`, `HttpRequestMetricResponse`, `LlmJudgeMetricResponse`, `PatternMetricResponse` and `ProviderMetricResponse`, with a `...RequiredData` enum type for each.
- Add `DisplayName` and `Rule` to `IssueCheck` and `ThresholdMetricDetails`.
- Add an `AgentId` filter to `GetV1IssueParams`.

## v0.26.0, 2026-12-01

- Add run plan flow sequences: `RunPlanFlowSequence`, `RunPlanFlowSequenceStep`, `RunPlanFlowSequenceCustomer` and `RunPlanFlowSequenceResponse`, with `OnStepFailure` enums (`CONTINUE`, `STOP`). Add a `FlowSequences` field to `CreateRunPlanFromConfig`, `InlineRunPlanConfig`, `UpdateRunPlanInput`, `RunPlanResponse` and `SimulationPlanConfig`, plus `SimulationPlanFlowSequenceConfig` and its step and customer config types.
- Add flow sequence results: `SimulationFlowSequenceRun` (with status and step outcome enums), `SimulationFlowSequenceRunSummary` and `SimulationJobFlowSequence`. Add `FlowSequenceRuns` and `FlowSequenceSummary` to `SimulationRunResults` and `GetSimulationPlanJobResponse`, and `FlowSequence` to `SimulationJobResponse`.
- Add `Evaluation` (`EACH_CALL`, `WINDOW`), `Scope` (`ALL`, `LIVE`, `SIMULATED`) and `Filters` to `AlertThresholdTrigger`, with new enum types and `Valid` methods. Add `Alert` (`ThresholdAlertInput`) to `CreateThresholdInput`.
- `AlertThresholdTrigger.Aggregation`, `Operator`, `ThresholdValue` and `WindowMinutes` are now pointers.
- `SimulationPlanConfig.Flows` is now `*[]SimulationPlanFlowConfig`.
- The threshold create endpoint now returns `CreateThresholdResponse` instead of `ThresholdMetricResponse` in `PostV1MetricDefinitionsByIdOrSlugThresholdsResponse.JSON201`. Code that names the old anonymous struct type must change.
- Add `Agents` (`IssueAgent`) and `CallCount` to `Issue` and `IssueDetail`. Add `DurationMs` and `Title` to `IssueConversation`.

## v0.25.0, 2026-11-28

- Add `HoldMode` (`CUSTOM`, `DEFAULT`, `NEVER`), `HoldInstructions` and `HoldMaxSeconds` to `FlowHappyPathInput`, `FlowEdgeCaseInput`, `UpdateFlowVariantInput`, `ImprovFlowVariant`, `ScriptedFlowVariant` and `VoicemailFlowVariant`, each with its own `...HoldMode` enum type and `Valid` method.
- Add the same three fields to `HappyPath` and `EdgeCases` on `ImprovFlowConfig`. This changes their anonymous struct types, so code that names those types must change.
- Add `IssueDetail` (with `IssueDetailSeverity`, `IssueDetailSource` and `IssueDetailStatus` enums), `IssueCheck` and `IssueConversation`. Add `AgentId`, `AgentName`, `Check` and `Conversations` to `Issue`. The anonymous struct type behind `GetV1IssueResponse.JSON200` changes, so code that names it must change.
- Add `IssueConversation_MetricValues_Value` and `IssueConversation_SourceMetricValues_Value`, union types holding a number or a bool, with `As...`, `From...` and `Merge...` methods and JSON marshaling.
- Add `CoreMetrics` (a list of `SimulationCoreMetricRef`) to `RunPlanResponse` and `SimulationTemplate`.
- Add `IsCore` (`SimulationRunGroupReportDocumentAggregatesIsCore`) to the aggregates of `SimulationRunGroupReportDocument`. Its anonymous element struct type changes.
- Update doc comments on the simulation flow, plan and issue methods.

## v0.24.0, 2026-11-27

- Add `Capabilities` (a list of enum values such as `FAQ`, `CALLROUTING` and `APPOINTMENTBOOKING`), `IndustryDescription` and `WebsiteUrl` to the agent response data. This changes the anonymous struct types behind `GetV1AgentResponse.JSON200`, `GetV1AgentByAgentIdResponse.JSON200`, `PostV1AgentResponse.JSON201`, `PostV1AgentBuildResponse.JSON201` and `PutV1AgentByAgentIdResponse.JSON200`, plus `Agents` on `ImprovCustomerFlow`, `ScriptedCustomerFlow` and `VoicemailCustomerFlow`. Code that names those struct types must change.
- Add `IndustryDescription` and `WebsiteUrl` to `PostV1AgentJSONBody`, `PostV1AgentBuildJSONBody`, `PutV1AgentByAgentIdJSONBody` and their request body aliases. Add `IndustryDescription` to `GenerateSimulationResourcesInput` and `SimulationResourceGeneration`.
- Add the `RECRUITINGANDSTAFFING` industry enum value for agents and `GenerateSimulationResourcesInput`.
- Add `Phone` (`BLUETOOTH`, `LANDLINE`, `MOBILE`) and `LineNoise` to `CreateEnvironmentInput`, `UpdateEnvironmentInput` and `EnvironmentResponse`.
- Add the `GU` and `MR` language enum values to persona `Language` and `UnderstoodLanguages` types, including `PersonaConfig` and the persona request and response bodies.
- Add the `SUM` value `AlertThresholdTriggerAggregationSUM`.
- Add `NonZeroCount` to the aggregates of `SimulationRunGroupReportDocument`. Its anonymous element struct type changes.

## v0.23.0, 2026-11-26

- Add the simulation job rescore endpoints: `GetV1SimulationPlanJobByJobIdRescore` and `PostV1SimulationPlanJobByJobIdRescore` on `Client` and `ClientInterface`, and the matching `...WithResponse` methods on `ClientWithResponses` and `ClientWithResponsesInterface`. Also add the `New...Request` and `Parse...Response` helpers and `GetV1SimulationPlanJobByJobIdRescoreResponse` and `PostV1SimulationPlanJobByJobIdRescoreResponse`.
- Add `SimulationRunRescore`, `SimulationRunRescoreMetric` and the `SimulationRunRescoreStatus` enum (`COMPLETED`, `FAILED`, `RUNNING`) with its `Valid` method.
- Add `MaxAttempts` (1 to 5, default 3) and `TimeoutMs` (1000 to 300000, default 30000) to the HTTP request types: `ApiCheckRequestConfig`, `CreateHttpRequestDefinitionInput`, `UpdateHttpRequestDefinitionInput`, `HttpRequestDefinitionConfig`, `HttpRequestDefinitionResponse`, `HttpRequestDefinitionCreateResponse`, `HttpRequestMetricConfig` and `HttpRequestMetricDetails`. The inline `HttpRequest` struct on `HttpRequestMetricInput` gains both fields too, so code that names that struct type must change.
- Add `ApplicabilityCondition` to the metric input and response types, including `MetricConfig`, `PromptMetricInput`, `UpdateMetricDefinitionInput`, `UpdateMetricVariantInput`, `LlmJudgeMetricResponse` and `FormulaMetricResponse`. A conversation that does not meet the condition records `NOT_APPLICABLE` instead of a verdict.
- Add `CustomerFlows` and `InScopeCalls` to `SimulationRunMetricResult`, `CustomerFlows`, `InScopeSims` and `NotApplicable` to `SimulationRunPlanJobCheck`, and `CountedSims` to `SimulationRunPlanJobVerdict`. Add the `SimulationRunMetricFlow` type.
- Add `MetricDefinitionIds` and `ThemeSlugs` to the inline item types of `SimulationRunDebriefReport.KeyFindings` and `WentWell`, and `MetricDefinitionIds` to `ExecutiveSummary` sections. The anonymous struct types of these fields and of `LiveReportDocument.Document` changed, so code that names them must change.
- Add the two rescore methods to `ClientInterface` and `ClientWithResponsesInterface`, so custom implementations of those interfaces must add them.

## v0.22.1, 2026-11-25

- Add `SentById` and `SentVia` to `AutoimproveLogEntry`. Both are nullable pointers.
- Add the `AutoimproveLogEntrySentVia` enum with `AutoimproveLogEntrySentViaAPI`, `AutoimproveLogEntrySentViaPLATFORM` and `AutoimproveLogEntrySentViaROARKY`, and its `Valid` method.
- Update the doc comments on `AgentScope` and the `AgentConnectionCreate*AgentScope` types. `ALL` is refused with `too_many_agents` when the account has more agents than the project allows (25 unless raised for the project). `SELECTED` accepts up to 1,000 agents.

## v0.22.0, 2026-11-24

- Add customer flow folder updates: `PutV1CustomerFlowFolderByFolderId` and `PutV1CustomerFlowFolderByFolderIdWithBody` on `Client`, and `PutV1CustomerFlowFolderByFolderIdWithResponse` and `PutV1CustomerFlowFolderByFolderIdWithBodyWithResponse` on `ClientWithResponses`. Also add `NewPutV1CustomerFlowFolderByFolderIdRequest`, `NewPutV1CustomerFlowFolderByFolderIdRequestWithBody`, `ParsePutV1CustomerFlowFolderByFolderIdResponse`, `PutV1CustomerFlowFolderByFolderIdResponse` and `PutV1CustomerFlowFolderByFolderIdJSONRequestBody`.
- Add `UpdateCustomerFlowFolderInput` (`Color`, `Description`, `Name`, `ParentId`) and the `UpdateCustomerFlowFolderInputColor` enum with its values (`UpdateCustomerFlowFolderInputColorAMBER`, `BLUE`, `CYAN`, `GREEN`, `GREY`, `INDIGO`, `ORANGE`, `PEACH`, `PURPLE`, `RED`, `ROSE`, `TEAL`). Sending `ParentId` moves a folder, and null moves it to the top level.
- Folders can now nest, up to 5 levels deep. Add `ParentId` to `CreateCustomerFlowFolderInput`, `CustomerFlowFolder` and `CustomerFlowFolderWithCount`. Folder names are now unique within their parent folder.
- Add `IncludeSubfolders` to `GetV1CustomerFlowParams`, with the `GetV1CustomerFlowParamsIncludeSubfolders` type and its `GetV1CustomerFlowParamsIncludeSubfoldersTrue` and `GetV1CustomerFlowParamsIncludeSubfoldersFalse` values. Use it with `FolderId` to include flows in subfolders.
- Add `Folder` to `ScriptedFlowConfig` and `ImprovFlowConfig`.
- Add `JSON409` and `GetJSON409` to `DeleteV1CustomerFlowFolderByFolderIdResponse`, and `JSON404` and `GetJSON404` to `PostV1CustomerFlowFolderResponse`.
- `ClientInterface` and `ClientWithResponsesInterface` gained methods, so custom implementations must add `PutV1CustomerFlowFolderByFolderId`, `PutV1CustomerFlowFolderByFolderIdWithBody`, `PutV1CustomerFlowFolderByFolderIdWithResponse` and `PutV1CustomerFlowFolderByFolderIdWithBodyWithResponse`.

## v0.21.1, 2026-11-21

- Update the doc comments on `DeleteV1AgentByAgentId` and `DeleteV1AgentByAgentIdWithResponse` (on `ClientInterface`, `Client`, `ClientWithResponsesInterface` and `ClientWithResponses`). The 409 error now applies to saved simulation run plans, names each plan with its id, and points to `GET /v1/simulation/plan?agentId=...` to list them. Runs started without `saveAsPlan` never block deletion.

## v0.21.0, 2026-11-19

- Add `GetV1SimulationPhoneNumber` to `Client` and `ClientWithResponses` (as `GetV1SimulationPhoneNumberWithResponse`), plus `NewGetV1SimulationPhoneNumberRequest`, `ParseGetV1SimulationPhoneNumberResponse`, `GetV1SimulationPhoneNumberResponse` and the `SimulationPhoneNumberResponse` type (`E164`, `LocalityCode`, `ReservedForProject`).
- Add the `GO_HIGH_LEVEL` calendar provider, with `GoHighLevelLocation` on `PostV1ConnectionsCalendarJSONBody` and `PatchV1ConnectionsCalendarByConnectionIdJSONBody`, and `GetV1ConnectionsCalendarParamsProviderGOHIGHLEVEL` for filtering.
- Add a `DataTarget3` variant, with `As`, `From` and `Merge` helpers, to the calendar target responses for list, get, create and update.
- Add `GoHighLevelCalendar` to `ToolCalendarAppointmentType`, to `ToolHandler1.AppointmentTypes` items and to `ToolBody.Calendar.AppointmentTypes` items. The anonymous struct types of `ToolHandler1.AppointmentTypes` and `ToolBody.Calendar` changed, so code assigning those values needs updating.
- Add `DraftRunPlanId` to `SimulationResourceGeneration`, the quick test run plan, and the `SimulationResourceGenerationItemActionUPDATED` value.
- `ClientInterface` and `ClientWithResponsesInterface` gained methods, so custom implementations must add `GetV1SimulationPhoneNumber` and `GetV1SimulationPhoneNumberWithResponse`.

## v0.20.0, 2026-11-18

- Breaking: removed the agent setup endpoints under `/v1/agent/{agentId}/setup`: `GetV1AgentByAgentIdSetup`, `PostV1AgentByAgentIdSetup`, `GetV1AgentByAgentIdSetupBySetupId`, `PostV1AgentByAgentIdSetupBySetupIdAnswer`, `PostV1AgentByAgentIdSetupBySetupIdCancel` and `PostV1AgentByAgentIdSetupBySetupIdGuidance`, with their `WithBody` and `WithResponse` variants.
- Breaking: removed the `AgentSetup` and `AgentAutoSetupInput` types with their enums, the `AgentSetupCompletedWebhook` and `AgentSetupFailedWebhook` types, and the `WebhookEventJSONBody` methods `AsAgentSetupCompletedWebhook`, `FromAgentSetupCompletedWebhook` and `MergeAgentSetupCompletedWebhook`, plus the matching `AgentSetupFailedWebhook` methods.
- Breaking: removed the `AutoSetUpAgents` field from the `AgentConnectionCreate*`, `AgentConnectionUpdate*` and `AgentConnectionIntegration` types, and `AgentConnectionProviderInfo.SupportsAutoSetUp`.
- Breaking: removed the `AGENTSETUPCOMPLETED` and `AGENTSETUPFAILED` event constants, for example `AlertEventTriggerEventsAGENTSETUPCOMPLETED`.
- Breaking: removed `CreateAgentResponse` and its industry enum. `PostV1AgentResponse.JSON201` and `GetJSON201` now use an inline `Data` struct with the same fields.
- Added simulation resource generation endpoints under `/v1/simulation-generations/resources`: `GetV1SimulationGenerationsResources`, `PostV1SimulationGenerationsResources`, `GetV1SimulationGenerationsResourcesByGenerationId`, and the `Answer`, `Cancel` and `Guidance` methods, with `WithBody` and `WithResponse` variants.
- Added the `SimulationResourceGeneration`, `GenerateSimulationResourcesInput` and `SimulationResourceGenerationItem` types with their enums.
- Added `SimulationResourceGenerationCompletedWebhook` and `SimulationResourceGenerationFailedWebhook`, the matching `WebhookEventJSONBody` `As`, `From` and `Merge` methods, and the `SIMULATIONRESOURCEGENERATIONCOMPLETED` and `SIMULATIONRESOURCEGENERATIONFAILED` event constants.
- Added the `SMALLEST` provider constant for LLM, STT, TTS and speech-to-speech configs, for example `AgentTtsConfigProviderSMALLEST`.

## v0.19.0, 2026-11-17

- Breaking: the `/v1/integrations/calendar` and `/v1/integrations/mcp-server` endpoints moved to `/v1/connections/calendar` and `/v1/connections/mcp-server`. Every `...V1Integrations...` method on `Client` and `ClientWithResponses` is removed, for example `GetV1IntegrationsCalendar` and `PostV1IntegrationsMcpServerDiscover`. Use the `...V1Connections...` methods instead, for example `GetV1ConnectionsCalendar` and `PostV1ConnectionsMcpServerDiscover`. The related request builders, parsers and response and enum types are renamed the same way.
- Breaking: removed `GetV1Conversation`, `PostV1CliAuthToken`, `PostV1CliAuthTokenWithBody`, `PostV1PublicCampaignCreditByCampaignKeyClaim` and `PostV1PublicCampaignCreditVerify`, with their `WithBody`, `WithResponse` variants, request builders, parsers and response types.
- Added agent connection endpoints under `/v1/connections/agent`: `GetV1ConnectionsAgent`, `PostV1ConnectionsAgent`, `GetV1ConnectionsAgentByConnectionId`, `PatchV1ConnectionsAgentByConnectionId`, `DeleteV1ConnectionsAgentByConnectionId`, `PostV1ConnectionsAgentDiscover`, `GetV1ConnectionsAgentProviders`, and backfill methods such as `GetV1ConnectionsAgentByConnectionIdBackfills` and `PostV1ConnectionsAgentByConnectionIdBackfillsByBackfillIdCancel`.
- Added agent connection types `AgentConnectionCreateBody`, `AgentConnectionBackfill`, `AgentConnectionCapability`, and per-provider create bodies such as `AgentConnectionCreateBland`, `AgentConnectionCreateElevenLabs`, `AgentConnectionCreateGoogleCes`, `AgentConnectionCreateKore`, `AgentConnectionCreateLeaping` and `AgentConnectionCreateLivekit`.
- Added customer flow folder endpoints: `GetV1CustomerFlowFolder`, `PostV1CustomerFlowFolder` and `DeleteV1CustomerFlowFolderByFolderId`.
- Added the `FISHAUDIO` value `AgentConfigTtsProviderFISHAUDIO` to the agent TTS provider enum.
- `ClientInterface` and `ClientWithResponsesInterface` lost the removed methods and gained the new ones. Code that implements these interfaces, such as test mocks, must be updated.

## v0.18.0, 2026-11-17

- Breaking: `Label` in `PostV1IntegrationsCalendarGoogleAuthorizeUrlJSONBody` and `PostV1IntegrationsCalendarGoogleAuthorizeUrlJSONRequestBody` changed from `string` to `*string`, so it is now optional. Code that sets or reads it must be updated.
- Breaking: the anonymous calendar struct in `ToolBody.Calendar` and the `AppointmentTypes` element type in `ToolHandler1` gained an `EventTypeUri` field. Code that builds or assigns these struct types must be updated.
- Added Calendly calendar authorization: `PostV1IntegrationsCalendarCalendlyAuthorizeUrl` and `PostV1IntegrationsCalendarCalendlyAuthorizeUrlWithBody` on `Client`, and the matching `WithResponse` methods on `ClientWithResponses`, with request builders, response parsers and response types.
- `ClientInterface` and `ClientWithResponsesInterface` gained the new Calendly methods. Code that implements these interfaces, such as test mocks, must add them.
- Added a Calendly variant (`Target2`) to the calendar target response data, with `From...DataTarget2` and `Merge...DataTarget2` methods and a `CALENDLY` provider enum, for example `PostV1IntegrationsCalendarByConnectionIdTargets201JSONResponseBodyDataTarget2ProviderCALENDLY`.
- Added optional `EventTypeUri` to `ToolCalendarAppointmentType`, to name the Calendly event type to book by URI.

## v0.17.0, 2026-11-14

- Breaking: agent responses gained an `Industry` field. The anonymous data struct in the `JSON200` and `GetJSON200` types of `GetV1AgentResponse` and `GetV1AgentByAgentIdResponse` changed, as did `JSON201` and `GetJSON201` of `PostV1AgentResponse` and `PostV1AgentBuildResponse`, and `JSON200` and `GetJSON200` of `PutV1AgentByAgentIdResponse`. The `Agents` element type of `ImprovCustomerFlow`, `ScriptedCustomerFlow` and `VoicemailCustomerFlow` changed too. Code that builds or assigns these struct types must be updated. Code that reads fields by name still compiles.
- Added agent setup endpoints: `GetV1AgentByAgentIdSetup`, `PostV1AgentByAgentIdSetup`, `GetV1AgentByAgentIdSetupBySetupId`, `PostV1AgentByAgentIdSetupBySetupIdAnswer`, `PostV1AgentByAgentIdSetupBySetupIdGuidance` and `PostV1AgentByAgentIdSetupBySetupIdCancel`. Each has a `WithResponse` variant, a request builder, a response parser and a response type. The ones that send a body also have `WithBody` variants.
- Added the setup types `AgentSetup`, `AgentSetupItem`, `AgentSetupLayer`, `AgentSetupActivity`, `AgentSetupQuestion`, `RequestAgentSetupInput`, `AgentSetupMessageInput`, `AgentSetupExploreInput` and `AgentAutoSetupInput`, with the `AgentSetupStatus` enum (`PENDING`, `RUNNING`, `NEEDS_INPUT`, `COMPLETED`, `FAILED`, `CANCELLED`).
- Added the webhook types `AgentSetupCompletedWebhook` and `AgentSetupFailedWebhook`.
- Added optional `AutoSetup`, `Endpoint`, `Industry`, `Prompt`, `TestingInstructions` and `WebsiteUrl` fields to `PostV1AgentJSONBody` and `PostV1AgentJSONRequestBody`.
- Added `Industry` enums for agents, for example `PostV1AgentJSONBodyIndustry`, `RequestAgentSetupInputIndustry` and `CreateAgentResponseIndustry`, plus the `NewAgentEndpointInput` type.
- Added `JSON403`, `GetJSON403`, `JSON409` and `GetJSON409` to `PostV1AgentResponse`.
- `ClientInterface` and `ClientWithResponsesInterface` gained the new setup methods. Code that implements these interfaces, such as test mocks, must add them.

## v0.16.1, 2026-11-13

- Added phone line quality for environments. `CreateEnvironmentInput`, `UpdateEnvironmentInput` and `EnvironmentResponse` gained `LineQuality` and `LineCustom` fields. The values are `CLEAR`, `MINOR_LOSS`, `CELL_EDGE`, `POOR_CONNECTION`, `ONE_WAY_DEGRADED` and `CUSTOM`, for example `CreateEnvironmentInputLineQualityCELLEDGE`, and each enum has a `Valid` method.
- Added the `LineCustom` type, with `FromAgent` and `ToAgent` fields of the new `LineImpairment` type, which sets packet loss percent and mean burst length per direction for a `CUSTOM` line.
- Added the optional `CallsPerSecond` and `RampUpSeconds` fields to `CreateRunPlanFromConfig`, `CreateRunPlanFromTemplate`, `InlineRunPlanConfig`, `QaSimulationPlanConfig`, `RunSimulationFromTemplate`, `SimulationPlanConfig`, `UpdateRunPlanInput` and `RunPlanResponse`, to pace how fast a run dials.
- Added `GetSimulationPlanJobResponse.DialRate`, of the new type `SimulationRunPlanJobDialRate`, which reports the target and achieved calls per second and the ramp up.
- Added the `LINE_QUALITY` value to comparison and sweep properties, for example `CreateRunPlanFromConfigComparisonPropertyLINEQUALITY`, `RunPlanFlowOverridePropertyLINEQUALITY` and `SimulationTemplateSweepPropertyLINEQUALITY`.

## v0.16.0, 2026-11-12

- Breaking: calendar targets are now a union of Cal.com and Google targets. In `GetV1IntegrationsCalendarByConnectionIdTargetsResponse` and `GetV1IntegrationsCalendarByConnectionIdTargetsByTargetIdResponse`, the `JSON200` and `GetJSON200` types changed. The old `...DataTargetProvider` and `...DataTargetProviderCALCOM` types are removed. The replacements are the `...DataTarget0` (Cal.com, provider `CAL_COM`) and `...DataTarget1` (Google, provider `GOOGLE`) types, with a `Target` union wrapper. Both variants carry `CalendarId` and `Provider`.
- Breaking: the appointment types in `ToolBody.Calendar` and `ToolHandler1.AppointmentTypes` changed. `EventTypeId` is now optional (`*int`), and a new optional `CalendarTargetId` field was added. Code that sets or reads `EventTypeId` as an `int` must be updated.
- Added Google calendar endpoints: `PostV1IntegrationsCalendarGoogleAuthorizeUrl` and `GetV1IntegrationsCalendarByConnectionIdCalendars`.
- Added calendar target management: `PostV1IntegrationsCalendarByConnectionIdTargets`, `PutV1IntegrationsCalendarByConnectionIdTargetsByTargetId` and `DeleteV1IntegrationsCalendarByConnectionIdTargetsByTargetId`. Each has `WithBody` and `WithResponse` variants, a request builder and a response parser, and is on `ClientInterface` and `ClientWithResponsesInterface`.
- Added an optional `Timezone` field to calendar-related request and response bodies.
- Added provider values `GROQ`, `META`, `PHONIC` and `RIME` for LLM and speech-to-speech configs, `SONIOX` for speech-to-text, and `ASSEMBLYAI` and `DEEPGRAM` for text-to-speech. Examples: `AgentConfigLlmProviderGROQ`, `AgentSttConfigProviderSONIOX`, `AgentTtsConfigProviderDEEPGRAM` and the matching `PostV1AgentBuildJSONBody...` constants.

## v0.15.0, 2026-11-11

- Breaking: the anonymous `Settings` struct of `UpdateAgentDraftInput` gained an optional `VadMaxSilenceSecs` field (`*float64`). Composite literals of this struct type must be updated. Code that sets fields by name still compiles.
- Added `AgentVersionResponse.VadMaxSilenceSecs` (`*float64`), the longest silence the agent waits through when the caller sounds unfinished. Null uses `VadStopSecs` when that is set, else the default.
- Added doc comments to `AgentVersionResponse.VadStartSecs` and `AgentVersionResponse.VadStopSecs`.
- Raised the minimum Go version in `go.mod` from 1.26.10 to 1.26.11, which fixes the `net/http` vulnerability GO-2026-6859. The development image uses the matching Go 1.26.11 base image.

## v0.14.0, 2026-11-10

- Breaking: the calendar connection endpoints moved from `/v1/calendar/connection` to `/v1/integrations/calendar`. The old methods are removed: `GetV1CalendarConnection`, `PostV1CalendarConnection`, `GetV1CalendarConnectionByConnectionId`, `PatchV1CalendarConnectionByConnectionId`, `DeleteV1CalendarConnectionByConnectionId`, `PostV1CalendarConnectionByConnectionIdCheck`, `GetV1CalendarConnectionByConnectionIdTargets` and `GetV1CalendarConnectionByConnectionIdTargetsByTargetId`, with their `WithBody` and `WithResponse` variants and response types. The replacements are `GetV1IntegrationsCalendar`, `PostV1IntegrationsCalendar`, `GetV1IntegrationsCalendarByConnectionId`, `PatchV1IntegrationsCalendarByConnectionId`, `DeleteV1IntegrationsCalendarByConnectionId`, `PostV1IntegrationsCalendarByConnectionIdCheck` and the two `Targets` methods.
- Breaking: removed `PostV1AgentByAgentIdWebSessionTokens`, `CreateWebSessionTokenInput` and its `Modality` enum. Use `PostV1AgentByAgentIdConversations` with `CreateAgentConversationInput` and `CreateAgentWebConversationInput` instead. The result types are `AgentConversationCreated` and `AgentWebConversationCreated`.
- Breaking: removed the public prospect simulation endpoints `PostV1PublicProspectSimRun`, `GetV1PublicProspectSimReportByToken` and `GetV1PublicProspectSimReportByTokenObserverUrl`, with their variants and response types.
- Breaking: chat responses changed. In the `JSON200` and `GetJSON200` types of `GetV1ChatResponse`, `GetV1ChatByIdResponse` and `PostV1ChatResponse`, `DurationMs` is now `*float64` and `EndTimestamp` is now `*string`, and a required `Status` field was added. Code that reads or builds these values must be updated.
- Breaking: removed `AgentVersionResponseModalitiesCall`. Added `AgentConfigModalitiesVoice`, `AgentVersionResponseModalitiesVoice` and `CollectorConfigModalityVoice`, plus similar `Voice` modality values.
- Added conversation endpoints `GetV1Conversation` and `GetV1ConversationByConversationId`, with the types `Conversation`, `ConversationList`, `ConversationModality` and `ConversationStatus` (`PENDING`, `INPROGRESS`, `ENDED`).
- Added MCP server endpoints: `GetV1IntegrationsMcpServer`, `PostV1IntegrationsMcpServer`, `GetV1IntegrationsMcpServerByServerId`, `PatchV1IntegrationsMcpServerByServerId`, `DeleteV1IntegrationsMcpServerByServerId`, `PostV1IntegrationsMcpServerByServerIdRefresh` and `PostV1IntegrationsMcpServerDiscover`. Types include `McpServerCreateBody`, `McpServerUpdateBody`, `McpServerDiscoverBody`, `McpServerResponse`, `McpServerListResponse`, `McpServerTool` and `McpServerAuth`.
- `ClientInterface` and `ClientWithResponsesInterface` gained the new methods and lost the removed ones. Code that implements these interfaces, such as test mocks, must be updated.

## v0.13.0, 2026-11-10

- Breaking: the anonymous attribute struct gained a required `IsInferred` field (`bool`), true when the value was inferred from the conversation and not stated. This changes the `JSON200` and `GetJSON200` types of `GetV1CustomerResponse`, `GetV1CustomerByCustomerProfileIdResponse`, `PutV1CustomerByCustomerProfileIdNotesResponse`, `PutV1CustomerByCustomerProfileIdAttributesByKeyResponse`, `DeleteV1CustomerByCustomerProfileIdAttributesByKeyResponse` and `PostV1CustomerByCustomerProfileIdAttributesByKeyUnlockResponse`. Code that builds or assigns these struct types must be updated. Code that reads fields by name still compiles.
- Added calendar tools. `ToolBody` has an optional `Calendar` field, and `ToolResponse` has a `Calendar` field (`*ToolCalendar`), null for other tools.
- Added the types `ToolCalendar` and `ToolCalendarAppointmentType`, and the `ToolCalendarOperation` and `ToolBodyCalendarOperation` enums with the values `BOOK`, `CANCEL`, `CHECK_AVAILABILITY`, `LIST_BOOKINGS`, `LOOKUP_BOOKING` and `RESCHEDULE`. Each enum has a `Valid` method.
- Updated the doc comments of the tool create and replace methods to describe the `calendar` field.

## v0.12.0, 2026-11-08

- Breaking: the anonymous customer struct gained an optional `ExternalId` field (`*string`) in `CallCreate.Customer`, `CallCreate.Customers`, `ChatCreate.Customer` and `ChatCreate.Customers`. The same change changed the `JSON200` and `GetJSON200` types of `GetV1CallResponse`, `GetV1CallByCallIdResponse`, `PostV1CallResponse`, `GetV1ChatResponse`, `GetV1ChatByIdResponse` and `PostV1ChatResponse`. Composite literals of these struct types must be updated. Code that sets fields by name still compiles.
- Added customer profile endpoints: `GetV1Customer`, `GetV1CustomerByCustomerProfileId`, `DeleteV1CustomerByCustomerProfileId`, `GetV1CustomerByCustomerProfileIdConversations`, `PutV1CustomerByCustomerProfileIdNotes`, `PutV1CustomerByCustomerProfileIdAttributesByKey`, `DeleteV1CustomerByCustomerProfileIdAttributesByKey` and `PostV1CustomerByCustomerProfileIdAttributesByKeyUnlock`. Each has a `WithResponse` variant, a request builder, a response parser and a response type. The ones that send a body also have `WithBody` variants. `GetV1CustomerParams` and `GetV1CustomerByCustomerProfileIdConversationsParams` hold the query filters, including `GetV1CustomerParamsFieldOperator`.
- Added customer field endpoints: `GetV1CustomerFields`, `PostV1CustomerFields`, `PatchV1CustomerFieldsByKey` and `DeleteV1CustomerFieldsByKey`, with `PostV1CustomerFieldsJSONBody` and `PatchV1CustomerFieldsByKeyJSONBody`. Value type enums cover `TEXT`, `NUMBER`, `BOOLEAN`, `DATE`, `EMAIL`, `CURRENCY` and `PHONE_NUMBER`.
- Added `PostV1AgentByAgentIdWebSessionTokens`, with `WithBody` and `WithResponse` variants, and the types `CreateWebSessionTokenInput` and `WebSessionToken`. Both have a `Modality` enum with `Call` and `Chat` values.
- Added the cost source constants `HOSTED_AGENT_LLM`, `HOSTED_AGENT_STT`, `HOSTED_AGENT_TELEPHONY` and `HOSTED_AGENT_TTS` for `CallCostLineSource`, `CostBreakdownItemSource` and `UsageCostTypeSource`.
- `ClientInterface` and `ClientWithResponsesInterface` gained the matching methods. Code that implements these interfaces, such as test mocks, must add them.

## v0.11.1, 2026-11-07

- Added an optional `EndsCall` field (`*bool`) to `ConfigFlowStep` and `FlowStep0` through `FlowStep10`. Set it on the last step of a scripted path to end the call there instead of handing over to the improv flow.
- Added the `AgentConfigProviderCustom` constant (`"custom"`) to the `AgentConfigProvider` enum.
- Added `JSON409` and `GetJSON409` to `DeleteV1PersonaByPersonaIdResponse`, holding an `ErrorResponse`. `ParseDeleteV1PersonaByPersonaIdResponse` now fills it on an HTTP 409 response.

## v0.11.0, 2026-11-06

- Breaking: `CreateAgentEndpointInput.Value` and `AgentEndpointDetailResponse.Value` changed from `string` to `*string`. The `Value` field of the `AgentConfig.Endpoints` element changed from `string` to `*string` too. Callers must pass and read a pointer.
- Breaking: the `ImprovFlowConfig.HappyPath` struct and the `ImprovFlowConfig.EdgeCases` element type gained an `OpeningLine` field, so code that builds these anonymous structs by type must be updated.
- Added `OpeningLine` to `FlowHappyPathInput`, `FlowEdgeCaseInput`, `ImprovFlowVariant`, `ScriptedFlowVariant`, `UpdateFlowVariantInput` and `VoicemailFlowVariant`.
- Added `Client.DeleteV1SimulationPlanJobByJobId` and `ClientWithResponses.DeleteV1SimulationPlanJobByJobIdWithResponse`, with `NewDeleteV1SimulationPlanJobByJobIdRequest`, `ParseDeleteV1SimulationPlanJobByJobIdResponse` and the types `DeleteV1SimulationPlanJobByJobIdResponse` and `DeleteSimulationPlanJobResponse`.
- Added the public campaign credit endpoints `PostV1PublicCampaignCreditByCampaignKeyClaim` and `PostV1PublicCampaignCreditVerify`, each with a `WithBody` variant, a `WithResponse` variant, request builders, response parsers, JSON body types and an `Outcome` enum (`GRANTED`, `ALREADYCLAIMED`, `AWAITINGSIGNUP`, `CAMPAIGNEXHAUSTED`, `ORGANIZATIONALREADYCLAIMED`, `VERIFICATIONSENT`, `VERIFICATIONALREADYSENT`).
- Added the fields `Greeting`, `JobDescription`, `Llm`, `Provider`, `Stt`, `Tts` and `Voice` to `AgentConfig`, with the enums `AgentConfigProvider`, `AgentConfigLlmProvider`, `AgentConfigSttProvider` and `AgentConfigTtsProvider`.
- Added `SimulationPlanAgentEndpointConfig.Environment`.
- Added the methods above to `ClientInterface` and `ClientWithResponsesInterface`, so custom implementations of these interfaces must add them.

## v0.10.0, 2026-11-05

- Breaking: a new flow step variant was inserted, so the `FlowStep` union variants after it shifted. `FlowStep5.DtmfDigits` and `FlowStep5TypeCUSTOMERDTMF` are removed, as are `FlowStep6TypeAGENTDTMF`, `FlowStep7TypeVOICEMAIL`, `FlowStep8.HandoffPersonaId`, `FlowStep8TypeCUSTOMERHANDOFF`, `FlowStep9.LinkedCustomerFlowId`, `FlowStep9.LinkedCustomerFlowVariantId` and `FlowStep9TypeSCENARIOLINK`. Use the matching names on the next variant: `FlowStep6TypeCUSTOMERDTMF`, `FlowStep7.DtmfDigits`, `FlowStep7TypeAGENTDTMF`, `FlowStep8TypeVOICEMAIL`, `FlowStep9.HandoffPersonaId`, `FlowStep9TypeCUSTOMERHANDOFF` and `FlowStep10TypeSCENARIOLINK`.
- Added `FlowStep10` and `FlowStep10Type`, with `FlowStep.AsFlowStep10`, `FlowStep.FromFlowStep10` and `FlowStep.MergeFlowStep10`.
- Added the customer audio step: `FlowStep5TypeCUSTOMERAUDIO` and `ConfigFlowStepTypeCUSTOMERAUDIO`, with `AudioClip` fields on `FlowStep5` and `ConfigFlowStep`, and a `SilenceDurationSeconds` field on `FlowStep5`. The enums `FlowStep5AudioClip` and `ConfigFlowStepAudioClip` list the clips: `HOLD_BEEP`, six `HOLD_MUSIC_*` clips, `RINGBACK_UK` and `RINGBACK_US`.
- Added `FlowStep7.OffScriptPolicy`, with the enums `FlowStep7OffScriptPolicyReaction` (`REPEAT`, `RESPOND`, `SAY`, `STAY_SILENT`) and `FlowStep7OffScriptPolicyThen` (`ADAPT`, `HANGUP`, `HANGUP_INVALIDATE`, `MOVE_ON`).
- Added the simulation audio clip endpoint: `GetV1SimulationAudioClip` and `GetV1SimulationAudioClipWithResponse`, `NewGetV1SimulationAudioClipRequest`, `ParseGetV1SimulationAudioClipResponse`, `GetV1SimulationAudioClipResponse`, and the types `SimulationAudioClip`, `SimulationAudioClipCategory`, `SimulationAudioClipClip` and `GetSimulationAudioClipsResponse`.
- `ClientInterface` and `ClientWithResponsesInterface` gained `GetV1SimulationAudioClip` and `GetV1SimulationAudioClipWithResponse`. Code that implements these interfaces, such as test mocks, must add them.

## v0.9.0, 2026-11-05

- Development image package installation uses HTTPS and bounded retries for signed snapshot indexes and package downloads.
- Breaking: regenerated the current Roark specification, including calendar connection target operations. ToolHandler is now a union; use its generated As/From helpers and variant-specific enums instead of the removed ToolHandlerMethod and ToolHandlerType aliases.

## v0.8.1, 2026-11-03

- Added calendar connection endpoints: `GetV1CalendarConnection`, `GetV1CalendarConnectionByConnectionId`, `PostV1CalendarConnection`, `PatchV1CalendarConnectionByConnectionId`, `DeleteV1CalendarConnectionByConnectionId` and `PostV1CalendarConnectionByConnectionIdCheck`. Each has `WithBody` and `WithResponse` variants where the client has them, plus request builders and response types. `GetV1CalendarConnectionParams` holds the list filters, including `GetV1CalendarConnectionParamsProvider` (`CALCOM`, `CALENDLY`, `GOOGLE`).
- Added live report endpoints: `GetV1LiveReport`, `GetV1LiveReportByReportId`, `PostV1LiveReport`, `PatchV1LiveReportByReportId`, `DeleteV1LiveReportByReportId`, `PostV1LiveReportByReportIdGenerate`, `GetV1LiveReportByReportIdDocument` and `GetV1LiveReportByReportIdDocumentByDocumentId`, with their `WithBody` and `WithResponse` variants.
- Added the live report types `LiveReport`, `LiveReportInput`, `LiveReportDocument`, `LiveReportConfig`, `LiveReportFilterConfig` and `GenerateLiveReportInput`, with enums for cadence (`DAILY`, `WEEKLY`, `MONTHLY`), status, filter operators, filter types, target aggregation and chart display.
- `ConfigBundleResources0` and `ProjectConfig_Resources_Item` gained `FromLiveReportConfig` and `MergeLiveReportConfig`, and `ConfigBundleResources0` gained `AsLiveReportConfig`. Added `ConfigApplyChangeKindLiveReport` and `ConfigDiffChangeKindLiveReport`.
- Added tool endpoints: `GetV1Tool`, `GetV1ToolByToolId`, `PostV1Tool`, `PutV1ToolByToolId` and `DeleteV1ToolByToolId`, with their `WithBody` and `WithResponse` variants. New types include `ToolBody`, `ToolInput`, `ToolListResponse`, `ToolDeleteResponse` and `GetV1ToolParams` (with `GetV1ToolParamsIncludeBuiltIn`).
- Added the `DELETE` method value to `HttpRequestDefinitionCreateResponseMethodDELETE` and `HttpRequestDefinitionResponseMethodDELETE`.
- Added a `Required` field to `AppendToolInvocationsRequestToolInvocationsParameters0`, `CallCreateToolInvocationsParameters0` and `ChatCreateToolInvocationsParameters0`.
- `ClientInterface` and `ClientWithResponsesInterface` gained the matching methods. Code that implements these interfaces, such as test mocks, must add them.

## v0.8.0, 2026-11-01

- Breaking: the anonymous struct type of the `GetV1CallParams.Properties` map values gained an optional `Eq` field (`*string`), a case-insensitive exact match. Composite literals of this struct type must be updated. Code that sets `Exists` by field still compiles.
- Added an optional `AgentId` field (`*string`) to `GetV1CallParams`. `NewGetV1CallRequest` sends it as the `agentId` query parameter, so `GetV1Call` and `GetV1CallWithResponse` can filter calls by agent.
- Updated the doc comments of `GetV1Call` and `GetV1CallWithResponse`, on `Client`, `ClientWithResponses` and both interfaces. They describe the `agentId` filter, the `properties[agent_name][eq]` filter, and that `sortBy` and `sortDirection` apply together with them.

## v0.7.0, 2026-10-31

- Breaking: the anonymous struct type of `PostV1AgentBuildJSONBody.Tts` and `PostV1AgentBuildJSONRequestBody.Tts` gained an optional `Model` field (`*string`). Composite literals of this struct type must be updated. Code that sets `Provider` and `VoiceId` by field still compiles.
- Added optional `Llm` and `Stt` fields to `PostV1AgentBuildJSONBody` and `PostV1AgentBuildJSONRequestBody`, with the enum types `PostV1AgentBuildJSONBodyLlmProvider` (for example `PostV1AgentBuildJSONBodyLlmProviderANTHROPIC`) and `PostV1AgentBuildJSONBodySttProvider` (for example `PostV1AgentBuildJSONBodySttProviderDEEPGRAM`).
- Added `JSON403` and `GetJSON403` to `PostV1AgentBuildResponse`, holding an `ErrorResponse`.
- Added the `ThresholdMetricConfig` type for threshold metrics in config bundles and projects, with `ThresholdMetricConfig_Value` and the value types `ThresholdMetricConfigValue0`, `ThresholdMetricConfigValue1` and `ThresholdMetricConfigValue2`.
- Added the enums `ThresholdMetricConfigAggregationMode`, `ThresholdMetricConfigCalculationType`, `ThresholdMetricConfigKind`, `ThresholdMetricConfigOperator` and `ThresholdMetricConfigSourceParticipantRole`, with their constants and `Valid` methods.
- `ConfigBundleResources0` and `ProjectConfig_Resources_Item` gained `AsThresholdMetricConfig`, `FromThresholdMetricConfig` and `MergeThresholdMetricConfig`.

## v0.6.0, 2026-10-30

- Breaking: model settings moved from flat fields into per-sub-agent model configs. `UpdateAgentDraftInput.Settings` no longer has `LlmBackendModel`, `LlmMaxTokens`, `LlmModel`, `LlmProvider`, `LlmTemperature`, `LlmVoice`, `SttEndpointingMs`, `SttKeyterms`, `SttModel`, `SttProvider`, `SttSmartFormat` or `SttTurnDetection`. Each entry in `Settings.SubAgents` lost `TtsModel`, `TtsProvider`, `TtsSimilarityBoost`, `TtsSpeed`, `TtsStability` and `TtsVoiceId`, and gained a required `ModelConfigs` field of `[]UpdateAgentDraftInput_Settings_SubAgents_ModelConfigs_Item`.
- Each model config item is either `UpdateAgentDraftInputSettingsSubAgentsModelConfigs0` (type `CASCADE`, with LLM, STT and TTS settings) or `UpdateAgentDraftInputSettingsSubAgentsModelConfigs1` (type `SPEECH_TO_SPEECH`), with their provider, type and turn detection enums.
- Breaking: `AgentVersionResponse` no longer has the `Llm*` and `Stt*` fields (`LlmModel`, `LlmProvider`, `LlmTemperature`, `SttModel`, `SttProvider`, `SttTurnDetection` and the rest). `AgentVersionSubAgent` no longer has the `Tts*` fields. Read these values from the new `AgentVersionSubAgent.ModelConfigs` field.
- Removed the enum types `AgentVersionResponseLlmProvider`, `AgentVersionResponseSttProvider`, `AgentVersionResponseSttTurnDetection`, `AgentVersionSubAgentTtsProvider`, `UpdateAgentDraftInputSettingsLlmProvider`, `UpdateAgentDraftInputSettingsSttProvider`, `UpdateAgentDraftInputSettingsSttTurnDetection` and `UpdateAgentDraftInputSettingsSubAgentsTtsProvider`, with all their constants.
- Added the shared config types `AgentModelConfig`, `AgentCascadeModelConfig`, `AgentSpeechToSpeechModelConfig`, `AgentLlmConfig`, `AgentSttConfig`, `AgentTtsConfig` and `AgentSpeechToSpeechConfig`, with their provider, type and turn detection enums such as `AgentLlmConfigProvider` and `AgentTtsConfigProvider`.

## v0.5.0, 2026-10-29

- Breaking: the draft edit endpoint changed from PATCH to PUT. `PatchV1AgentByAgentIdDraft`, `PatchV1AgentByAgentIdDraftWithBody`, their `ClientWithResponses` variants `PatchV1AgentByAgentIdDraftWithResponse` and `PatchV1AgentByAgentIdDraftWithBodyWithResponse`, `PatchV1AgentByAgentIdDraftJSONRequestBody`, `PatchV1AgentByAgentIdDraftResponse`, `NewPatchV1AgentByAgentIdDraftRequest`, `NewPatchV1AgentByAgentIdDraftRequestWithBody` and `ParsePatchV1AgentByAgentIdDraftResponse` are removed. Use the new `PutV1AgentByAgentIdDraft` family: `PutV1AgentByAgentIdDraft`, `PutV1AgentByAgentIdDraftWithBody`, `PutV1AgentByAgentIdDraftWithResponse`, `PutV1AgentByAgentIdDraftWithBodyWithResponse`, `PutV1AgentByAgentIdDraftJSONRequestBody`, `PutV1AgentByAgentIdDraftResponse`, `NewPutV1AgentByAgentIdDraftRequest`, `NewPutV1AgentByAgentIdDraftRequestWithBody` and `ParsePutV1AgentByAgentIdDraftResponse`.
- Breaking: restoring an agent version is now a rollback. The `PostV1AgentByAgentIdVersionsByVersionIdRestore` methods, `RestoreAgentVersionInput`, the matching request builders, `ParsePostV1AgentByAgentIdVersionsByVersionIdRestoreResponse`, `PostV1AgentByAgentIdVersionsByVersionIdRestoreJSONRequestBody` and `PostV1AgentByAgentIdVersionsByVersionIdRestoreResponse` are removed. The replacements are `PostV1AgentByAgentIdVersionsByVersionIdRollback` and its `WithBody`, `WithResponse` and `WithBodyWithResponse` variants, `RollbackAgentVersionInput` (with an `expectedLiveVersionId` option that makes the API return 409 if another version went live), `PostV1AgentByAgentIdVersionsByVersionIdRollbackJSONRequestBody`, `PostV1AgentByAgentIdVersionsByVersionIdRollbackResponse`, the request builders and `ParsePostV1AgentByAgentIdVersionsByVersionIdRollbackResponse`.
- Breaking: `AgentVersionResponse.RestoredFromVersionId` is renamed to `RolledBackFromVersionId`, with the JSON name `rolledBackFromVersionId`.
- `ClientInterface` and `ClientWithResponsesInterface` dropped the Patch draft and Restore methods and gained the Put draft and Rollback methods. Custom implementations or mocks of these interfaces must be updated.
- Updated the doc comments of the draft methods: the draft is shared per agent, `PostV1AgentByAgentIdDraft` returns 409 when a draft is already open, and the draft edit accepts `expectedRevision` to fail with 409 on a concurrent edit.

## v0.4.0, 2026-10-28

- Added agent draft and version endpoints. New `Client` and `ClientWithResponses` methods: `GetV1AgentByAgentIdDraft`, `PostV1AgentByAgentIdDraft`, `PatchV1AgentByAgentIdDraft`, `DeleteV1AgentByAgentIdDraft`, `PostV1AgentByAgentIdDraftPublish`, `GetV1AgentByAgentIdVersions`, `GetV1AgentByAgentIdVersionsByVersionId` and `PostV1AgentByAgentIdVersionsByVersionIdRestore`, each with `WithBody` and `WithResponse` variants where the client has them.
- Added the request types `CreateAgentDraftInput`, `UpdateAgentDraftInput`, `PublishAgentDraftInput` and `RestoreAgentVersionInput`, and the response types `AgentVersionResponse`, `ListAgentVersionsResponse`, `AgentVersionHandoff`, `AgentVersionIssue`, `AgentVersionSubAgent` and `AgentVersionTool`, with their enum types and constants. `GetV1AgentByAgentIdVersionsParams` holds the list query parameters.
- Added the same eight methods to `ClientInterface` and `ClientWithResponsesInterface`. Custom implementations or mocks of these interfaces must add them.
- Added `PhoneNumberAutoPickInput` with `PhoneNumberAutoPickInputCountry` and `PhoneNumberAutoPickInputNumberType`, `CreatePhoneNumberInputCountry`, and the `Country` and `NumberType` query parameters on `GetV1PhoneNumberAvailableParams`.
- Changed `CreatePhoneNumberInput.E164` from `string` to `*string`. Callers that set it must pass a pointer.
- Changed `PostV1AgentBuildJSONBody.Tts` and `PostV1AgentBuildJSONRequestBody.Tts` so `Provider` is the new `PostV1AgentBuildJSONBodyTtsProvider` enum instead of `string`. Callers that assign a plain string variable must convert it.
- Added an optional `AgentVersionId` field to each agent in the call responses `GetV1CallResponse.JSON200`, `GetV1CallByCallIdResponse.JSON200` and `PostV1CallResponse.JSON200`.

## v0.3.3, 2026-10-28

- Updated Semgrep in the development image to 1.182.1 and refreshed its locked dependencies. certifi 2026.10.23 drops the emSign root CAs whose intermediate keys were compromised (GHSA-6q48-6c7w-9gw2).
- Dependabot no longer opens pull requests for `mcp` or the OpenTelemetry packages in `requirements-semgrep.txt`. Semgrep pins their versions itself, so bumping one of them on its own cannot install.
- Updated kin-openapi, which the code generator uses, from 0.142.0 to 0.149.0. The newer version fixes several panics on malformed specs reported in GitHub security advisories.
- The security scan merges its two gitleaks runs into one SARIF run. GitHub code scanning rejects a report with two runs from the same tool, so no scan results had been uploaded.

## v0.3.2, 2026-10-27

- Added the `ApiCheckMetricConfig` type for HTTP request metrics in config bundles and projects, with `ApiCheckMetricConfigCalculationType` (`ApiCheckMetricConfigCalculationTypeHTTPREQUEST`) and `ApiCheckMetricConfigKind` (`ApiCheckMetricConfigKindMetric`). Both enums have `Valid` methods.
- Added the `ApiCheckRequestConfig` type with `Url`, `Method`, `Headers` and `Body`, and `ApiCheckRequestConfigMethod` with `ApiCheckRequestConfigMethodGET` and `ApiCheckRequestConfigMethodPOST`.
- `ConfigBundleResources0` and `ProjectConfig_Resources_Item` gained `AsApiCheckMetricConfig`, `FromApiCheckMetricConfig` and `MergeApiCheckMetricConfig`.
- Added an optional `CalculationType` field (`*MetricConfigCalculationType`) to `MetricConfig`, with the value `MetricConfigCalculationTypeLLMJUDGE`.
- Added an optional `Tts` field to `PostV1AgentBuildJSONBody` and `PostV1AgentBuildJSONRequestBody`, holding the text-to-speech `Provider` and `VoiceId`. The `Voice` field comment now describes a display name.

## v0.3.1, 2026-10-27

- The development image is based on Debian (`golang:1.26.10-trixie`) instead of Alpine. Alpine keeps only the latest build of each package, so the exact pins broke the image build whenever a package was updated. System packages now come from the snapshot.debian.org date the base image was built from, which keeps them fixed for a given base image digest. jq 1.8.2, shellcheck 0.11.0 and shfmt 3.13.1 keep their versions, and Semgrep runs in its own virtual environment.

## v0.3.0, 2026-10-26

- Breaking: `SimulationGroupNotifyConfig` is replaced by `SimulationNotifyConfig`, and the `Notify` field changed to `*SimulationNotifyConfig` on `SimulationGroupConfig`. The email types are renamed the same way: `SimulationNotifyConfig_Email`, `SimulationNotifyConfigEmail0` and `SimulationNotifyConfigEmail1`, with the matching `As`, `From` and `Merge` methods. Code that names the old types or methods must change to the new names.
- Added `Notify` (`*SimulationNotifyConfig`) to `SimulationPlanConfig` and `QaSimulationPlanConfig`.
- Added `Notifications` to `CreateRunPlanFromConfig`, `CreateRunPlanFromTemplate`, `UpdateRunPlanInput` and `RunPlanResponse`, using the new `SimulationPlanNotificationsInput` type.
- Added phone number endpoints: `GetV1PhoneNumber`, `PostV1PhoneNumber`, `PutV1PhoneNumberByPhoneNumberId`, `DeleteV1PhoneNumberByPhoneNumberId`, `GetV1PhoneNumberAllowance` and `GetV1PhoneNumberAvailable`. Each has `Client` methods, `WithBody` variants where the request has a body, `WithResponse` methods, request builders and `Parse...Response` functions. New types include `CreatePhoneNumberInput`, `UpdatePhoneNumberInput`, `PhoneNumberResponse`, `PhoneNumberAllowanceResponse`, `AvailablePhoneNumberResponse` and `ReleasePhoneNumberResponse`.
- Added the `PHONE_NUMBER` source value: `CallCostLineSourcePHONENUMBER`, `CostBreakdownItemSourcePHONENUMBER` and `UsageCostTypeSourcePHONENUMBER`.
- Added HTTP request metrics: `HttpRequestMetricInput`, `HttpRequestMetricResponse`, `HttpRequestMetricConfig`, `HttpRequestMetricDetails`, `HttpRequestMetricPayload` and `HttpRequestMetricVerdict`, with their enums. `CreateMetricDefinitionInput`, `CreateMetricDefinitionResponse`, `MetricDefinitionResponse` and `UpdateMetricDefinitionResponse` have `As`, `From` and `Merge` methods for them, and `UpdateMetricDefinitionInput` has an `HttpRequest` field.
- Added the `HttpRequestMetricCheck` and `HttpRequestMetricCheckWithBody` webhook methods on `WebhookInitiator`, with `NewHttpRequestMetricCheckWebhookRequest` and `HttpRequestMetricCheckJSONRequestBody`.
- Added `RunSimulationFromConfigKey` as an option of `RunSimulationInput`, with `AsRunSimulationFromConfigKey`, `FromRunSimulationFromConfigKey` and `MergeRunSimulationFromConfigKey`.
- `ClientInterface`, `ClientWithResponsesInterface` and `WebhookInitiatorInterface` gained the matching methods. Code that implements these interfaces, such as test mocks, must add them.

## v0.2.2, 2026-10-24

- Added the `ToolHandler` type, which describes an HTTP handler for a tool, with `Type` (`ToolHandlerType`, only `ToolHandlerTypeHttp`), `Url` and an optional `Method` (`ToolHandlerMethod`).
- Added `ToolHandlerMethod` with the values `ToolHandlerMethodGET`, `ToolHandlerMethodPOST`, `ToolHandlerMethodPUT`, `ToolHandlerMethodPATCH` and `ToolHandlerMethodDELETE`. `ToolHandlerMethod` and `ToolHandlerType` have `Valid` methods.
- `ToolConfig` has a new optional `Handler` field of type `*ToolHandler`.

## v0.2.1, 2026-10-23

- Documentation only. The doc comments of `DeleteV1OrgProjectByProjectId` and `DeleteV1OrgProjectByProjectIdWithResponse`, on `Client`, `ClientWithResponses` and both interfaces, now say that deleting a project also pauses its active schedules, and that the API returns 409 when the project is the last one in the organization, has an active agent connection, or has a simulation running.

## v0.2.0, 2026-10-22

- Breaking: the filter `Value` field is now optional and a pointer. It changed to `*AnalyticsQuery_Filters_Value` and similar `*..._Value` types in the `Filters` and `ComparisonGroups` fields of `AnalyticsQuery`, `Dashboard`, `DashboardInput`, `DashboardWidget`, `DashboardWidgetInput` and `UpdateDashboardInput`, with the JSON tag `value,omitempty`. `DashboardFilterConfig.Value` is now `*DashboardFilterConfig_Value`. Code that sets or reads these values must take addresses and check for nil.
- Breaking: the anonymous struct types of `Measures` in `AnalyticsQuery`, `DashboardWidget` and `DashboardWidgetInput`, and of `Widgets` in `Dashboard`, `DashboardInput` and `UpdateDashboardInput`, changed because they embed the filter and measure types above. Composite literals of these types must be updated.
- Added call deletion: `DeleteV1CallByCallId`, `PostV1CallBatchDelete` and `PostV1CallBatchDeleteWithBody`, with `WithResponse` methods, request builders, `ParseDeleteV1CallByCallIdResponse`, `ParsePostV1CallBatchDeleteResponse`, `PostV1CallBatchDeleteJSONBody` and `PostV1CallBatchDeleteJSONRequestBody`.
- Added `PostV1MetricCollectionJobsByJobIdCancel` with its `WithResponse` method, request builder and `ParsePostV1MetricCollectionJobsByJobIdCancelResponse`.
- `GetV1CallParams` has a new `Properties` query field, and `GetV1CallResponse` has `JSON400`.
- Added the filter operators `ISSET` and `ISNOTSET` to every filter, measure and pass operator enum, for example `AnalyticsQueryFiltersOperatorISSET`, `DashboardFilterConfigOperatorISNOTSET` and `AnalyticsSchemaOperatorsISSET`.
- `ClientInterface` and `ClientWithResponsesInterface` gained the matching methods. Code that implements these interfaces, such as test mocks, must add them.

## v0.1.2, 2026-10-21

- Added dashboard endpoints: `GetV1Dashboard`, `PostV1Dashboard`, `GetV1DashboardByDashboardId`, `PutV1DashboardByDashboardId`, `DeleteV1DashboardByDashboardId` and `GetV1DashboardByDashboardIdData`.
- Added widget endpoints: `PostV1DashboardByDashboardIdWidget`, `PutV1DashboardByDashboardIdWidgetByWidgetId`, `DeleteV1DashboardByDashboardIdWidgetByWidgetId` and `GetV1DashboardByDashboardIdWidgetByWidgetIdData`.
- Added analytics endpoints: `PostV1AnalyticsQuery` and `GetV1AnalyticsSchema`.
- Added cost endpoints: `GetV1CallByCallIdCost` and `GetV1SimulationPlanJobByJobIdCost`.
- Each new operation has `Client` methods, `WithBody` variants where the request has a body, and `WithResponse` methods on `ClientWithResponses`, plus new request and response types and enums such as `AnalyticsQueryComparisonGroupsColor`.
- `ClientInterface` and `ClientWithResponsesInterface` gained the matching methods. Code that implements these interfaces, such as test mocks, must add them.
- The Go toolchain and the `go` line in `go.mod` moved from 1.26.9 to 1.26.10, which fixes GO-2026-6809 in `crypto/x509`. The development image and the setup guide use the same version.

## v0.1.1, 2026-10-17

- Documentation only. The agent skill explains how to look up every endpoint, parameter and model with `go doc` or on pkg.go.dev, and declares its license.
- The skill no longer lists the API credentials under OpenClaw's `requires.env`, which kept OpenClaw from loading it until they were set. It requires only `go`; the credentials are still documented as what your program reads.
- The README points to the full API reference, and the examples in the README and the skill were checked against the current code.

## v0.1.0, 2026-10-17

- Added `roark`, a REST client generated with oapi-codegen from the Roark Analytics API specification, version 1.0.0, OpenAPI 3.1.0, published at https://api.roark.ai/doc. It covers all 107 paths and 160 operations for voice AI testing and monitoring.
- Number fields are `float64` instead of oapi-codegen's default `float32`.
- `make generate` downloads the current spec, downconverts its OpenAPI 3.1 schema features and regenerates the client. The spec is not committed.
- Added local HTTP tests, development and security tooling, CI workflows and the `go-roark` agent skill.
