# Breaking Changes Report: `chiragjn-nullable-optional` vs `main`

| | |
|---|---|
| **Branch** | `chiragjn-nullable-optional` |
| **Base** | `main` |
| **Commits** | `2619285`, `681ee5f`, `9e3ad50`, `edc6e38` (SDK regeneration) |
| **Diff size** | ~293 files, +9414 / −1995 |
| **Last updated for** | `edc6e38` |
| **Scope** | Public SDK only (`client.*`, package exports, `types/`). `client.internal.*` ignored. |
| **Note** | This SDK has no `client.v1` prefix; public methods are `client.<resource>.<method>`. |

**Verdict:** No public methods were removed and no method arguments were deleted. Breaking impact is concentrated in **renamed/removed exported types**, **enum member removals**, **model shape changes** (especially gateway logging and agent MCP/skill types), and **narrowed list-filter parameter types** (bare scalars no longer accepted).

### Update from `edc6e38` (vs previous report)

| Change | vs `main` impact |
|--------|------------------|
| Budget `*Dto` type renames (`BudgetUsageResponseDto` → `BudgetUsageResponse`, etc.) | **None for main upgraders** — `client.gateway_budgets` is new on this branch; only breaks code written against intermediate branch commits |
| `CreateOrUpdateBudgetDtoManifest` → `CreateOrUpdateBudgetRequestManifest` | Same — new API only |
| `PySparkTaskConfig.image`: `TaskPySparkBuild` → `PySparkTaskConfigImage` (`Union[TaskPySparkBuild, TaskSparkImage]`) | **Soft** — existing `TaskPySparkBuild` values remain valid; annotations expecting exactly `TaskPySparkBuild` need updating |
| `CiscoAiDefenseGuardrailConfig` added to guardrail union | Additive (non-breaking) |

---

## Severity legend

| Level | Meaning |
|-------|---------|
| **Hard** | Import fails, attribute missing, constructor/validation fails, or enum member gone |
| **Soft** | Type rename / annotation narrowing — often still works at runtime with string/dict inputs, but breaks typed code and some call patterns |

---

## 1. Removed public exports / types (Hard)

These names are no longer exported from `truefoundry_sdk` (and their modules were deleted or replaced).

| Removed symbol | Replacement / notes |
|----------------|---------------------|
| `ResourceType` | `UpdateUserRolesRequestResourceType` (used by `client.users.update_roles`). Members are a **superset** of the old enum (added `AGENT_CHANNEL`, `GATEWAY_APPROVAL_REQUEST`, `GATEWAY_POLICY`). |
| `BuildStatus` | `DeploymentBuildStatus` (same members: `STARTED`, `SUCCEEDED`, `FAILED`) |
| `IChangeOperation` | `IChangeType` (same members: `REMOVE`, `ADD`, `UPDATE`) |
| `GatewayLoggingRule` | Removed with logging-config redesign (see §3) |
| `GatewayLoggingWhen` | Replaced conceptually by `LoggingWhen` (different shape) |
| `AgentsListRequestType` | `ListAgentsRequestType` |
| `ApplicationsListRequestDeviceTypeFilter` | `ListApplicationsRequestDeviceTypeFilter` |
| `ApplicationsListRequestLifecycleStage` | `ListApplicationsRequestLifecycleStage` |
| `ApplicationsCancelDeploymentResponse` | `CancelDeploymentApplicationsResponse` |

Deleted type modules:

- `src/truefoundry_sdk/types/build_status.py`
- `src/truefoundry_sdk/types/gateway_logging_rule.py`
- `src/truefoundry_sdk/types/gateway_logging_when.py`
- `src/truefoundry_sdk/types/i_change_operation.py`
- `src/truefoundry_sdk/types/resource_type.py`

---

## 2. Enum member removals (Hard)

| Enum | Removed member | Value |
|------|----------------|-------|
| `SubjectType` | `EXTERNAL_IDENTITY` | `"external-identity"` |
| `RoleBindingSubjectType` | `EXTERNAL_IDENTITY` | `"external-identity"` |

Impact:

- `SubjectType.EXTERNAL_IDENTITY` / `RoleBindingSubjectType.EXTERNAL_IDENTITY` attribute access fails.
- `.visit(...)` callbacks that previously required `external_identity=` will fail (parameter removed from `visit` signature).
- `Subject.subject_type` now types as `SubjectSubjectType` (new export). Relative to old `SubjectType`, that type also lacks `EXTERNAL_IDENTITY`.

No other enum member removals were found across the public type tree. (`VertexRegion` only adds members.)

---

## 3. Model / type shape breaking changes (Hard)

### 3.1 `GatewayLoggingConfig` — redesigned

| | Before | After |
|---|--------|-------|
| Required payload | `rules: List[GatewayLoggingRule]` | `name: str`, `log: bool` |
| Conditions | Per-rule `GatewayLoggingWhen` (`subjects: Optional[List[str]]`) | Top-level `when: Optional[LoggingWhen]` (`subjects`/`models` as `InNotIn`, plus `metadata`) |
| Removed | `rules`, `GatewayLoggingRule`, `GatewayLoggingWhen` | — |
| Added | — | `name`, `log`, `when`, `redact_with` |

