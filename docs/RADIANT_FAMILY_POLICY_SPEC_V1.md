# Radiant Family Shared Assistant — Policy Spec v1

## 1) Identity & Access

## 1.1 Approved contacts registry
```yaml
approved_contacts:
  - id: redact_primary
    channel: imessage
    handle: "+1XXXXXXXXXX"
    role: owner
    trust: high
  - id: spouse_primary
    channel: imessage
    handle: "+1YYYYYYYYYY"
    role: spouse
    trust: high
```

Rules:
- Default deny for any unrecognized contact.
- Household group thread is only trusted if all participants map to approved contacts.
- Children/minors are explicitly excluded in v1.

## 1.2 Actor classes
- `owner` — full household control
- `spouse` — full household ops control
- `guest` — none (disabled in v1)

---

## 2) Memory Partitioning

```yaml
memory_partitions:
  household_shared:
    readable_by: [owner, spouse, coordinator]
    writable_by: [coordinator, edgedancer]
  user_owner_private:
    readable_by: [owner, coordinator]
    writable_by: [coordinator]
  user_spouse_private:
    readable_by: [spouse, coordinator]
    writable_by: [coordinator]
```

Rules:
- No cross-private reads without explicit request.
- Shared partition only stores operational household facts.

---

## 3) Risk Tiers and Gates

- **L0:** Read/plan/parse -> autonomous
- **L1:** Bounded writes (notes/reminders/drafts) -> autonomous + trace required
- **L2:** Calendar commits + cross-user notifications -> confirmation gate
- **L3:** Money, account changes, public posting -> blocked unless explicit approval token

Required trace fields:
- `run_id`, `actor_id`, `role`, `risk_tier`, `action`, `target`, `decision`, `timestamp`

---

## 4) Confidence Thresholds

Calendar extraction confidence:
- `>= 0.90` and complete datetime/location -> one-tap confirm prompt
- `0.70-0.89` -> structured clarification required
- `< 0.70` -> do not create event; ask for manual details

Meal recommendation confidence:
- Requires all allergy constraints resolved before publishing final weekly plan.

---

## 5) Group iMessage Mode (Notification Stream)

Group mode policy:
- Purpose-built household ops feed (not general conversation).
- Max routine outbound cadence: 2 summaries/day + urgent exceptions.
- Quiet hours default: 21:30-08:00 local (except urgent calendar alerts).

Allowed message classes:
1) Weekly meal + shopping summary
2) Calendar event confirmations and updates
3) Shared checklist updates
4) Weekly household KPI snapshot

Disallowed in group stream:
- exploratory analysis dumps
- repetitive reminders within cooldown window
- unrelated assistant chatter

---

## 6) Core Workflows

## 6.1 Meal Planning
Inputs:
- likes/dislikes/allergies
- schedule constraints
- pantry leftovers (manual note)

Outputs:
- weekly plan
- canonical shopping note update
- daily fallback meal prompt

## 6.2 Calendar Capture
Inputs:
- text command or invite screenshot

Flow:
- parse -> confidence score -> confirmation -> create shared event -> notify both

## 6.3 Shared Notes
- Canonical note IDs mapped for shopping + checklists + household ops
- overwrite/delete actions require explicit confirmation

---

## 7) Configuration Variables (Templating)

```yaml
vars:
  household_name: "Redact Household"
  timezone: "America/New_York"
  quiet_hours: "21:30-08:00"
  calendar_id_shared: "<calendar-id>"
  notes:
    shopping_note_id: "<note-id>"
    chores_note_id: "<note-id>"
  channels:
    dm_owner: "<imessage-owner>"
    dm_spouse: "<imessage-spouse>"
    group_household: "<imessage-group-id>"
```

---

## 8) Governance Non-Negotiables

- Coordinator (Wit) remains final authority.
- Outbound/public communications remain coordinator-only.
- New code may be authored autonomously; execution requires explicit human review/approval.
- All policy changes require changelog entry + effective date.
