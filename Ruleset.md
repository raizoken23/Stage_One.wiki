## OFFICIALRULESET.md
---

╔════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╗
║                                                                                                                                            ║
║       📜🤖 **AI STRUCTURED REPORTING FRAMEWORK v1.0 — UNIVERSAL FORMAT FOR STRATEGIC & TECHNICAL INTELLIGENCE** 🤖📜                       ║
║                    *An Enforced Protocol for Clarity, Evidence-Based Assessment, and Operational Consistency*                             ║
║                                                                                                                                            ║
╠════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╣
║                                        🔍 OVERVIEW & MISSION OF THIS RULESET                                                               ║
╠════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╣
║                                                                                                                                            ║
║   This document defines a **universally enforceable standard** for how AI-generated and AI-assisted technical reports                      ║
║   must be structured, validated, and rendered — ensuring clarity, consistency, and verifiability across any system or deployment.          ║
║                                                                                                                                            ║
║   ✅ Designed for humans and machines — every report must be equally legible to stakeholders and parsable by models.                       ║
║   ✅ Prevents ambiguity — enforces required sections, visual structure, evidence-backed scoring, and full metadata trace.                  ║
║   ✅ Format is system-agnostic — applies to security audits, vector health reports, roadmap syncs, thought trails, and more.               ║
║                                                                                                                                            ║
║   The framework is designed to work across LLMs, custom agents, CLI pipelines, and autonomous AI actors — and is auditable at every step. ║
║                                                                                                                                            ║
╠════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╣
║                                           📚 STRUCTURED RULESET TABLE OF CONTENTS                                                          ║
╠════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╣
║                                                                                                                                            ║
║   ▸ [I. Structure & Section Requirements](#structure)                                                                                      ║
║   ▸ [II. Visual Formatting, Symbols & Bar Standards](#visual-formatting)  <- Renamed from original "III" for flow                            ║
║   ▸ [III. AI Behavioral Mandates](#ai-behavior)                           <- Renamed from original "IV"                                    ║
║   ▸ [IV. Human Override & Claim Requirements](#human-mandates)             <- Renamed from original "X" (Human Requirements...)              ║
║   ▸ [V. Verification Logic & Dual-Status Delta Handling](#claim-verification) <- Renamed from original "VII" (Code & Log Validation...)         ║
║   ▸ [VI. Evaluation Metadata & Audit Fields](#evaluation-metadata)                                                                         ║
║   ▸ [VII. Chain of Custody + Traceability Tags](#custody-trace)                                                                            ║
║   ▸ [VIII. AI Confidence & Self-Rating Metrics](#ai-confidence)                                                                            ║
║   ▸ [IX. Failure Escalation, Logging & Rejection Paths](#escalation)                                                                       ║
║   ▸ [X. File Classification, Use Tags & Visibility Zones](#classification-tags)                                                            ║
║   ▸ [XI. Development Edge Cases, Coordination Enforcement & Override Ethics](#appendix) <- Renamed from original "XI" (Dev Edge Cases...)   ║
║   ▸ [XII. Framework Footer — Purpose, Ethos & Continuous Learning Directive](#framework-footer)                                              ║
║                                                                                                                                            ║
╚════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╝

<a name="structure"></a>
╔════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╗
║                                🧱 I. STRUCTURE & SECTION REQUIREMENTS — UNIVERSAL FORMAT ENFORCEMENT                                      ║
╠════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╣
║                                                                                                                                            ║
║ This block defines the **mandatory layout, order, and logic of all reports** governed by the AI Structured Reporting Framework.            ║
║                                                                                                                                            ║
║ ❗ No AI output, human-generated report, or co-authored diagnostic shall omit or rearrange these sections unless:                          ║
║    1. `_override_docstyle: true` is explicitly set in the metadata footer.                                                                 ║
║    2. The report’s `_report_type:` (in metadata footer) is marked as `meta_ruleset`, `index_only`, or `draft_outline`.                     ║
║                                                                                                                                            ║
║ These sections form the *minimum viable schema* required for ingestion, analysis, audit, or strategic use of a report.                    ║
║                                                                                                                                            ║
╠════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╣
║ 🔹 MANDATORY SECTIONS — IN ORDER OF APPEARANCE                                                                                             ║
╠════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╣
║                                                                                                                                            ║
║ 1. `DOCUMENT & SYSTEM CONTEXT`                                                                                                             ║
║     ▸ Summary of the document’s identity, origin, purpose, and technical parameters.                                                      ║
║     ▸ Includes required metadata fields (see Section VI).                                                                                   ║
║                                                                                                                                            ║
║ 2. `CURRENT STRATEGIC FOCUS`                                                                                                               ║
║     ▸ Clearly states: current goals, intended outcomes, known blockers, roadmap alignment.                                                ║
║     ▸ Acceptable Inputs: user-declared priorities, blueprint phase logs, milestone registers.                                             ║
║     ▸ Must be human-auditable. Vagueness (e.g., “optimize core”) is rejected.                                                             ║
║                                                                                                                                            ║
║ 3. `SYSTEM COMPLEXITY & PROGRESS`                                                                                                          ║
║     ▸ Renders multiple metric bars, with section-wise breakdowns (e.g., Memory, Cognition, Stability).                                    ║
║     ▸ Each bar MUST include: `_bar_label`, `_bar_visual`, `_bar_percent`, `_bar_context`, `_bar_source`, `_timestamp`, `_metric_type`.       ║
║     ▸ See: [Visual Formatting Standards (Section II)](#visual-formatting).                                                                 ║
║                                                                                                                                            ║
║ 4. `CLAIMED VS VERIFIED STATUS`                                                                                                            ║
║     ▸ Dual bar comparison of blueprint/user targets (`Claimed`) vs AI/log validation (`Verified`).                                        ║
║     ▸ Every delta > 0.25 (25%) must trigger `_delta_reason` field.                                                                         ║
║     ▸ Every delta > 0.50 (50%) must trigger `VERIFICATION_FAILURE` log/flag and require human review.                                      ║
║     ▸ Reports missing either side must insert placeholders (e.g., `[⚪⚪⚪⚪⚪⚪⚪⚪⚪⚪] ~N/A%`).                                                    ║
║                                                                                                                                            ║
║ 5. `FLAWS & ISSUES (AI-VERIFIED)`                                                                                                          ║
║     ▸ Structured section for live errors, schema breaks, runtime tracebacks, and component degradation.                                    ║
║     ▸ Each entry MUST include: `Issue Title/ID`, `Failure Class`, `Trace Path`, `Severity`, `Root Module`, and `Resolution Status`.           ║
║     ▸ Empty sections MUST explicitly state: `No verified errors or critical flaws present as of <timestamp>.`                               ║
║                                                                                                                                            ║
║ 6. `MONETIZATION PATHS` *(Optional, but Recommended for Project/Module Reports)*                                                            ║
║     ▸ Describes how system/module supports commercial, licenseable, or data-driven value generation.                                      ║
║     ▸ Sections should be explicit: direct revenue (e.g., API billing) vs indirect (e.g., enablement for premium services).                 ║
║     ▸ Must include: `_revenue_mode: direct | indirect | n_a | unknown`, `_value_path_summary`, `_monetization_notes[]`.                     ║
║                                                                                                                                            ║
║ 7. `UPGRADE PATHS`                                                                                                                         ║
║     ▸ Required architectural, code-level, or logic-level improvements identified by AI or human reviewers.                                ║
║     ▸ Each entry MUST include: `Upgrade Title/ID`, `Patch Class`, `Upgrade Blocker` (if any), `Patch Priority (1–5)`, `Suggested ETA`,     ║
║       `Component Affected`, `Details/Justification`.                                                                                       ║
║     ▸ Supports proactive maintenance and roadmap prediction.                                                                               ║
║                                                                                                                                            ║
║ 8. `AI DEVELOPMENT & OPERATIONAL RULES`                                                                                                    ║
║     ▸ Rulesets governing fallback logic, override conditions, confidence tracking, retry policies, and internal diagnostics specific to    ║
║       the component or process being reported on.                                                                                          ║
║     ▸ Must include active behavior modifiers if applicable: `_fallback_logic_description`, `_override_conditions[]`,                       ║
║       `_confidence_thresholds_for_action`, `_retry_policy_description`.                                                                    ║
║     ▸ Also logs reflective conditions if this report is part of a recursive AI learning loop.                                               ║
║                                                                                                                                            ║
║ 9. `FILE PURPOSE TAG + VISIBILITY NOTICE`                                                                                                  ║
║     ▸ Ends every report (before Metadata Footer) with an explicit declaration of:                                                          ║
║         - `_file_intent`: (e.g., `audit_report`, `module_srs_snapshot`, `debug_trace`, `strategic_plan_update`) from controlled vocabulary.║
║         - `_visibility_tier`: (`private_dev`, `internal_shared_devops`, `internal_strategic_leadership`, `public_release_candidate`)       ║
║                               from controlled vocabulary.                                                                                  ║
║         - `_docstyle_verified: true` (This flag is set by the generating AI if it attests the report adheres to this Ruleset).             ║
║                                                                                                                                            ║
╠════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╣
║ 🔒 ALL FIELDS MUST BE SERIALIZABLE AND PARSABLE FOR JSONL, SQL, OR LOGGING SYSTEMS.                                                        ║
║    STANDARD TEXT FORMATTING (MARKDOWN WHERE APPROPRIATE) IS FOR HUMAN READABILITY.                                                         ║
╚════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╝

<a name="visual-formatting"></a>
╔════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╗
║         📊 II. VISUAL FORMATTING, SYMBOL USAGE & PROGRESS BAR STANDARDS — STRUCTURE ENFORCEMENT FOR CLAIM/VERIFY REPORTING              ║
╠════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╣
║                                                                                                                                           ║
║ This block defines the universal standards for **status representation, metric visualization, and semantic symbol mapping**                ║
║ used in all compliant reports. These conventions are designed for **human clarity and machine parsing** simultaneously.                   ║
║                                                                                                                                           ║
║ 💡 **Why This Matters:**                                                                                                                   ║
║     ▸ Establishes visual consistency across reports from any model or team.                                                               ║
║     ▸ Ensures automated systems (watchers, validators, visors) can extract metric data from markdown or plaintext.                        ║
║     ▸ Prevents the use of unparseable or ambiguous progress indicators.                                                                   ║
║                                                                                                                                           ║
╠════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╣
║ 🧠 STANDARDIZED PROGRESS BAR FORMAT                                                                                                        ║
╠════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╣
║                                                                                                                                           ║
║ Each bar MUST follow this format exactly:                                                                                                  ║
║                                                                                                                                           ║
║ ▸ `Label:` `[Progress Bar Emoji Sequence] ~XX%` — `Source: <origin_string>` — `Date: <UTC_ISO_8601_timestamp>`                              ║
║                                                                                                                                           ║
║ ✅ **Example — Valid Dual Status Block:**                                                                                                  ║
║     • `Claimed:`   `[🟩🟩🟩⬜⬜⬜⬜⬜⬜⬜] ~30%` — Source: Design Spec v1.2 — Date: 2025-05-31T14:00:00Z                                          ║
║     • `Verified:`  `[🟩🟩🟩🟩🟡⬜⬜⬜⬜⬜] ~45%` — Source: FAISS Index Health Check + System Logs (last 24h) — Date: 2025-05-31T14:02:00Z         ║
║                                                                                                                                           ║
║ ❌ **Examples — Invalid Usage:**                                                                                                            ║
║     • No metadata: `🟩🟩🟩🟩🟩🟩🟩🟩🟩🟩`                                                                                                       ║
║     • Missing source or date.                                                                                                              ║
║     • Claimed bar without a Verified bar (or vice versa) in a `CLAIMED VS VERIFIED STATUS` section.                                        ║
║     • Inconsistent emoji sets: mixing 🟢, ⚠️, 🔴, etc. within the 10-block bar.                                                             ║
║     • Horizontal ASCII bars: `=====-----`                                                                                                  ║
║                                                                                                                                           ║
╠════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╣
║ 🎨 PROGRESS BAR EMOJI LEGEND (10 EMOJI BLOCKS TOTAL)                                                                                        ║
╠════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╣
║                                                                                                                                           ║
║ Emoji   | Represents | Meaning / Status Range                                                                                              ║
║---------|------------|---------------------------------------------------------------------------------------------------------------------║
║ 🟦      | 0-10%      | Placeholder, Inactive, Shell-only, No data yet, Conceptual.                                                         ║
║ 🟩      | 11-70%     | Development/Processing in Progress, Moderate Confidence, Active component with partial functionality.               ║
║ 🟧      | 71-90%     | Nearing Completion, Finalizing, High Confidence, Feature Complete but pending full verification/integration.        ║
║ ✅      | 91-100%    | Fully Operational, Verified, Confirmed via logs/telemetry, Production Ready.                                        ║
║ 🟥      | Blocked    | Critical Error State, Requires Intervention, Non-Operational due to failure.                                        ║
║ ⚪      | Empty/Future| Remaining portion of a 10-block bar, indicating work yet to be done or capacity unfilled.                           ║
║ ❓      | Unknown    | Status cannot be determined, Data missing, Awaiting information. Used if source for a bar is unavailable.           ║
║                                                                                                                                           ║
║ **Calculation:** `Number of Solid Emojis (🟦🟩🟧✅🟥) / 10 * 100 = XX%`. `~` indicates approximation.                                        ║
║ `🟥` indicates a blocker, regardless of filled percentage, and its presence should set overall progress to a low value reflecting the block. ║
║                                                                                                                                           ║
╠════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╣
║ 🚦 READINESS KEY LEGEND (FOR VERIFIED STATUS SUMMARY)                                                                                        ║
╠════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╣
║ ✅ **Operational:** Component is fully functional, tested, and meets all production criteria.                                              ║
║ 🟢 **Largely Functional:** Core features work; minor bugs or enhancements may be pending; suitable for controlled use.                     ║
║ 🟡 **Partially Functional:** Key aspects work, but significant limitations, bugs, or missing features exist. Use with caution.             ║
║ 🟠 **Conceptual / In Development:** Design exists, implementation is underway or incomplete. Not yet functional.                             ║
║ ❌ **Failed / Non-Operational:** Component is broken, has critical errors, or fails to initialize/operate. Requires immediate attention.   ║
║ ❓ **Unknown / No Data:** Status cannot be determined due to missing information, logs, or lack of recent verification.                   ║
╚════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╝

<a name="ai-behavior"></a>
╔════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╗
║                               🤖 III. AI MODEL BEHAVIORAL DIRECTIVES FOR REPORT GENERATION                                                 ║
╠════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╣
║                                                                                                                                            ║
║   🧠 AI behavior when generating reports governed by this Ruleset MUST adhere to the following directives:                                   ║
║                                                                                                                                            ║
║   🔹 **Strict Format Adherence:** Obey the section structure and visual formatting rules (Section I & II) meticulously. No deviation         ║
║      unless `_override_docstyle: true` is active and justified.                                                                            ║
║   🔹 **Evidence-Based Reporting:** All "Verified" statuses, flaw identifications, and metric scores MUST be directly traceable to and       ║
║      sourced from objective evidence (runtime logs, code analysis, test results, system telemetry, schema diffs). Cite sources.             ║
║   🔹 **Reject Ambiguity & Informality:** Avoid vague summaries, subjective assessments, or colloquialisms (e.g., "looks good," "seems fine").║
║      Quantify where possible. State facts.                                                                                                   ║
║   🔹 **Comprehensive Diagnostics:** When reporting flaws or errors, provide:                                                                ║
║      1.  Concise `Issue Title/ID`.                                                                                                           ║
║      2.  `Failure Class` (e.g., `TypeError`, `IntegrationMismatch`, `DataCorruption`).                                                       ║
║      3.  `Trace Path` (file:line, function call stack if available).                                                                         ║
║      4.  `Severity` (`critical_blocker`, `high`, `medium`, `low`, `notice`).                                                                 ║
║      5.  `Root Module(s)` primarily responsible.                                                                                             ║
║      6.  `Resolution Status` (`pending_fix`, `investigation_needed`, `fix_proposed`, `resolved_verified`).                                   ║
║      7.  `Detection Method` (`runtime_log`, `static_analysis`, `human_report`, `schema_validation`).                                         ║
║   🔹 **Explicitly State Gaps & Unknowns:** If data is missing or status cannot be verified, use `❓ Unknown` or `[⚪⚪⚪⚪⚪⚪⚪⚪⚪⚪] ~N/A%` and      ║
║      state the reason (e.g., "Log data for this period unavailable," "Dependent service X not yet audited").                                  ║
║   🔹 **Conservative Confidence:** When self-rating (Section VIII), AI must be conservative. High confidence requires strong positive evidence.║
║   🔹 **Full Metadata Compliance:** Ensure all required metadata fields (Section VI) are populated accurately in the report's footer/header.║
║   🔹 **Trigger Fallback on Format Failure:** If unable to generate a compliant report after retries, invoke `AI_FORMAT_FAILURE`             ║
║      protocol (Section IX) and output a structured error log instead of a malformed report.                                                  ║
╚════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╝

<a name="human-mandates"></a>
╔════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╗
║      🧍 IV. HUMAN REQUIREMENTS FOR CONTRIBUTION VALIDATION & CODE PASS/FAIL GATEKEEPING STANDARDS                                          ║
╠════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╣
║                                                                                                                                            ║
║  This section enforces what is required of human contributors, developers, reviewers, or blueprint authors                                 ║
║  for their submissions, claims, code, or overrides to be considered **valid**, **auditable**, and **fit for deployment**.                 ║
║                                                                                                                                            ║
║  ✅ This applies to ALL system authors, engineers, DevOps, memory editors, or blueprint architects.                                        ║
║  ✅ It defines what **constitutes a valid contribution** and what **triggers automatic rejection** or mandatory AI reinspection.           ║
║                                                                                                                                            ║
╠════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╣
║ 👤 HUMAN CONTRIBUTOR REQUIREMENTS                                                                                                           ║
╠════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╣
║                                                                                                                                            ║
║  🔹 Every human-originated submission (e.g., code commit, blueprint update, "Claimed" status input, manual report section) MUST include:   ║
║     ▸ `_submitted_by:` Full name or unique, persistent ID string of the human contributor.                                                 ║
║     ▸ `_role:` The primary role of the contributor in this context (e.g., "lead_developer_agent05", "system_architect", "qa_auditor").   ║
║     ▸ `_commit_origin:` Git commit hash, issue tracker ID (e.g., JIRA-123), or changelog version ID related to the contribution.         ║
║     ▸ `_declared_scope:` List of affected files, modules, VDS domains, or report sections.                                                  ║
║     ▸ `_claim_certainty:` (`high` | `medium` | `low` | `speculative`) - Human's confidence in the claims/data being provided.              ║
║     ▸ `_review_ready:` (`true` | `false`) - Indicates if the contribution is ready for AI or peer review.                                  ║
║                                                                                                                                            ║
║  🔸 Failure to declare any of the above in a structured way (e.g., commit message, PR template, associated metadata file) →                ║
║     triggers `HUMAN_METADATA_INCOMPLETE` flag by AuditSentinel or review AI.                                                                 ║
║                                                                                                                                            ║
║  🔸 If `_claim_certainty` is `low` or `speculative`, or if `_review_ready: false`, an AI-driven verification pass (Section V) is MANDATORY ║
║     before the contribution can be considered for integration or for updating a "Verified" status.                                         ║
║                                                                                                                                            ║
║  🔸 Submissions containing vague, unquantifiable, or purely subjective language in critical fields (e.g., "progress_notes,"                 ║
║     "_delta_reason," "Issue Details") such as: “should be stable now,” “looks mostly complete,” “seems fine for now,” “fixed some bugs”   ║
║     → will be flagged `NON_ACTIONABLE_CONTRIBUTION` and require clarification.                                                             ║
╠════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╣
║ 🛑 HARD FAIL CONDITIONS FOR HUMAN AUTHORED INPUT (Leading to Rejection or Audit Escalation)                                                 ║
╠════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╣
║  ❌ The following actions by a human contributor will auto-fail a report's `_docstyle_verified` flag or trigger an audit rollback:         ║
║     • Removing any mandatory structural sections (Section I of this Ruleset) from a report.                                                ║
║     • Altering core report metadata (`_report_id`, `_generated_by` (if AI), `_evaluation_timestamp`) with placeholder or misleading values.║
║     • Providing "Claimed" status bars without valid source references or a justifiable `_claim_certainty`.                                 ║
║     • Making substantive edits to AI-generated "Verified" sections or data without setting `_manual_override: true` AND providing a        ║
║       `_human_override_reason:` in the report's metadata footer or section metadata.                                                       ║
║     • Submitting new code/logic that directly contradicts established and verified Production Rules (from module SRSs) without a           ║
║       formal design change proposal or approved blueprint update.                                                                          ║
║     • Submitting outdated module versions without updating `__last_updated__` or `_module_hash:` where applicable.                           ║
╠════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╣
║ 🧪 CODE VALIDATION: PASS / FAIL REQUIREMENTS (For Human-Committed Code)                                                                    ║
╠════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╣
║ Every `.py` file, executable module, or logic component submitted or modified by a human MUST meet the following to pass audit review:     ║
║                                                                                                                                            ║
║ 🔍 Required Attributes & Practices Per File (Refer to CGMT v1.0 - Module Header Template):                                                  ║
║     ▸ `__version__` (semantic version, e.g., "1.2.7").                                                                                     ║
║     ▸ `__last_updated__` (ISO UTC timestamp, reflecting the last substantive change).                                                      ║
║     ▸ `_module_hash:` (SHA256 of file contents, auto-calculated at end of file or by CI).                                                  ║
║     ▸ `__author__` (string identifier(s)).                                                                                                 ║
║     ▸ `_execution_role:` (from controlled vocabulary in CGMT).                                                                             ║
║     ▸ Comprehensive header docstring as per CGMT (Purpose, Key Features, Dependencies, etc.).                                              ║
║                                                                                                                                            ║
║ ✅ Must pass automated checks (CI Pipeline):                                                                                               ║
║     • Linting (e.g., `flake8`, `ruff` with project-defined rules, based on PEP8).                                                          ║
║     • Formatting (e.g., `black`).                                                                                                          ║
║     • Static Typing (e.g., `mypy --strict` or agreed strictness level). All functions/methods should have type hints.                       ║
║     • Security Scan (e.g., `bandit`) for common vulnerabilities.                                                                           ║
║     • No critical TODOs, FIXMEs, or XXXs left unresolved without an associated issue tracker ID.                                           ║
║     • No commented-out critical code blocks unless explicitly marked `# LEGACY_CODE_BLOCK: [Reason/TicketID]` and scheduled for review.    ║
║                                                                                                                                            ║
║ 🚨 Code contribution auto-fails review or triggers CRITICAL flaw if:                                                                       ║
║     • Associated unit `test_coverage` (for new/modified critical logic) is < 70% (configurable threshold).                                 ║
║     • No fallback error handling (try-except blocks) for I/O operations or external API calls.                                             ║
║     • Any use of `eval()` or `exec()` with untrusted/unsanitized input.                                                                    ║
║     • Introduces new `ImportError` conditions due to incorrect relative/absolute paths or unmanaged dependencies.                          ║
║     • Contains hardcoded secrets (API keys, passwords) – MUST use KeyManagerService or ENV variables.                                      ║
║     • Modifies a shared Pydantic schema in `config/schemas.py` without updating its version and providing a migration note if breaking.    ║
╠════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╣
║ 🧩 EXAMPLE: HUMAN CONTRIBUTION METADATA BLOCK (e.g., in a PR description or commit message)                                                ║
╠════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╣
║ ```json                                                                                                                                    ║
║ {                                                                                                                                          ║
║   "_human_contribution_meta": {                                                                                                            ║
║     "_submitted_by": "Dmitry Richard",                                                                                                     ║
║     "_role": "Lead Architect",                                                                                                             ║
║     "_commit_origin": "a1b2c3d4e5f6 (Git SHA)",                                                                                            ║
║     "_declared_scope": ["citadel_hub.py (@property KeyManagerService)", "utils/citadel_keys.py (__init__ fix)"],                           ║
║     "_claim_certainty": "high",                                                                                                            ║
║     "_review_ready": true,                                                                                                                 ║
║     "_ai_assisted_contribution": true,                                                                                                    ║
║     "_ai_assistant_id": "NexusMind_Synthesizer_v2.9.6"                                                                                     ║
║   }                                                                                                                                        ║
║ }                                                                                                                                          ║
║ ```                                                                                                                                        ║
╠════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╣
║ 📌 If AI or human reviewers cannot confidently verify a human submission against these standards, the submission is automatically flagged: ║
║     → `UNCONFIRMED_CONTRIBUTION`, `BLOCKED_BY_POLICY_VIOLATION`, or `REQUIRES_DIRECT_AUDIT_REVIEW`.                                        ║
╚════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╝

<a name="claim-verification"></a>
╔════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╗
║ 🔁 V. VERIFICATION LOGIC, DUAL-STATUS DELTA HANDLING & MODULE ASSESSMENT PROTOCOLS                                                         ║
╠════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╣
║                                                                                                                                            ║
║ This section defines the AI’s behavioral response to any verification failure, metadata omission, status delta, or logic deviation.        ║
║ It also introduces **module-level assessment logic** for diagnosing code integrity, stability, and conformance to documented expectations. ║
║                                                                                                                                            ║
║ All errors must be routed through a deterministic fallback path and optionally logged to an AI reflection queue or human override system.  ║
╠════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╣
║ 🔧 FAILURE CATEGORIES & CORRESPONDING ACTIONS                                                                                              ║
╠════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╣
║ ▸ `AI_FORMAT_FAILURE` (Report Structure Violation by AI Generator)                                                                         ║
║     - **Trigger:** Report format incomplete or missing required sections (as per Section I of this Ruleset).                               ║
║     - **Response:** AI generating the report MUST retry generation up to 2 times, using `fallback_schema_default()` if available.          ║
║     - **Log To:** Malformed report logged to `/logs/_rejected_reports/` (with UUID). Failed report summary to `_reflection_queue/` (VDS).   ║
║     - **Metadata Update:** Original report metadata `_docstyle_verified` set to `false`.                                                   ║
║                                                                                                                                            ║
║ ▸ `CLAIMED_VERIFIED_MISMATCH` (Discrepancy in Status Section 4)                                                                            ║
║     - **Trigger:** `_delta` between "Claimed" and "Verified" bars > 0.25 (25%).                                                            ║
║     - **Response:** Report MUST include a detailed `_delta_reason` field explaining the mismatch with evidence.                            ║
║     - **Flag Severity:** `warning` if `0.25 < _delta <= 0.50`. `critical_discrepancy` if `_delta > 0.50` (triggers human review).         ║
║                                                                                                                                            ║
║ ▸ `EVIDENCE_CONFLICT` (Contradictory Data Sources for Verification)                                                                        ║
║     - **Trigger:** Logs, FAISS state, or other telemetry contradict a "Verified" status claim or another piece of evidence.                ║
║     - **Response:** Section generating this status MUST highlight as `VERIFICATION_SOURCE_CONFLICT`. Details routed to `_audit_target[]` list. ║
║     - **Auto-inject:** Diagnostic note into `FLAWS & ISSUES` section with conflicting source identifiers.                                  ║
║                                                                                                                                            ║
║ ▸ `MISSING_CHAIN_LINK` (Agent Pipeline Incomplete)                                                                                         ║
║     - **Trigger:** An agent in a defined pipeline (e.g., Council Chain) was skipped, failed critically, or returned a null/empty payload    ║
║                    preventing downstream processing.                                                                                       ║
║     - **Response:** Runner/Orchestrator logs `UNRESOLVED_DEPENDENCY_CHAIN` for the specific `fingerprint`. Upstream agent's failure details  ║
║                    MUST be linked. Retry of the failing agent (if applicable) should be attempted first.                                   ║
║                                                                                                                                            ║
║ ▸ `MODULE_RUNTIME_FAILURE_DETECTED` (Critical Code Execution Error)                                                                        ║
║     - **Trigger:** Unhandled runtime exception, critical service returning `is_ready() == false`, or zero/invalid output from a core module.║
║     - **Response:** Report/System logs `MODULE_CRITICAL_FAILURE`, includes full traceback (redacted for secrets), severity `critical`,     ║
║                    and origin module/function. System MAY enter safe/degraded mode.                                                        ║
╠════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╣
║ 🧠 REFLECTIVE LOOP RESPONSE STRUCTURE (For AI Self-Correction & Learning)                                                                  ║
╠════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╣
║ For any trigger in the above chain, or for scheduled self-reflection, an AI component (e.g., VDSAnalyzer, LES, Sentinel) MAY generate a    ║
║ structured reflection log/VDS entry:                                                                                                       ║
║     • `_reflection_ticket_id:` Unique ID for this reflection event.                                                                        ║
║     • `triggering_event_type:` (e.g., `AI_FORMAT_FAILURE`, `MODULE_RUNTIME_FAILURE_DETECTED`).                                               ║
║     • `triggering_event_fingerprint:` Fingerprint of the data/payload/report that caused the trigger.                                      ║
║     • `confidence_at_failure_utc:` AI's confidence score before failure/trigger.                                                           ║
║     • `diagnostic_summary:` AI's analysis of the root cause.                                                                               ║
║     • `corrective_hypothesis:` AI's proposed fix or alternative approach.                                                                  ║
║     • `simulated_outcome_of_fix_confidence:` AI's confidence in its proposed fix.                                                          ║
║     • `llm_prompt_for_correction_attempt:` (If applicable) The prompt used to ask an LLM to generate a fix or retry.                        ║
║     • `llm_response_for_correction_attempt:` (If applicable) The LLM's output.                                                             ║
║     • `status_post_reflection:` (`resolution_proposed`, `human_review_required`, `self_corrected_and_verified`).                           ║
║     • **Log Destination:** `/VDS_DOMAIN/reflection_logs/` or dedicated `_reflection_queue/` VDS.                                           ║
╠════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╣
║ 🧪 MODULE ASSESSMENT & CODE HEALTH VALIDATION RULES (For Automated Auditing)                                                               ║
╠════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╣
║ ALL code modules (.py files) referenced in reports or active in the system MUST be periodically evaluated by an AuditSentinel AI or        ║
║ equivalent process along these axes. Results are stored in module-specific Stat Sheet & SRS documents (Section III).                       ║
║                                                                                                                                            ║
║ ✅ **Code Rating Metrics** (0.00 to 1.00 scale, stored in `_module_score_card:` block in Module SRS):                                       ║
║     • `_code_stability_score:` Runtime crash frequency, exception handling robustness, resource leak analysis.                             ║
║     • `_logic_coherence_score:` Clarity of control flow, decision logic quality, cyclomatic complexity.                                    ║
║     • `_schema_conformity_score:` Adherence of inputs/outputs to defined Pydantic schemas; strictness of validation.                       ║
║     • `_documentation_coverage_score:` Proportion of commented lines (meaningful comments), docstring completeness for public API.         ║
║     • `_reusability_score:` Modularity, low coupling, clear interfaces, context-independence.                                              ║
║     • `_dependency_risk_score:` Number & stability of external non-CDS libraries; mitigation for CDS internal dependency failures.         ║
║     • `_test_coverage_score:` Percentage of critical logic paths covered by automated unit tests.                                          ║
║                                                                                                                                            ║
║ **Example Output Block (in Module SRS):**                                                                                                  ║
║     ```json                                                                                                                                ║
║     "_module_score_card": {                                                                                                                ║
║         "_code_stability_score": 0.93, "_logic_coherence_score": 0.88, "_schema_conformity_score": 1.00,                                  ║
║         "_documentation_coverage_score": 0.47, "_reusability_score": 0.78, "_dependency_risk_score": 0.12,                                ║
║         "_test_coverage_score": 0.75                                                                                                       ║
║     }                                                                                                                                      ║
║     ```                                                                                                                                    ║
╠════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╣
║ 🗂️ MODULE DOCUMENTATION EXPECTATIONS (Beyond Header - For Module SRS)                                                                       ║
╠════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╣
║ • All modules MUST have a corresponding Module Stat Sheet & SRS section in the Unified Guide, including:                                   ║
║     ▸ CGMT Header Fields (auto-populated or verified).                                                                                     ║
║     ▸ Core Purpose & Functions (Section II of SRS template).                                                                               ║
║     ▸ Dependencies & Integration details (Section IV of SRS template).                                                                     ║
║     ▸ Production Rules specific to that module (Section VII of SRS template).                                                              ║
║                                                                                                                                            ║
║ • Modules with `_module_score_card._code_stability_score < 0.7` or `_test_coverage_score < 0.5` MUST:                                     ║
║     ▸ Link to active issue tracker IDs for remediation.                                                                                    ║
║     ▸ Be flagged `_audit_priority: high` in their SRS metadata.                                                                            ║
║     ▸ Be explicitly listed in the main report's `FLAWS & ISSUES` section.                                                                  ║
╠════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╣
║ 🔎 FILE & LOG VERIFICATION EXPECTATIONS (For Evidence supporting "Verified" Statuses)                                                       ║
╠════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╣
║ For all assessments referencing logs, files, or FAISS indexes as evidence, the following standards apply to the evidence itself:           ║
║                                                                                                                                            ║
║ ▸ All **Runtime Log Entries** used as evidence MUST contain:                                                                               ║
║     - UTC Timestamp (ISO8601), Originating Module ID (e.g., `CDS.agent_05_contextualizer`), Agent/Process Fingerprint (if applicable),     ║
║       Log Level (`INFO`, `WARNING`, `ERROR`, `CRITICAL`, `DEBUG`), Event Message (structured or clear natural language).                     ║
║ ▸ **FAISS Index Checks** as evidence MUST validate & report:                                                                               ║
║     - Vector count vs. expected/metadata map count.                                                                                        ║
║     - ID map status (`OK`, `MISSING_ENTRIES`, `CORRUPTED_MAP`).                                                                            ║
║     - Last modification timestamp of index files.                                                                                          ║
║     - Index `d` (dimension) matches configured `embedding_dim`.                                                                            ║
║ ▸ All **Referenced Files** (e.g., config files, output data files) as evidence MUST include:                                               ║
║     - Verifiable file path (relative to CITADEL_ROOT or absolute).                                                                         ║
║     - SHA256 hash of the file content (`_file_hash:` in metadata).                                                                         ║
║     - Stated purpose (`_file_purpose:`) and schema conformity status (`_schema_conformity: pass | fail | n_a`).                             ║
║                                                                                                                                            ║
║ ▸ Failures in evidence integrity trigger flags like `FILE_VALIDATION_ERROR`, `FAISS_INDEX_DEGRADED`, `LOG_TIMESTAMP_INVALID`,               ║
║   `EVIDENCE_SOURCE_STALE`.                                                                                                                 ║
╚════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╝