Any code constructing or reading `GatewayLoggingConfig.rules` breaks.

### 3.2 `BudgetV2Alert.notify_breaching_user` removed

Field `notify_breaching_user: Optional[bool]` removed from `BudgetV2Alert`. Keyword/`getattr` usage breaks; leftover JSON may still parse if `extra="allow"`, but the attribute is gone from the model.

### 3.3 `TrueFoundryAgentUserMessage` discriminator change

| Before | After |
|--------|-------|
| `role: Literal["user"]` (default `"user"`) | **removed** |
| — | `type: Literal["user.message"]` (default `"user.message"`) |

Code that sets/reads `.role` breaks. `.type` is the new discriminator.

### 3.4 `TrueFoundryAgentMcpServer` — class → discriminated union

**Before:** single model with `name`, `preload`, tool lists (no `type` / `url`).

**After:**

```python
TrueFoundryAgentMcpServer = Union[
    TrueFoundryAgentMcpServerRegistry,  # type="truefoundry-mcp-registry", name=...
    TrueFoundryAgentMcpServerInline,    # type="inline", name=..., url=...
]
```

Old instances without a `type` discriminator (and without `url` for inline) are no longer valid as the previous flat class.

### 3.5 `TrueFoundryAgentSkill` — class → discriminated union

**Before:** model with `fqn`, `preload`.

**After:**

```python
TrueFoundryAgentSkill = Union[
    TrueFoundryAgentTrueFoundrySkill,  # type="truefoundry-skills-registry", fqn=..., preload=...
    TrueFoundryAgentGitSourceSkill,    # type="git", url=..., name=..., ref=..., path=?
]
```

Constructing the old flat `{fqn, preload}` object as `TrueFoundryAgentSkill(...)` no longer works; use `TrueFoundryAgentTrueFoundrySkill` (or include `type`).

### 3.6 `IdentityProviderBackedIdentity.type` literal changed

| Before | After |
|--------|-------|
| `"idp-backed"` | `"identity-provider-backed"` |

Breaks discriminator checks / serialized payloads that hard-code the old literal.

### 3.7 `TrueFoundryApplyResponse.data` type changed

| Before | After |
|--------|-------|
| `Optional[Dict[str, Any]]` | `Optional[TrueFoundryApplyResponseData]` (union of entity models) |

Dict-style access patterns (`response.data["id"]`, etc.) may break depending on runtime object type.

### 3.8 Field type renames (import / annotation breaks)

| Type.field | Before | After |
|------------|--------|-------|
| `DeploymentBuild.status` | `Optional[BuildStatus]` | `Optional[DeploymentBuildStatus]` |
| `IChange.type` | `IChangeOperation` | `IChangeType` |
| `GcpGkeIntegration.location` | `GcpRegion` | `GcpGkeIntegrationLocation` (superset; all old `GcpRegion` values remain) |
| `Subject.subject_type` | `SubjectType` | `SubjectSubjectType` |
| `PySparkTaskConfig.image` | `TaskPySparkBuild` | `PySparkTaskConfigImage` = `Union[TaskPySparkBuild, TaskSparkImage]` (widening; `TaskPySparkBuild` still accepted) |

---

## 4. Client method breaking / soft-breaking changes

### 4.1 No removed methods; no removed arguments

Public method inventory: **142 → 150**. Added (non-breaking):

- `client.agents.get_token`
- `client.gateway_budgets.*` (`create_or_update`, `delete`, `get`, `get_leaderboard`, `get_my_usage`, `list`, `simulate`)

Current public type names for the new gateway budgets API (after `edc6e38`):

| Method | Parameter / return | Type |
|--------|-------------------|------|
| `client.gateway_budgets.create_or_update` | `manifest` | `CreateOrUpdateBudgetRequestManifest` |
| `client.gateway_budgets.get_leaderboard` / `get_my_usage` / `simulate` | return | `BudgetUsageResponse` |

### 4.2 Scalar→sequence narrowing (Soft → Hard for some call sites)

These parameters no longer accept a bare scalar; pass a sequence/list.

`Optional[Union[T, Sequence[T]]]` → `Optional[Sequence[T]]`

| Method | Parameter(s) |
|--------|----------------|
| `client.agents.list` | `attributes` |
| `client.artifact_versions.list` | `run_ids`, `run_steps` |
| `client.clusters.get_addons` | `attributes` |
| `client.clusters.list` | `attributes` |
| `client.events.get` | `pod_names` |
| `client.jobs.list_runs` | `triggered_by`, `version_numbers` |
| `client.logs.get` | `pod_names` |
| `client.ml_repos.list` | `attributes` |
| `client.model_versions.list` | `run_ids`, `run_steps` |
| `client.secret_groups.list` | `attributes` |
| `client.teams.list` | `attributes` |
| `client.virtual_accounts.list` | `owned_by_teams` |
| `client.workspaces.list` | `attributes` |

