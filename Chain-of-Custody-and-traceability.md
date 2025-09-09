<details>
<summary>**VII. CHAIN OF CUSTODY & TRACEABILITY METADATA TAGS (FOR ALL ARTIFACTS)**</summary>
To ensure absolute traceability and irrefutability of data lineage for all system artifacts (VDS entries, agent outputs, code modules,  
configuration files, reports), the following metadata MUST be generated, stored, and propagated where applicable. This is foundational  
for debugging, security audits, AI learning from provenance, and regulatory compliance.  

<details>
<summary>**CORE ARTIFACT IDENTIFIERS & HASHES**</summary>

| Field                          | Type    | Description                                                                 |
|--------------------------------|---------|-----------------------------------------------------------------------------|
| `_fingerprint`                 | str     | (For Data/VDS Entries) Primary content-based hash (e.g., SHA256 of core data fields). Immutable. |
| `_entry_id`                    | str     | (For Data/VDS Entries) Unique persistent identifier for this VDS entry instance (e.g., UUIDv4). |
| `_version_id`                  | str     | (For Data/VDS Entries) Version identifier for this iteration of the entry (e.g., timestamp or hash of mutable fields). |
| `_module_hash`                 | str     | (For Code Modules) SHA256 hash of the `.py` file content at the time of last load/execution. |
| `_config_snapshot_hash`        | str     | (For System Operations) SHA256 hash of the `SYSTEM_CONFIG` JSON dump active during this operation. |

</details>

<details>
<summary>**PROVENANCE & LINEAGE**</summary>

| Field                          | Type          | Description                                                                 |
|--------------------------------|---------------|-----------------------------------------------------------------------------|
| `_origin_fingerprints`         | List[str]     | List of `_fingerprint`s of parent VDS entries or data sources from which this artifact was derived. |
| `_origin_prompt_id`            | Optional[str] | Identifier of the initial human or system prompt that triggered this processing chain. |
| `_creating_agent_id`           | str           | Canonical ID of the agent/service that generated this artifact (e.g., "agent_05_contextualizer"). |
| `_creating_agent_version`      | str           | Version of the `_creating_agent_id` used. |
| `_creating_agent_code_hash`    | str           | `_module_hash` of the `_creating_agent_id` at time of creation. |
| `_processing_pipeline_id`      | Optional[str] | ID of the specific Council Chain or TAVERN Guildmaster pipeline instance. |
| `_pipeline_stage_number`       | Optional[int] | Sequence number within the pipeline. |
| `_human_annotator_id`          | Optional[str] | If a human manually created or significantly annotated this artifact. |

</details>

<details>
<summary>**TEMPORAL & CONTEXTUAL METADATA**</summary>

| Field                          | Type          | Description                                                                 |
|--------------------------------|---------------|-----------------------------------------------------------------------------|
| `_timestamp_created_utc_iso`   | str           | ISO8601 UTC when the artifact was first generated. |
| `_timestamp_last_modified_utc_iso` | str       | ISO8601 UTC of the last modification. |
| `_session_id`                  | Optional[str] | ID of the user session or system run during which this was created/processed. |
| `_domain_primary`              | str           | Primary VDS domain this artifact belongs to or is relevant for. |
| `_tags_lineage`                | List[str]     | Semantic tags inherited or accrued through the processing chain. |

</details>

<details>
<summary>**SECURITY & VERIFICATION (WHERE APPLICABLE)**</summary>

| Field                          | Type              | Description                                                                 |
|--------------------------------|-------------------|-----------------------------------------------------------------------------|
| `_signature_creating_agent`    | Optional[str]     | Cryptographic signature if agent signing is implemented. |
| `_validation_trail`            | List[Dict]        | Log of validation steps passed/failed (validator_id, timestamp, status, details). |
| `_tamper_check_hash_previous`  | Optional[str]     | Hash of the previous version of this artifact if versioned immutably. |

**Implementation Note:** These fields are ideally part of the Pydantic schemas for VDS entries (`VDPacketDataSchema` base) and  
should be automatically populated by DDMs, agents (via `enforce_agent_metadata`), and the Runner. Report metadata (Section VI)  
should include relevant CoC tags like `_report_id`, `_generated_by`.  
</details>
</details>

<details>
<summary>**VIII. AI CONFIDENCE & SELF-RATING METRICS — TRANSPARENT UNCERTAINTY REPORTING**</summary>
To foster trust and enable meta-learning, all AI components generating substantive outputs (e.g., analyses, summaries, classifications,  
decisions, reports) MUST provide self-assessed confidence scores and relevant diagnostic metrics. This applies to LLM outputs, agent  
processing results, and system-level assessments.  

