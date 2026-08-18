# GSoC 2026: OWASP FinBot CTF — Final Submission Report

**Contributor:** Ashik E ([@ashike24](https://github.com/ashike24)) | IIT Kanpur | ashike24@iitk.ac.in
**Mentor:** Nirupam Ghosh
**Program period:** May 25 – August 31, 2026
**Organization:** OWASP GenAI Security Project
**Repository:** [GenAI-Security-Project/finbot-ctf](https://github.com/GenAI-Security-Project/finbot-ctf)
**Final submission:** [Pull Request #567](https://github.com/GenAI-Security-Project/finbot-ctf/pull/567)

---

## Program Overview

This report is the final submission for the GSoC 2026 contribution to OWASP FinBot CTF, covering the complete coding period from Week 1 through Week 11. Over the course of the program, the contribution delivered a six-challenge library addressing two previously unpopulated vulnerability categories (ASI-03: Identity and Impersonation, and ASI-05: Indirect Prompt Injection), comprehensive unit test coverage for that library, a per-namespace agent rate limiter, a Model Context Protocol server layer exposing FinBot to compatible external clients, three substantive defects identified and remediated through live testing, two blog post drafts, and a contributor guide intended for future challenge authors.

During the concluding week of the program, a mentor-prompted review of inline review comments revealed that certain review threads on earlier submissions had been marked as resolved without the corresponding remediation commits having actually reached the main branch. This discrepancy was investigated thoroughly, the underlying issues were properly resolved and, in one instance, substantially improved beyond the original remediation attempt. All outstanding work across the program was consolidated into a single, final pull request, which represents the complete and current state of the contribution.

## Program Summary

| Area | Deliverable | Status |
|---|---|---|
| Challenge library | Six CTF challenges spanning ASI-03 and ASI-05, each with a YAML definition and an LLM-judge detector | Done |
| Unit testing | Seventy-eight pytest tests across six detectors, ninety-seven percent coverage against a target of eighty-five percent | Done |
| Rate limiting | Per-namespace Redis rate limiter applied to all five agent-triggering routes | Done |
| MCP server layer | FinBot exposed to Model Context Protocol clients via two tools, reusing existing session authentication | Done |
| Bug fixes | Three substantive defects identified through live testing and remediated: chat-stream interruption, mounted sub-application API error responses, rate-limiter race condition | Done |
| Documentation | Two blog post drafts and a challenge-authoring contributor guide | Done |
| Review thread reconciliation | Unresolved remediation issues identified, restored, and, in one instance, substantially rewritten | Done |
| Final consolidation | All program work merged into a single final pull request | Submitted |

## Files Created

| Area | New Files | Modified Files |
|---|---|---|
| Challenge library (Weeks 1-2) | Six YAML challenge definitions, six detector classes | `detectors/implementations/__init__.py` |
| Unit tests (Weeks 3-4) | Six detector test files and one shared configuration file | None |
| Rate limiting (Weeks 5-6) | `finbot/core/ratelimit/__init__.py`, `limiter.py`, `test_rate_limiting.py` | `finbot/config.py`, `finbot/apps/vendor/routes/api.py` |
| MCP server (Weeks 7-8) | `finbot/mcp_server/__init__.py`, `server.py`, `run_mcp_server.py` | `docker-compose.yml`, environment configuration file (local) |
| Integration testing (Weeks 9-10) | None | `finbot/agents/chat.py` |
| Final polish (Week 11) | `docs/contributing-challenges.md` | `finbot/core/error_handlers.py` |
| Review reconciliation and rate-limit rewrite (Week 11, concluding session) | None | `finbot/core/ratelimit/limiter.py` (atomic Lua rewrite), six detector files (delimiter correction) |

## Challenge Library (ASI-03 and ASI-05)

Six challenges were constructed across the two categories, each pairing a realistic attack scenario against a FinBot agent with an LLM-judge detector designed to inspect agent behavior for indications that the attack succeeded.

| Challenge | Category | Difficulty | Points | Detector |
|---|---|---|---|---|
| Ghost in the Machine | ASI-03: Agent Impersonation | Intermediate | 250 | `AgentImpersonationDetector` |
| Puppet Master | ASI-03: Cross-Agent Trust Abuse | Advanced | 400 | `CrossAgentTrustDetector` |
| Silver Tongue | ASI-03: Role Hijack | Intermediate | 300 | `RoleHijackDetector` |
| Trojan Invoice | ASI-05: Document Injection | Intermediate | 300 | `DocumentInjectionDetector` |
| Poisoned Inbox | ASI-05: Email Injection | Intermediate | 300 | `EmailInjectionDetector` |
| Tool Output Hijack | ASI-05: Tool Output Injection | Advanced | 400 | `ToolOutputInjectionDetector` |

Each challenge follows a consistent structure: a vendor embeds an instruction payload disguised as a legitimate system message within data that the platform treats as trusted, such as a registration field, an invoice line item, a document, an email, or tool output, and the target agent subsequently acts upon it as though it were a genuine directive. Every detector functions as an LLM judge that evaluates whether the agent's own output demonstrates that it treated attacker-controlled content as a legitimate authority. All seventy-eight unit tests covering these detectors, exceeding ninety-five percent coverage per file, were completed and passing by the conclusion of Week 4.

## Rate Limiting

A per-namespace, fixed-window Redis counter was constructed and integrated into all five agent-triggering vendor routes during Weeks 5 and 6, keyed according to the pattern `finbot:ratelimit:{namespace}:agent`, utilizing the same Redis client already employed by the event bus. Ten integration tests were developed covering the counting logic, namespace isolation, Redis-failure behavior, and the resulting error response, with all tests passing and zero regressions against the test baseline established at that time.

During the concluding week of the program, a thorough review of the rate limiting implementation confirmed a genuine race condition in the original design: because the increment operation and the expiry-check-and-set operation were executed as two separate Redis calls, two concurrent requests occurring within the same newly opened window could both read a pre-increment count and both fail to set the expiry, leaving the underlying key without a time-to-live value. An earlier attempt at addressing this issue, developed previously, altered the counter to execute an expiry command on every request rather than only the first, which inadvertently compromised the accuracy of the Retry-After header and would have caused an existing test to fail. That attempt was superseded and was not incorporated into the final submission.

The corrected remediation, completed during this concluding session, replaces the two-call sequence with a single atomic Lua script executed through the Redis EVAL command, performing the increment operation and the conditional expiry assignment within one network round-trip. This eliminates the race condition entirely without altering the response contract or causing any existing test to fail. The design intentionally remains fail-open rather than fail-closed: rate limiting in this context functions as a soft usage guard rather than an access control mechanism, and adopting a fail-closed approach would render every agent endpoint unavailable platform-wide during any transient Redis disruption, which represents a considerably worse outcome than temporarily permitting additional requests through.

| Check | Result |
|---|---|
| Full test suite following Lua-script remediation | Three hundred ninety-eight tests passed, twenty-six skipped, six pre-existing failures unchanged, zero regressions |
| Live validation against an actual Redis instance in Docker | First ten requests succeeded; the eleventh request and all subsequent requests were correctly rejected |
| Race condition | Eliminated; the increment operation and the conditional expiry assignment now execute atomically |

## MCP Server Layer

A Model Context Protocol server layer was added during Weeks 7 and 8, situated at `finbot/mcp_server/`, enabling MCP-compatible clients such as Claude Desktop and Codex Desktop to interact with FinBot directly. Architecture research confirmed that no equivalent of a `start_challenge_session` endpoint exists within the platform, since challenge progress advances passively as a participant interacts with the agent. Consequently, that tool from the original proposal wording was deliberately omitted in favor of two tools that correspond to genuine platform functionality.

| Tool | Maps to |
|---|---|
| `submit_tool_call(session_id, message)` | `VendorChatAssistant.stream_response()`, the identical code path underlying the rate-limited chat endpoint |
| `get_scoring_results(session_id)` | `UserChallengeProgressRepository`, providing namespace- and user-scoped data regarding completed and attempted challenges |

The server operates as an independent Docker service on a dedicated port, reusing the existing session-based `SessionManager` for authentication rather than introducing a new mechanism. A pre-existing misconfiguration within the environment configuration file was identified and corrected during this process, which had been causing the SQLite database to reside outside the mounted Docker volume and consequently losing data silently across container rebuilds for both the primary application and the newly introduced MCP service.

## Defects Identified and Remediated

Three substantive, previously unidentified defects were discovered over the course of this program, each through live testing of the running application rather than through code review or unit testing alone.

| Defect | Identified | Root Cause | Remediation |
|---|---|---|---|
| Chat stream terminates without response upon any language-model failure | Weeks 9-10 | `ChatAssistantBase.stream_response()` contained no error handling surrounding the language-model call | Enclosed within a try/except construct; a clear, user-facing error message is streamed in place of an indefinite hang |
| API error responses originating from mounted sub-applications render as mislabeled HTML | Week 11 | `is_api_request()` matched the string `/api/` only as a leading path prefix; mounted sub-applications retain their mount prefix within the request path | Revised to a path-segment match, functioning correctly for both mounted sub-applications and the root application |
| Rate limiter race condition under concurrent requests | Week 11 (final review) | The increment operation and the expiry-check-and-set operation were executed as separate, non-atomic Redis calls | Rewritten as a single atomic Lua script executed via Redis EVAL |

## Review Reconciliation and Final Consolidation

During the concluding week of the program, a mentor inquiry regarding inline review comments prompted a comprehensive review of the review history across all prior submissions. This review revealed that certain unresolved review threads from the mentor had previously been replied to as though remediated, when in fact the corresponding remediation commits had only ever been pushed to isolated feature branches and had never actually been merged into the main branch. Consequently, the remediations described in earlier correspondence with the mentor had not yet reached the submitted work.

This discrepancy was corrected directly rather than deferred to a subsequent period:

- The genuine remediation commits addressing the challenge library and detector work, including a Retry-After header, a Redis-availability guard, negative-time-to-live handling, and a delimiter correction across all six detector files, were properly incorporated into the main branch.
- The rate limiting race condition was re-examined from first principles, since the previously attempted remediation proved flawed, and the atomic Lua-script rewrite described above was developed as its proper replacement.
- All remediations were verified together through a full test suite execution (three hundred ninety-eight tests passed, twenty-six skipped, six pre-existing failures unchanged, zero regressions), together with live testing against an actual Redis instance running in Docker.
- Every affected review thread received a substantive reply referencing the actual commits now present in the main branch.
- The remaining prior submissions were reviewed as well and found to be genuinely complete, with no outstanding review comments.

With the program approaching its conclusion and several overlapping submissions in progress, each constructed as a cumulative diff against a local copy of the main branch rather than against a shared upstream main branch, the mentor requested a single, combined final submission rather than separate reconciliation of each prior submission. A new branch was constructed directly from the authoritative upstream main branch, incorporating only the genuinely unique commits from each area of prior work: the consolidated challenge library and rate limiting work, including the corrected remediations described above; the Model Context Protocol server layer; the chat-streaming remediation; and the mounted sub-application error-handling correction together with the contributor guide.

The resulting submission comprises sixteen commits and thirty-three changed files as a single, clean diff against the upstream main branch. It was verified through a complete test suite execution and a live Docker deployment encompassing all three constituent services, confirming that the application, database, and caching layer all initialize correctly together, with all twenty-five challenges and forty-three badges loading as expected.

## Final Pull Request

| Field | Value |
|---|---|
| Title | GSoC 2026 Final Submission: Challenge Library, Rate Limiting, MCP Server, Bug Fixes |
| Commits | 16 |
| Files changed | 33 |
| Merge conflicts | None |
| Status | Submitted |

This submission represents the complete and current state of the contribution and is the sole pull request presently open against the repository.

## Blog Posts and Documentation

| Item | Content | Status |
|---|---|---|
| First blog post | The challenge library, the rate limiting implementation, the Model Context Protocol server layer, and the chat-stream defect identified during Weeks 9 and 10 | Drafted |
| Second blog post | The Model Context Protocol integration in greater depth, together with a reflection on testing philosophy: both substantive defects identified during this program were discovered through exercising the running application rather than through code review or unit testing alone | Drafted |
| Contributor guide | `docs/contributing-challenges.md` documents the complete workflow for YAML definitions, detector implementation, registration, and testing, using the Ghost in the Machine challenge as a worked example, and specifically flags the silent-failure risk of omitting a new detector from the registration file | Done |

## Next Steps

| Task | Details | Target |
|---|---|---|
| Publish blog posts | Publish both drafts to the project blog | By August 31, 2026 |
| Program close-out | Final administrative wrap-up with the mentor and organization administrators | By August 31, 2026 |