Example break: `client.agents.list(attributes="id")` → use `attributes=["id"]`.

### 4.3 Request/response type renames on methods (Hard for typed imports)

| Method | Parameter / return | Before | After |
|--------|-------------------|--------|-------|
| `client.agents.list` | `type` | `AgentsListRequestType` | `ListAgentsRequestType` |
| `client.applications.list` | `device_type_filter` | `ApplicationsListRequestDeviceTypeFilter` | `ListApplicationsRequestDeviceTypeFilter` |
| `client.applications.list` | `lifecycle_stage` | `ApplicationsListRequestLifecycleStage` | `ListApplicationsRequestLifecycleStage` |
| `client.users.update_roles` | `resource_type` | `ResourceType` | `UpdateUserRolesRequestResourceType` |
| `client.applications.cancel_deployment` | return | `ApplicationsCancelDeploymentResponse` | `CancelDeploymentApplicationsResponse` |

---

## 5. Non-breaking / additive type changes (for context)

Not breaking by themselves, but useful for migration awareness:

- Several fields became optional: `AgentIdentityManifest.owned_by`, `McpServerOAuth2.jwt_source`, `McpServerOAuth2.token_url`, `TeamBudgetConfig.when`, `TenantBudgetConfig.when`.
- Union widenings: `AgentChannelManifest` added to apply/delete manifest unions; `NomaSecurityGuardrailConfig` and `CiscoAiDefenseGuardrailConfig` added to guardrail integrations; `ComplexityBasedLoadBalancing` added to header routing; `TaskSparkImage` added as alternate `PySparkTaskConfig.image`; `GatewayLoggingConfig` reordered inside `GatewayConfig` union (still present).
- Many new exports (gateway budgets, agent channels, MCP variants, etc.).

### 5.1 Intermediate-branch-only renames (`edc6e38`)

These symbols never existed on `main`. They only break consumers of earlier commits on this branch:

| Previous branch name | Current name |
|----------------------|--------------|
| `BudgetEntityUsageDto` | `BudgetEntityUsage` |
| `BudgetUsageEntryDto` | `BudgetUsageEntry` |
| `BudgetUsageEntryDtoMode` | `BudgetUsageEntryMode` |
| `BudgetUsageEntryDtoType` | `BudgetUsageEntryType` |
| `BudgetUsageResponseDto` | `BudgetUsageResponse` |
| `PeriodUsageDto` | `PeriodUsage` |
| `CreateOrUpdateBudgetDtoManifest` | `CreateOrUpdateBudgetRequestManifest` |

---

## 6. Migration checklist (highest impact first)

1. **Replace imports** for renamed/removed types in §1 (`ResourceType`, `BuildStatus`, `IChangeOperation`, list-request enums, cancel-deployment response).
2. **Stop using** `SubjectType.EXTERNAL_IDENTITY` / `RoleBindingSubjectType.EXTERNAL_IDENTITY`; update any `.visit(external_identity=...)` call sites.
3. **Rewrite** `GatewayLoggingConfig` construction/consumption for the new `name` / `log` / `when` / `redact_with` model; drop `rules` / `GatewayLoggingRule`.
4. **Update agent manifests:**
   - MCP servers → `TrueFoundryAgentMcpServerRegistry` or `TrueFoundryAgentMcpServerInline` with `type`.
   - Skills → `TrueFoundryAgentTrueFoundrySkill` or `TrueFoundryAgentGitSourceSkill` with `type`.
   - User messages → `type="user.message"` instead of `role="user"`.
5. **Fix list filters** that passed a bare `str`/`float` — wrap in a list/sequence (§4.2).
6. **Update** `IdentityProviderBackedIdentity` discriminator to `"identity-provider-backed"`.
7. **Remove** uses of `BudgetV2Alert.notify_breaching_user`.
8. **Revisit** `client.apply` response handling if code treated `data` as `dict`.
9. **Optional:** if typing `PySparkTaskConfig.image`, use `PySparkTaskConfigImage` (still pass `TaskPySparkBuild` at runtime).

---

## 7. Analysis method / coverage

| Check | How |
|-------|-----|
| Method add/remove/params | Parsed `reference.md` (main vs HEAD); verified with AST on `**/client.py` (excl. `internal`) |
| Public export add/remove | Diffed `src/truefoundry_sdk/__init__.py` exports |
| Type field / enum / alias diffs | AST compare of shared type modules under `types/` and resource `types/` |
| Removed type modules | `git ls-tree` diff of `src/truefoundry_sdk/types/` |
| Latest commit refresh | `git diff HEAD~1` / export diff for `edc6e38` |

---

## Progress checklist

- [x] Method inventory from `reference.md`
- [x] Method parameter / return-type diffs (docs + client AST)
- [x] Type field removals / type changes
- [x] Enum member removals
- [x] Removed public exports / types
- [x] Final summary
- [x] Refreshed for `edc6e38`