<details>
<summary>**CORE CONFIDENCE & QUALITY METRICS (PER OUTPUT ARTIFACT/REPORT SECTION)**</summary>

| Field                          | Type          | Description                                                                 |
|--------------------------------|---------------|-----------------------------------------------------------------------------|
| `_confidence_score`            | float         | (0.00 – 1.00) Overall confidence of the AI in the correctness, completeness, and utility of the output. For LLM outputs, this may be derived from model's logprobs if available, or a post-hoc assessment. |
| `_certainty_level`             | str           | (Controlled Vocabulary: "very_high" (0.95-1.0), "high" (0.85-0.94), "medium" (0.65-0.84), "low" (0.40-0.64), "very_low" (0.0-0.39), "speculative", "unverified_claim"). Mapped from score. |
| `_evidence_strength`           | str           | (Controlled Vocabulary: "direct_empirical", "multi_source_corroborated", "single_source_inferred", "llm_generated_statistical", "no_direct_evidence", "human_asserted"). |
| `_accuracy_self_assessment`    | float         | (0.00 – 1.00) AI's estimate of factual accuracy for factual claims. |
| `_completeness_self_assessment`| float         | (0.00 – 1.00) AI's estimate of how comprehensively the query/task was addressed. |
| `_potential_biases_identified` | List[str]     | List of potential cognitive or data biases the AI suspects MIGHT have influenced the output. (e.g., "confirmation_bias_possible", "training_data_skew_topic_X"). Default empty. |
| `_alternative_interpretations_considered` | Optional[List[str]] | Brief summary of alternative outputs/conclusions considered but discarded. |

</details>

<details>
<summary>**LLM-SPECIFIC OUTPUT METRICS (FROM LLM PROVIDERS, e.g., `LLMProviderUsageStats`)**</summary>
Where applicable, the following from the LLM call SHOULD be included or summarized:  

| Field                          | Type              | Description                                                                 |
|--------------------------------|-------------------|-----------------------------------------------------------------------------|
| `_llm_provider_name`           | str               | (e.g., "OpenAI", "GoogleGemini") |
| `_llm_model_invoked`           | str               | Specific model string used (e.g., "gpt-4o-mini", "gemini-1.5-pro"). |
| `_llm_prompt_token_count`      | int               |                                                                             |
| `_llm_completion_token_count`  | int               |                                                                             |
| `_llm_total_token_count`       | int               |                                                                             |
| `_llm_api_call_duration_ms`    | float             |                                                                             |
| `_llm_finish_reason`           | str               | (e.g., "stop", "length", "content_filter", "tool_calls"). |
| `_llm_safety_ratings`          | Optional[List[Dict]] | Standardized list of safety assessments from the LLM (e.g., [{"category": "HARM_CATEGORY_SEXUAL", "probability": "NEGLIGIBLE"}]). |
| `_llm_estimated_cost_usd`      | Optional[float]   | If pricing is known. |

</details>

<details>
<summary>**AGENT/SERVICE OPERATIONAL METRICS (For `_exec_metadata_AXX` or Service Logs)**</summary>

| Field                          | Type              | Description                                                                 |
|--------------------------------|-------------------|-----------------------------------------------------------------------------|
| `_total_runtime_ms`            | float             | Total execution time for the agent/service operation. |
| `_cache_hit`                   | Optional[bool]    | If the result was served from a cache. |
| `_retry_attempts`              | Optional[int]     | Number of retries for a specific operation (e.g., LLM call). |
| `_dependencies_queried`        | Optional[List[Dict]] | e.g., [{"service_id": "GMT", "query_type": "get_metadata", "success": true, "duration_ms": 25}]. |
| `_error_encountered`           | bool              | True if any significant error occurred during processing. |
| `_error_type_logged`           | Optional[str]     | Class name of primary error if `_error_encountered` is true. |

**Implementation:** This data should be collected by LLM Providers, Agent classes, and the Runner, and embedded in VDS logs, module SRSs  
(for self-assessment sections), and operational telemetry. The `_confidence_by_section` in report metadata (Section VI) is an aggregate.  
</details>
</details>

<details>
<summary>**IX. FAILURE ESCALATION, LOGGING & REJECTION PATHS — MANDATED ERROR HANDLING & RECOVERY**</summary>
This section dictates the minimum required error handling, logging, and escalation procedures for all AI components and reporting  
systems within the Citadel Ecosystem. The goal is to ensure failures are detected, contextualized, logged for audit, and trigger  
appropriate recovery or alert mechanisms.  

<details>
<summary>**GENERAL ERROR HANDLING PRINCIPLES**</summary>
1. **No Silent Failures:** All exceptions that disrupt a primary function MUST be caught and logged. Uncaught exceptions that crash a process  
   are critical flaws.  
