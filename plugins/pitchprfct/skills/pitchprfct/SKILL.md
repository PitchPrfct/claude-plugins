---
name: pitchprfct
description: Integrate with the PitchPrfct Developer API and hosted MCP server for compliant SMS/MMS messaging, contacts, lists, tags, custom fields, phone scrubbing, campaigns, workflows, booking Jayni Bots, 10DLC registration, webhooks, credits, and reseller organization management.
---

# PitchPrfct integration guide

PitchPrfct exposes one Developer API (`https://app.pitchprfct.com/api`) and a hosted stateless Streamable HTTP MCP server (`https://app.pitchprfct.com/api/mcp`) projected 1:1 from the same OpenAPI specification (`https://app.pitchprfct.com/api/docs/openapi.json`).

Use the OpenAPI specification as the authority for exact paths, HTTP methods, parameters, scopes, and response shapes. Read `https://app.pitchprfct.com/llms.txt` for the full index of Markdown guides and copy-paste integration recipes.

## Choose a surface and credential

PitchPrfct has **two strictly separated API surfaces** and **never shares credentials across them**:

| Surface | Path prefix | Credential | MCP tools visible |
| --- | --- | --- | --- |
| **Account** | `/api/v1/*`, `/api/v2/messages` | `x-api-key` (`sk_` prefix) or OAuth 2.1 `Authorization: Bearer` (`pit_` prefix) | Account tools only (never Organization tools) |
| **Organization (Reseller)** | `/api/v1/organisation/*` | `x-api-key` (`osk_` prefix) | Organization tools only (never Account tools) |

### Security rules

- Keep API keys and OAuth tokens on the server. Never print, log, commit, or embed them in client-side browser code.
- Never ask the user to paste an API key into chat when OAuth sign-in is available through MCP (`https://app.pitchprfct.com/api/mcp`).
- Prefer OAuth 2.1 with PKCE S256 for interactive AI agents (Claude Code, Cursor, Codex, VS Code, Gemini CLI, ChatGPT). Use an API key header (`x-api-key`) for server-side backends and scripts.
- Money-spending scopes (`credits:write`, `billing:write`, `organisation:credits:write`, `organisation:billing:write`) are **explicit-only** — they are never implied by `full-access` or `organisation:full-access`. Mint a key with the exact scope checked if the task buys credits or edits payment methods.

## Specialized domain skills

For complex multi-step workflows, follow the dedicated PitchPrfct skill alongside this guide:

- **`compliant-sending`** — Mandatory pre-send checks before texting any contact (sender readiness, opt-outs, quiet hours, first-contact wording, credits, idempotency).
- **`ten-dlc-registration`** — End-to-end 10DLC brand registration, campaign creation, phone attachment, vetting, and fixing declined registrations.
- **`campaign-setup`** — Audience building, drip pacing, cost estimates, workflow authoring, and safe launch confirmation.
- **`agent-builder`** — Designing, previewing, testing, attaching channels or Main bot mode to, publishing, and operating AI appointment-booking SMS agents (Jayni Bots).

## Route from task to operation

Choose the narrowest endpoint or MCP tool that directly accomplishes the task:

| Task | REST endpoint | MCP tool | Guide |
| --- | --- | --- | --- |
| Search live PitchPrfct guides, recipes, skills, or discover tools by task | `GET /llms.txt`, `/api/docs/mcp` | `pitchprfct_docs_search`, `pitchprfct_docs_read`, `pitchprfct_tools_search` | [MCP guide](https://app.pitchprfct.com/api/docs/guides/mcp.md) |
| Check which account a key belongs to | `GET /api/v1/accounts` | `accounts_api_list` | [Agent quickstart](https://app.pitchprfct.com/api/docs/agent-quickstart.md) |
| List, search, create, update, delete contacts | `/api/v1/contacts` | `contacts_list`, `contacts_create`, `contacts_update`, `contacts_delete` | [Sync CRM contacts](https://app.pitchprfct.com/api/docs/recipes/sync-crm-contacts.md) |
| Batch-read or bulk-import contacts | `POST /api/v1/contacts/batch`, `POST /api/v1/contacts/bulk` | `contacts_batch_get`, `contacts_bulk_create`, `contacts_get_job_status` | [Sync CRM contacts](https://app.pitchprfct.com/api/docs/recipes/sync-crm-contacts.md) |
| Store opaque integrator state on a contact (up to 10 KB) | `/api/v1/contacts/:uuid/metadata` | `contact_metadata_get`, `contact_metadata_set`, `contact_metadata_remove` | [Sync CRM contacts](https://app.pitchprfct.com/api/docs/recipes/sync-crm-contacts.md) |
| Manage contact timeline notes | `/api/v1/contacts/:uuid/notes` | `contact_notes_list`, `contact_notes_get`, `contact_notes_create`, `contact_notes_update`, `contact_notes_remove` | [Sync CRM contacts](https://app.pitchprfct.com/api/docs/recipes/sync-crm-contacts.md) |
| Manage lists, tags, custom fields, opt-outs, custom opt-out phrases, blocked numbers | `/api/v1/contact-lists`, `/api/v1/tags`, `/api/v1/custom-fields`, `/api/v1/opt-outs`, `/api/v1/opt-out-phrases`, `/api/v1/blocked-numbers`, `/api/v1/contacts/:uuid/block` | `contact_lists_list`, `tags_list`, `contact_custom_fields_list`, `contact_opt_outs_list`, `opt_out_phrases_list`, `opt_out_phrases_create`, `opt_out_phrases_delete`, `blocked_numbers_list`, `blocked_numbers_add`, `blocked_numbers_block_contact` | [Sync CRM contacts](https://app.pitchprfct.com/api/docs/recipes/sync-crm-contacts.md) |
| Manage lead-tracking pipeline stages, filters, templates, and contact placement | `/api/v1/pipelines/*` | `pipelines_list_stages`, `pipelines_create_stage`, `pipelines_update_stage_filter`, `pipelines_assign_contacts`, `pipelines_move_contacts`, `pipelines_get_contact_stage` | [Agent quickstart](https://app.pitchprfct.com/api/docs/agent-quickstart.md) |
| List, book (optionally with `eventTypeId`), reschedule, cancel, mark no-show, inspect calendar connections, and generate Calendly links | `/api/v1/appointments/*` | `appointments_list`, `appointments_list_connections`, `appointments_list_calendly_event_types`, `appointments_create_calendly_link`, `appointments_create`, `appointments_update`, `appointments_cancel`, `appointments_mark_no_show` | [Agent quickstart](https://app.pitchprfct.com/api/docs/agent-quickstart.md) |
| Manage reusable Calendar Event Types (title template, duration, predetermined invitees, Google Meet, reminders, scheduling rules) | `/api/v1/calendar/event-types/*` | `calendar_event_types_list`, `calendar_event_types_get_by_id`, `calendar_event_types_create`, `calendar_event_types_update`, `calendar_event_types_duplicate`, `calendar_event_types_remove`, `calendar_event_types_list_invitee_candidates` | [Agent quickstart](https://app.pitchprfct.com/api/docs/agent-quickstart.md) |
| Scrub phone numbers for line type, carrier, DNC, litigators | `/api/v1/scrubs` | `scrubs_preview`, `scrubs_start`, `scrubs_get_summary`, `scrubs_list_results` | [Scrubs guide](https://app.pitchprfct.com/api/docs/guides/scrubs.md) |
| Pre-check first-message compliance or scan a business website for 10DLC readiness | `POST /api/v1/compliance/check`, `/api/v1/compliance/websites/scans` | `compliance_check`, `website_compliance_enqueue_scan`, `website_compliance_get_scan_status`, `website_compliance_submit_missing_pages` | [Send compliant SMS](https://app.pitchprfct.com/api/docs/recipes/send-compliant-sms.md) |
| Send an SMS idempotently (always prefer v2; SMS only) | `POST /api/v2/messages` (with `Idempotency-Key`) | `messages_v2_send`, `messages_v2_get_by_key`, `messages_v2_get` | [Send compliant SMS](https://app.pitchprfct.com/api/docs/recipes/send-compliant-sms.md) |
| Filter, star, archive, and read conversation threads and message history | `/api/v1/conversations`, `/api/v1/messages`, `GET /api/v1/messages/search` | `conversations_list`, `conversations_get`, `conversations_update`, `conversations_bulk_update`, `conversations_get_messages`, `messages_list`, `messages_search` | [Send compliant SMS](https://app.pitchprfct.com/api/docs/recipes/send-compliant-sms.md) |
| Schedule, list, or cancel future SMS sends | `/api/v1/scheduled-messages` | `scheduled_messages_list`, `scheduled_messages_get_by_id`, `scheduled_messages_schedule_sms`, `scheduled_messages_cancel` | [Send compliant SMS](https://app.pitchprfct.com/api/docs/recipes/send-compliant-sms.md) |
| Inspect delivery analytics, carrier performance, carrier holds, opt-out rates, A/B variant stats, sentiment, and AI insights | `/api/v1/analytics/*` | `analytics_get_messages`, `analytics_get_carriers`, `analytics_get_carrier_holds`, `analytics_get_opt_outs`, `analytics_get_campaign_variant_stats`, `analytics_get_sentiment_overview`, `analytics_get_sentiment_breakdown`, `analytics_list_sentiment_messages`, `sentiment_insights_list` | [Agent quickstart](https://app.pitchprfct.com/api/docs/agent-quickstart.md) |
| Manage reusable message templates | `/api/v1/templates` | `templates_list`, `templates_create`, `templates_update` | [Launch workflow campaign](https://app.pitchprfct.com/api/docs/recipes/launch-workflow-campaign.md) |
| Create and control SMS or scheduled workflow campaigns | `/api/v1/campaigns` | `campaigns_list`, `campaigns_create`, `campaigns_add_contacts`, `campaigns_start`, `campaigns_pause`, `campaigns_resume` | [Launch workflow campaign](https://app.pitchprfct.com/api/docs/recipes/launch-workflow-campaign.md) |
| Author linear workflows, steps, overlap previews, and single/bulk enrollments | `/api/v1/workflows`, `POST /api/v1/workflows/:id/enroll/preview`, `POST /api/v1/workflows/:id/enroll`, `POST /api/v1/workflows/:id/enroll/bulk` | `workflows_create`, `workflows_get`, `workflows_update_step`, `workflows_resume`, `workflows_preview_enroll`, `workflows_enroll`, `workflows_bulk_enroll` | [Workflows guide](https://app.pitchprfct.com/api/docs/guides/workflows.md) |
| Copy a workflow, see or clear the contacts on a step, and check a workflow before a resume | `POST /api/v1/workflows/:id/clone`, `GET /api/v1/workflows/:id/steps/counts`, `GET` or `DELETE /api/v1/workflows/:id/steps/:nodeId/enrollments`, `GET /api/v1/workflows/:id/campaigns`, `GET /api/v1/workflows/:id/carrier-blocks`, `GET /api/v1/workflows/:id/phone-numbers/:phoneNumberId/removal-impact`, `GET /api/v1/workflows/trigger-tag-conflicts` | `workflows_clone`, `workflows_get_step_counts`, `workflows_list_step_enrollments`, `workflows_clear_step_enrollments`, `workflows_list_campaigns`, `workflows_get_carrier_blocks`, `workflows_preview_number_removal`, `workflows_list_trigger_tag_conflicts` | [Workflows guide](https://app.pitchprfct.com/api/docs/guides/workflows.md) |
| Store an image for a picture message in a workflow text step | `POST /api/v1/media/import` (image URL), `POST /api/v1/media/upload` (multipart, REST only) | `media_import` | [Workflows guide](https://app.pitchprfct.com/api/docs/guides/workflows.md) |
| Build, preview, test, publish, and operate booking Jayni Bots | `/api/v1/agents`, `/api/v1/agent-sessions`, `/api/v1/agent-settings` | `agents_get_build_guide`, `agents_get_setup_options`, `agents_get_tool_catalog`, `agents_preview`, `agents_create`, `agent_test_sessions_create`, `agents_publish`, `agent_sessions_list`, `agent_sessions_continue`, `agent_sessions_takeover`, `agent_sessions_edit_held_reply`, `agent_sessions_edit_reminder` | [Jayni Bots guide](https://app.pitchprfct.com/api/docs/guides/agents.md) |
| Register 10DLC brands (including pre-registration drafts), campaigns, and attach numbers | `/api/v1/10dlc/*`, `/api/v1/10dlc/brands/draft` | `ten_dlc_brand_drafts_get`, `ten_dlc_brand_drafts_upsert`, `ten_dlc_brand_drafts_delete`, `ten_dlc_brands_list`, `ten_dlc_brands_create`, `ten_dlc_campaigns_create`, `ten_dlc_campaigns_attach_phone` | [10DLC skill](https://app.pitchprfct.com/api/docs/skills/ten-dlc-registration.md) |
| List, search, label, and forward phone numbers (REST purchase requires explicit billing:write) | `/api/v1/phone-numbers`, `/api/v1/phone-number-labels` | `phone_numbers_list`, `phone_numbers_search_available`, `phone_numbers_get_purchase_preview`, `phone_numbers_set_forwarding`, `phone_number_labels_list`, `phone_number_labels_create`, `phone_number_labels_apply` | [MCP guide](https://app.pitchprfct.com/api/docs/guides/mcp.md) |
| Subscribe to webhooks, inspect production deliveries, and replay failed events | `/api/v1/webhooks`, `GET /api/v1/webhooks/deliveries`, `POST /api/v1/webhooks/deliveries/:deliveryId/replay` | `webhooks_api_list`, `webhooks_api_create`, `webhooks_api_test`, `webhooks_api_list_production_deliveries`, `webhooks_api_replay_delivery` | [Webhooks guide](https://app.pitchprfct.com/api/docs/guides/webhooks.md) |
| Check credit balance, usage, and billing status | `/api/v1/credits`, `/api/v1/billing/*` | `credits_balance_api_get_balance`, `credits_usage_api_get_usage`, `billing_api_get_status` | [Errors & billing](https://app.pitchprfct.com/api/docs/guides/errors.md) |
| Poll an async bulk operation | `GET /api/v1/async-operations/:operationId` | `async_operations_api_get_operation` | [Scrubs guide](https://app.pitchprfct.com/api/docs/guides/scrubs.md) |
| Manage reseller organization sub-accounts & spending policies | `/api/v1/organisation/*` | `organisation_profile_api_profile`, `organisation_accounts_api_list`, `organisation_accounts_api_create`, `organisation_spending_policies_create` | [Organization guide](https://app.pitchprfct.com/api/docs/guides/organisation.md) |
| Report an API bug, docs mismatch, or integration friction (works authenticated or unauthenticated) | `POST /api/v1/feedback` | `agent_feedback_submit` (or Docs MCP at `https://app.pitchprfct.com/api/docs/mcp`) | [Errors & feedback](https://app.pitchprfct.com/api/docs/guides/errors.md) |

## Critical rules and gotchas

1. **Merge fields use single braces — `{firstName}`, NEVER `{{firstName}}` (templates, workflows, campaigns).** Double braces render literally with a stray brace (`Hi },`). Always validate merge fields before publishing. Exception: Jayni Bots never fill in `{braces}` placeholders — name contact details in plain words inside bot instructions.
2. **Always send SMS with `POST /api/v2/messages` (`messages_v2_send`) and a deterministic `Idempotency-Key`.** Never use deprecated `POST /api/v1/messages` in new code.
3. **Always resume workflows with `POST /api/v1/workflows/:id/resume` (`workflows_resume`), never deprecated `activate`.** Pause and resume settle asynchronously; poll `workflows_get` until `lifecycleState` leaves `pausing` or `resuming`.
4. **First-message compliance is enforced server-side.** Before publishing a workflow or starting a campaign, call `compliance_check` (`POST /api/v1/compliance/check`) so first messages identify the sender brand and include opt-out wording.
5. **Contact reads vs writes:** Write endpoints (`contacts_create`, `contacts_update`, `contact_tags_add_tags`) commit to the primary database. `contacts_list` reads the search index and can lag writes by a few seconds — trust a `2xx` create/update response instead of immediately polling `contacts_list` to verify it.
6. **Custom fields vs metadata vs notes:** Custom fields are short search facets (string values, indexed). Use `contact_metadata_set` (`/api/v1/contacts/:uuid/metadata`, up to 10 KB) for opaque external CRM/integrator payloads.
7. **Account API keys cannot be minted over MCP:** Creating or regenerating sub-account API keys is intentionally hidden from MCP so raw secrets never enter a model context; call the Organization REST API from a server-side backend instead.
8. **10DLC status is poll-only:** Poll `ten_dlc_brands_get_by_id` and `ten_dlc_campaigns_get` rather than expecting carrier status webhooks.
9. **Webhook deduplication:** `x-webhook-id` is unique per delivery attempt (it changes on retries). Verify `x-webhook-signature` as hex HMAC-SHA256 of `${x-webhook-timestamp}.${rawBody}` using your `whsec_` signing secret, and deduplicate by event + entity + timestamp in your handler.
10. **Scheduled workflow enrollment:** Direct `workflows_enroll` and `workflows_bulk_enroll` run immediately. To enroll contacts into a workflow at a future time (or with drip pacing), create a workflow campaign with `campaigns_create` (`type: "workflow"`, `workflowId`, `scheduledStart`), add contacts with `campaigns_add_contacts`, and launch with `campaigns_start`.
11. **Workflow overlap default:** Workflows default to `removeFromWorkflows: true`, which removes enrolled contacts from other active or paused workflows unless you set `removeFromWorkflows: false`. Call `workflows_preview_enroll` first (read-only) to inspect affected workflows and high-risk opt-outs before enrolling; enroll responses also return `removedFromOtherWorkflowsCount` and `removedFromWorkflows`.
12. **Direct sends pause active Jayni Bots and auto-acknowledge alerts by default:** Sending via `messages_v2_send` or `scheduled_messages_schedule_sms` pauses any active Jayni Bot on that conversation and clears open alerts on that number unless you pass `pauseAgent: false` (or call `conversation_agent_resume` afterwards). To reopen an escalated Jayni Bot session while keeping its qualification answers, call `agent_sessions_continue` (requires `agents:publish`).
13. **Starring and engaged leads:** Filter `conversations_list` directly by `sentiment: "positive"`, `hasResponded: true`, `isAwaitingReply: true`, `starred: true`, or `agentStatus: "needs_attention"`, and star/unstar threads via `conversations_update` (`starred: true`), `conversations_bulk_update` (`operation: "star"`), or `contacts_update`. You can also build an auto-updating "Engaged Leads" stage using `pipelines_create_stage` and `pipelines_update_stage_filter`, or use the built-in "Engaged Leads" inbox view in-app.
14. **Custom auto opt-out phrases:** Beyond default carrier keywords (STOP, UNSUBSCRIBE, CANCEL, END, OPTOUT) and AI opt-out detection, manage account-level custom opt-out keywords/phrases with `opt_out_phrases_list`, `opt_out_phrases_create`, and `opt_out_phrases_delete`.
15. **Proactive low-balance alerts:** `credits_balance_api_get_balance` returns `lowCreditsWarning: true` below the low-balance threshold (default 1,000 SMS credits), `messages_v2_send` flags `lowCreditsWarning: true` when auto-recharge is off, and crossing below threshold emits the `credits.low_balance` webhook plus an email and in-app warning once until topped up.
16. **Credit pack prices are read from the product list, right before buying:** `GET /api/v1/credits/products` and `GET /api/v1/organisation/credits/products` return `unitAmount`, the amount a purchase is charged now, in minor units. An AI credit pack also carries `regularUnitAmount` and `discount` (`percentOff` and `endsAt`, or null); while a discount runs, `unitAmount` is already the discounted amount and `credits` is still the full grant. Never compute a price yourself. Send the `unitAmount` the buyer confirmed as `expectedUnitAmount` on the purchase: an AI pack whose price moved in between is then refused with `409` "price_changed" (the body's `unitAmount` is the price now) and nothing is charged. Use a new `Idempotency-Key` when an AI pack's price or discount changed since the key was first sent (the old key answers `422`).

## Handle errors by status

Every REST error under `/api/v1/*` and `/api/v2/*` returns an `x-request-id` header plus additive body fields: `requestId`, `errorCode`, `shouldRetry`, `retryCondition`, `requiredScope` / `requiredScopes` (on 403), and `bucket` (on 429). Check `shouldRetry`, `errorCode`, and HTTP status before retrying:

| Status | Meaning | Action |
| --- | --- | --- |
| `400` | Validation error (`message` lists failing fields), or a send to a number PitchPrfct has blocked for every account (`errorCode` "platform_blocked") | Fix the arguments; never retry unchanged. On "platform_blocked" do not retry: it is not the account's blocked list, and no API call or tool lifts it. |
| `401` | Missing, invalid, revoked, or expired credential | Refresh OAuth token or verify `x-api-key` header and surface (`sk_` vs `osk_`). Do not loop retries. |
| `402` | Insufficient credits or spend cap reached | Inspect balance via `credits_balance_api_get_balance`. Do not retry until credits or spend cap are replenished. |
| `403` | Missing scope, explicit-only money scope, inactive subscription, org-billed account, or suspended organization | Read `errorCode` ("missing_scope", "scope_must_be_explicit", "subscription_required", "billed_by_organisation", `ORGANISATION_SUSPENDED`) and resolve permissions, billing, or organization status first. |
| `404` | Resource not found | Verify the UUID or numeric ID with the sibling list endpoint. |
| `409` | State or idempotency conflict; for an AI credit pack purchase sent with `expectedUnitAmount`, "price_changed" when the pack no longer costs that amount | Inspect current resource state before retrying. On "price_changed" nothing was charged: confirm the body's `unitAmount` with the buyer, then buy again with it and a new `Idempotency-Key`. |
| `413` | An image for a picture message is over 5 MB (`MEDIA_TOO_LARGE`) | Nothing was stored; send a smaller image. |
| `422` | Domain rule refusal (for example `MESSAGE_NOT_COMPLIANT`, `BRAND_REQUIRED`, or `Idempotency-Key` body mismatch; for an AI credit pack purchase, also a key reused after the pack's price or discount changed) | Read `issues` or `message`, adjust the message or key, and retry. |
| `429` | Rate limit hit (sustained 1,000/min, burst 100/s, or opt-in bucket) | Wait `Retry-After` seconds and retry with bounded jittered backoff. |
| `503` | Coded temporary refusal (for example `COMPLIANCE_UNAVAILABLE`) | Nothing was changed; safe to retry with backoff. |
| `5xx` | Temporary server error | Retry read-only calls with backoff; for writes, reuse the same `Idempotency-Key` or inspect state before re-sending. |

## Completion checklist

Before declaring a PitchPrfct integration complete:

- Confirm every endpoint, HTTP method, and parameter against `https://app.pitchprfct.com/api/docs/openapi.json`.
- Verify all message copy uses single-brace `{firstName}` merge fields and passes `compliance_check`.
- Send SMS only through `POST /api/v2/messages` with a deterministic `Idempotency-Key`.
- Verify webhook handlers validate `x-webhook-signature` against the raw request body and reject stale timestamps.
- Handle `401`, `402`, `403`, `422`, and `429` explicitly without infinite retry loops.
- Log `x-request-id` on failures and never log `x-api-key`, OAuth tokens, or webhook secrets.