2. **Contextual Logging:** Error logs MUST include: UTC timestamp, originating module/agent ID & version, function/method name,  
   relevant input identifiers (e.g., VDS fingerprint, session ID - redacted for PII), and a detailed traceback.  
3. **Structured Error Payloads:** When returning an error status programmatically (e.g., agent output payload, API response), use a  
   standardized error object/dictionary (see below).  
4. **Idempotent Retries:** For transient errors (network, temporary API limits), retries SHOULD be idempotent and use exponential backoff.  
   Non-retryable errors (bad input, auth failure) should fail fast.  
5. **Graceful Degradation:** If a non-critical sub-component fails, the main service SHOULD attempt to operate in a degraded mode if  
   possible, clearly logging the degradation and its impact.  
</details>

<details>
<summary>**STANDARDIZED ERROR REPORTING STRUCTURE (For Payloads & Logs)**</summary>
When an agent or service reports a failure in its output payload or a detailed log:  

```json
{
  "_error_flag": true,
  "_error_type": "str (e.g., 'LLMValidationError', 'DependencyFailure', 'DataCorruption', 'ConfigurationError')",
  "_error_code": "Optional[str] (e.g., 'CDS-AGENT05-003', 'OPENAI-401')",
  "_error_message_summary: str",
  "_error_details_technical: Optional[str] (e.g., Pydantic e.errors(), truncated traceback, API response snippet)",
  "_error_severity: str ('critical', 'high', 'medium', 'low', 'notice')",
  "_error_source_module: str (e.g., 'agent_05_contextualizer')",
  "_error_source_function: str (e.g., 'process_payload')",
  "_error_timestamp_utc_iso: str",
  "_is_retryable: bool",
  "_retry_attempts_made: Optional[int]",
  "_suggested_action_for_recovery: Optional[str] (e.g., 'Check LLM API Key', 'Verify input schema for fingerprint X')"
}
```
This structure MUST be used in agent payload fields like `error_AXX_details` or within the `_exec_metadata_AXX`.  
</details>

<details>
<summary>**FAILURE ESCALATION PATHS & REJECTION QUEUES**</summary>
1. **Agent LLM Output Failures (JSON Parsing / Pydantic Validation):**  
   - **Log:** Raw LLM output (truncated), specific parsing/validation error, prompt used.  
   - **Action:** Agent attempts retry (if configured) with augmented prompt asking LLM to fix format/schema.  
   - **Escalation:** After max retries, payload marked `_agent_success: false`, error details populated. Payload logged to agent's  
     `rejections.jsonl` and optionally to a "Rejection FAISS Index" for analysis.  

2. **Critical Service Dependency Failure (e.g., KeyManager, ModelSelector, Core DDM init):**  
   - **Log:** CRITICAL error with full traceback.  
   - **Action:** Calling component (e.g., Agent `__init__`, Runner, Hub `__init__`) sets its own `is_ready()` to `false` or equivalent.  
   - **Escalation:** Hub `is_ready()` fails -> API Kernel starts in degraded mode or fails -> System-wide alert / Sentinel Visor alert.  

3. **VDS Persistence Failure (DDM `process_vd_packet` fails):**  
   - **Log:** DDM logs detailed error (DB error, FAISS error, validation error).  
   - **Action:** `process_vd_packet` returns a failure status and error details.  
   - **Escalation:** Calling system (Runner, Agent direct call if any) logs the VDS persistence failure. Payload may be queued for retry  
     or sent to a "Dead Letter VDS Queue" for manual inspection.  

4. **OFFICIALRULESET.md Compliance Failure (AI_FORMAT_FAILURE):**  
   - **Log:** Specific rule violated (e.g., "Missing Section IV", "Invalid Progress Bar Format").  
   - **Action:** AI generating report attempts self-correction up to 2 times.  
   - **Escalation:** If still non-compliant, output raw data with an error wrapper to `/logs/_rejected_reports/`. Metadata `_docstyle_verified`  
     set to `false`. Alert to human reviewer or "Documentation Quality Sentinel."  

5. **Unhandled Runtime Exceptions in Agents/Services:**  
   - **Log:** CRITICAL error with full traceback by the top-level error handler of the process (e.g., Runner try-except around agent call).  
   - **Action:** Affected operation (e.g., processing for one VDS fingerprint) fails. Agent/service marks relevant payload/status as error.  
   - **Escalation:** Error summary sent to Sentinel Visor / central error aggregation system. High frequency may trigger system health alert.  

**Rejection VDS Domain/Queue:** A dedicated VDS domain (e.g., "system_rejection_event_log") SHOULD be used to log critical failure  
payloads or events that cannot be processed by standard pipelines, allowing for later analysis and reprocessing attempts.  
</details>
</details>