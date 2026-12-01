# Amazon EventBridge: Custom Event Buses, Archives, and Metrics: Study Notes

Source: [Understanding Amazon EventBridge Event Bus Architecture](https://youtu.be/Svs2EVPGXgs), channel **StratusGrid** (an AWS consulting partner), presenter Trevor Sullivan, published 2024-06-10, 35:12. (First drafted from YouTube's Arabic auto-translated captions by mistake — the fetch tool defaults to whatever transcript track it finds first rather than preferring English — then rewritten against the actual English transcript; the substance held up, but quotes below are now the presenter's own words.)

This is the 11th note in this folder. It covers the same core EventBridge architecture as [note 01](01_EventBridge_Rules_Deep_Dive_Study_Notes.md) (event source → event bus → rule → target) and the same rule/target mechanics as notes 01–10, so rather than re-deriving all of that, these notes focus tightly on what this video adds that the other ten don't:

1. The full **custom event bus creation** dialog: KMS encryption choice, a resource-based policy, and an **archive** created inline with the bus.
2. The event bus's own **built-in CloudWatch metrics** (distinct from rule-level metrics).
3. A single rule with **two different target types at once** (SQS *and* a Step Functions state machine) receiving the identical, untransformed event — and hitting the real 5-target cap live in the console.

What was checked:
- Archive/replay mechanics (retention, event pattern filtering, encryption) against AWS's [Creating event archives](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-archive-event.html) and [Creating an event bus](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-create-event-bus.html) pages.
- Every CloudWatch metric name against AWS's [Monitoring Amazon EventBridge](https://docs.aws.amazon.com/eventbridge/latest/userguide/eventbridge-monitoring-cloudwatch-metrics.html) page — the video describes several metrics informally (e.g. "successful invocation attempts"), and this note maps each to its exact, correctly-cased metric name.
- The SQS resource-policy auto-add behavior the video shows is the same mechanism already built and analyzed in depth in [note 07](07_EventBridge_S3_Event_Notifications_Study_Notes.md); not re-verified independently here, just cross-referenced.
- Nothing was run against a live AWS account; the CLI section (section 6) reproduces the console steps but wasn't executed.

---

## Contents

1. [What's new here vs. notes 01–10](#1-whats-new-here-vs-notes-0110)
2. [Creating a custom event bus](#2-creating-a-custom-event-bus)
3. [Archive and replay](#3-archive-and-replay)
4. [Built-in CloudWatch metrics, correctly named](#4-built-in-cloudwatch-metrics-correctly-named)
5. [One rule, two targets: SQS and Step Functions together](#5-one-rule-two-targets-sqs-and-step-functions-together)
6. [Same setup with the AWS CLI](#6-same-setup-with-the-aws-cli)
7. [Gotchas](#7-gotchas)
8. [What has changed since the video](#8-what-has-changed-since-the-video)
9. [Cheat sheet](#9-cheat-sheet)
10. [Review questions](#10-review-questions)

---

## 1. What's new here vs. notes 01–10

| Topic | Already covered | This note |
|---|---|---|
| Event pattern operators (prefix, numeric, anything-but, etc.) | [Note 01](01_EventBridge_Rules_Deep_Dive_Study_Notes.md) section 4 | Not repeated — the video's prefix-match demo is just one instance of what note 01 catalogs fully |
| Rule → Step Functions target | [Note 02](02_EventBridge_Integrating_With_Step_Functions_Study_Notes.md), [note 03](03_EventBridge_Trigger_Step_Function_Event_Study_Notes.md) | Only new here: this target is added *alongside* an SQS target on the **same rule**, which none of those notes do |
| SQS as a rule target, resource policy | [Note 07](07_EventBridge_S3_Event_Notifications_Study_Notes.md) | Cross-referenced, not rebuilt |
| Custom event bus creation (full dialog: KMS, policy, archive, logging, schema discovery) | Not covered anywhere else in this folder | **New — section 2** |
| Archive & replay | Not covered anywhere else in this folder | **New — section 3** |
| Event-bus-level CloudWatch metrics | Not covered anywhere else in this folder | **New — section 4** |
| Hitting the real 5-targets-per-rule limit live in the console | Stated as a fact in note 01/02 | **New — confirmed hands-on here, section 5** |

---

## 2. Creating a custom event bus

The video creates a bus named `stratusgrid-trevor-usw1` and walks through every field in the console's **Create event bus** dialog (confirmed against AWS's current docs — the dialog has grown a little since this video, see section 8):

| Field | Video's choice | What it actually controls |
|---|---|---|
| **Name** | `stratusgrid-trevor-usw1` | Unique per account/Region; can't be changed later |
| **Encryption** | AWS owned key (default) | Either an AWS-managed key shared across many accounts, or a **customer managed KMS key** you control. A customer managed key **disables Schema Discovery** on that bus — a real trade-off the video doesn't mention. |
| **Resource-based policy** | Skipped (left default) | Grants other AWS accounts/principals permission to call `PutEvents` against *this* bus — this is how cross-account event ingestion works, separate from the per-target resource policies covered in note 07 |
| **Archive** | Not enabled inline (built separately later — see section 3) | Can be turned on at bus-creation time, with an **indefinite retention, no-filter** archive by default |
| **Tags** | `owner = Trevor Sullivan` | Plain resource tagging, no EventBridge-specific behavior |

A default event bus already exists per account per Region (as established in note 01); creating a custom bus is purely additive — it doesn't replace or compete with the default bus for AWS-service-generated events (EC2 state changes, GuardDuty findings, etc. still land on the default bus automatically).

---

## 3. Archive and replay

The video names this feature but doesn't build it ("[archives let you] create a sliding window for captured events, then replay those archived events back onto the event bus again"). Verified against AWS's own archive docs:

| Property | Detail |
|---|---|
| **What's captured** | Every event sent to the **source event bus** the archive is attached to, by default — or only events matching an **event pattern** you specify, same JSON pattern syntax as a rule (note 01) |
| **Retention** | **Indefinite**, or a set number of days after which EventBridge deletes archived events automatically |
| **Encryption** | Its own KMS key choice, independent of the bus's — AWS explicitly recommends using a customer managed key for the archive if the source bus also uses one |
| **Replay** | A separate operation that re-sends archived events, within a chosen time range, back onto the bus as if they'd just arrived — they get evaluated against whatever rules exist **at replay time**, not the rules that existed when they were originally archived |
| **Verifying it's working** | `DescribeArchive`'s `EventCount` field — if it's `0`, nothing has landed in the archive yet |

The practical use case AWS gives: recovering from a bug in a target's processing logic by fixing the bug, then replaying the affected time window instead of needing the original producer to resend everything.

---

## 4. Built-in CloudWatch metrics, correctly named

The video shows the event bus's **Monitoring** tab and narrates several metrics informally. Here's each one mapped to its real CloudWatch metric name (namespace `AWS/Events`), confirmed against AWS's metrics reference:

| Video says | Real metric name | What it measures |
|---|---|---|
| "One PutEvents API call" | `PutEventsApproximateCallCount` | Received `PutEvents` requests (approximate — see gotcha below) |
| "Failed events" | `PutEventsApproximateFailedCount` / `PutEventsFailedEntriesCount` | Failed requests vs. failed individual entries within a batched request — these are different counts |
| "Latency" | `PutEventsLatency` | Time per `PutEvents` request, in milliseconds |
| "Average request size ~142 bytes" | `PutEventsRequestSize` | Size of the `PutEvents` request, in bytes |
| "Successful invocation attempts" | `SuccessfulInvocationAttempts` | Times a target was successfully invoked (dimensioned by `EventBusName`/`RuleName`) |
| (not shown, but implied) | `Invocations`, `FailedInvocations`, `MatchedEvents`, `TriggeredRules` | Target invocations (success+failure combined), permanently failed invocations, events that matched a rule, and rules that ran and matched at least once |

**Gotcha the video doesn't mention:** AWS documents these metrics as **best-effort**. "The completeness and timeliness of metrics are not guaranteed... They are not meant to be a complete accounting of all operations." Don't build a billing reconciliation or an exactly-once audit trail on top of these metrics — use CloudTrail or the archive (section 3) for that instead.

---

## 5. One rule, two targets: SQS and Step Functions together

This is the one genuinely new hands-on sequence in this video relative to the rest of this folder.

```mermaid
flowchart LR
    APP([Test event<br/>source: stratusgrid.trevor]) --> BUS[(Custom event bus)]
    BUS --> RULE{Rule: source prefix<br/>= stratusgrid}
    RULE -->|Target 1| SQS[(SQS queue)]
    RULE -->|Target 2| SF[Step Functions<br/>state machine<br/>Pass state only]
    RULE -.->|rejected after target 5| CAP(["6th target:<br/>blocked by the console"])
```

1. **Target 1** (built first): the SQS queue `stratus-grid-test-events`. Creating the rule through the console auto-adds a second statement to the queue's access policy, granting this specific rule's ARN `sqs:SendMessage` — the exact mechanism note 07 already dissected in depth for SNS/S3.
2. **Target 2** (added to the *same* rule afterward): a trivial Step Functions state machine with a single `Pass` state named "Inspect EventBridge event" that does nothing but accept the input. EventBridge creates an IAM execution role for the rule automatically when you let the console do it.
3. **The video clicks "Add target" past five** to confirm the limit directly: the console refuses a sixth target on one rule, consistent with the documented 5-targets-per-rule cap (note 01/02).
4. **Verification:** the exact same event — both the fields entered and the ones EventBridge fills in automatically (`id` as a UUID, `account`, `region`, `time` in UTC, `version` defaulting to `0`) — shows up unmodified in both the SQS message body and as the Step Functions execution's input. Both targets were configured with **"Matched events"** (pass the whole event through), not an input transformer, so there's no transformation to compare against.

---

## 6. Same setup with the AWS CLI

Not run against a live account; reproduces the console steps above.

```bash
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
REGION=$(aws configure get region)
BUS_NAME=stratusgrid-trevor-usw1

# --- Custom event bus (AWS owned key, the video's default choice) ---
BUS_ARN=$(aws events create-event-bus --name "$BUS_NAME" --query EventBusArn --output text)

# --- Archive: indefinite retention, no filter -- the defaults when created alongside a bus ---
aws events create-archive --archive-name "${BUS_NAME}-archive" \
  --event-source-arn "$BUS_ARN" --description "Default archive, no retention limit, no filter"

# --- The rule, on the custom bus, matching any source starting with "stratusgrid" ---
aws events put-rule --name EventBridgeCheck --event-bus-name "$BUS_NAME" \
  --event-pattern '{"source": [{"prefix": "stratusgrid"}]}'
RULE_ARN=$(aws events describe-rule --name EventBridgeCheck --event-bus-name "$BUS_NAME" \
  --query Arn --output text)

# --- Target 1: SQS, with the resource policy EventBridge needs (see note 07 for the full breakdown) ---
QUEUE_URL=$(aws sqs create-queue --queue-name stratus-grid-test-events --query QueueUrl --output text)
QUEUE_ARN=$(aws sqs get-queue-attributes --queue-url "$QUEUE_URL" \
  --attribute-names QueueArn --query Attributes.QueueArn --output text)
cat > sqs-policy-statement.json <<EOF
{
  "Sid": "AllowEventBridgeToSendMessages",
  "Effect": "Allow",
  "Principal": { "Service": "events.amazonaws.com" },
  "Action": "sqs:SendMessage",
  "Resource": "$QUEUE_ARN",
  "Condition": { "ArnEquals": { "aws:SourceArn": "$RULE_ARN" } }
}
EOF
# Merge into the queue's policy as shown in note 07's CLI section, then:
aws events put-targets --rule EventBridgeCheck --event-bus-name "$BUS_NAME" \
  --targets "Id=1,Arn=$QUEUE_ARN"

# --- Target 2: the same rule, now also targeting a Step Functions state machine ---
SM_ARN=$(aws stepfunctions create-state-machine --name EventBridgeCheckSM \
  --definition '{"StartAt":"CheckEventBridgeEvent","States":{"CheckEventBridgeEvent":{"Type":"Pass","End":true}}}' \
  --role-arn "arn:aws:iam::${ACCOUNT_ID}:role/EventBridgeCheckSMRole" \
  --query stateMachineArn --output text)
aws events put-targets --rule EventBridgeCheck --event-bus-name "$BUS_NAME" \
  --targets "Id=1,Arn=$QUEUE_ARN" "Id=2,Arn=$SM_ARN,RoleArn=arn:aws:iam::${ACCOUNT_ID}:role/EventBridgeInvokeSFNRole"

# --- Try it ---
aws events put-events --entries '[{
  "EventBusName": "'"$BUS_NAME"'",
  "Source": "stratusgrid.trevor",
  "DetailType": "Hello from StratusGrid",
  "Detail": "{\"firstName\": \"Trevor\", \"lastName\": \"Sullivan\"}"
}]'

# --- Clean up ---
aws events remove-targets --rule EventBridgeCheck --event-bus-name "$BUS_NAME" --ids 1 2
aws events delete-rule --name EventBridgeCheck --event-bus-name "$BUS_NAME"
aws stepfunctions delete-state-machine --state-machine-arn "$SM_ARN"
aws sqs delete-queue --queue-url "$QUEUE_URL"
aws events delete-archive --archive-name "${BUS_NAME}-archive"
aws events delete-event-bus --name "$BUS_NAME"
```

---

## 7. Gotchas

1. **CloudWatch metrics for EventBridge are best-effort**, not a guaranteed complete record — don't rely on them for billing reconciliation or exact auditing.
2. **A customer managed KMS key on a bus disables Schema Discovery** on that bus. The video doesn't choose a customer managed key, so it doesn't hit this, but it's a real trade-off if you do.
3. **An archive created alongside a new bus has no retention limit and no filter by default.** If you want either, you must update the archive after creating it, or create the archive as a separate step with those settings from the start.
4. **Replayed events are evaluated against the rules that exist at replay time**, not the rules that existed when the event was originally archived. If you've since changed or deleted a rule, a replay can behave differently than the original delivery did.
5. **Five targets per rule is a hard, enforced limit** — confirmed directly in the video by the console refusing a sixth, not just documented.
6. **The console wires the SQS resource-based policy automatically**; the CLI does not (same gotcha as note 07, repeated here because it applies to every target type this way, not just SQS).
7. **A custom bus doesn't divert AWS-service events away from the default bus.** EC2/GuardDuty/etc. events still land on the account's default bus regardless of how many custom buses you create.

---

## 8. What has changed since the video

| Then (June 2024, per this video) | Now |
|---|---|
| Create-event-bus dialog: name, encryption, resource policy, archive, tags | Current docs also show a **Logs** section (CloudWatch Logs by default, `ERROR` level) and a **schema discovery** toggle in the same dialog — either added since this video or simply not shown on screen |
| This whole bus/rule/target model | AWS's current docs now label this the **"Custom Event Bus - Classic"** model, distinct from a newer subscriber-based **Custom Event Bus** — this video's entire walkthrough is the Classic model, which remains fully supported |
| EventBridge metrics namespace `AWS/Events` | The newer Custom Event Bus publishes its own metrics under a *different* namespace, `AWS/EventsV2` — don't assume the metric names in section 4 apply there |

---

## 9. Cheat sheet

```
Custom bus      : additive to the default bus, doesn't steal AWS-service events away from it
  Encryption    : AWS owned key (default) | customer managed KMS key (disables Schema Discovery)
  Resource pol. : grants OTHER ACCOUNTS permission to PutEvents to this bus (cross-account ingestion)
  Archive       : inline-created = indefinite retention, no filter, by default
Archive/Replay  : archive = event pattern filter + retention (days or indefinite) + its own KMS key
                  replay = re-sends archived events onto the bus; evaluated against CURRENT rules
Metrics (AWS/Events, bus+rule dimensioned):
  PutEventsApproximateCallCount / ApproximateFailedCount / ApproximateSuccessCount
  PutEventsLatency (ms) | PutEventsRequestSize (bytes) | PutEventsEntriesCount/FailedEntriesCount
  Invocations | FailedInvocations | SuccessfulInvocationAttempts | MatchedEvents | TriggeredRules
  -> best-effort delivery; not a complete/guaranteed record
Targets         : up to 5 per rule, hard enforced; one rule CAN fan out to SQS + Step Functions +
                  3 more simultaneously, each receiving the identical matched event
Resource policy : console auto-adds the per-target statement (e.g. SQS sqs:SendMessage);
                  CLI/IaC must add it yourself
Classic vs new  : this video = "Custom Event Bus - Classic" (AWS/Events metrics);
                  newer Custom Event Bus model uses AWS/EventsV2 instead
```

---

## 10. Review questions

<details>
<summary>1. Does creating a custom event bus stop AWS services from sending events to the default bus?</summary>

No. The default event bus keeps receiving AWS-service-generated events (EC2 state changes, GuardDuty findings, etc.) automatically regardless of how many custom buses exist. A custom bus is purely additive, for your own application's events.
</details>

<details>
<summary>2. What's the trade-off of choosing a customer managed KMS key for a custom event bus?</summary>

You get full control over the encryption key, but Schema Discovery becomes unavailable on that bus — it's only supported with the AWS owned key.
</details>

<details>
<summary>3. An archive is created at the same time as a new event bus. What retention and filtering does it get by default, and can that be changed later?</summary>

Indefinite retention and no event pattern filter — capturing everything sent to the bus, forever, by default. Both can be changed after the archive is created, just not during that inline creation step.
</details>

<details>
<summary>4. You replay an archive of events from last month. Against which rules do the replayed events get evaluated — the rules that existed last month, or the rules that exist today?</summary>

Today's rules. Replay re-delivers the archived events onto the bus as if they just arrived, so they're matched against whatever rules are currently configured, not whatever existed when they were originally archived.
</details>

<details>
<summary>5. The video narrates "one PutEvents API call" and "average request size 142 bytes" from the bus's Monitoring tab. Name the real CloudWatch metrics behind each.</summary>

`PutEventsApproximateCallCount` for the call count, and `PutEventsRequestSize` for the request size (in bytes).
</details>

<details>
<summary>6. Can you treat EventBridge's CloudWatch metrics as a complete, guaranteed record of every event processed?</summary>

No — AWS documents them as delivered on a best-effort basis. A data point can be delayed or not delivered at all; use CloudTrail or an archive if you need a complete accounting.
</details>

<details>
<summary>7. A rule already has five targets configured. What happens when you try to add a sixth in the console?</summary>

The console blocks it — five targets per rule is a hard, enforced limit, demonstrated directly in the video by hitting it.
</details>

<details>
<summary>8. When a single rule targets both an SQS queue and a Step Functions state machine with "Matched events" (no input transformer) on both, do the two targets receive different payloads?</summary>

No — both receive the identical event, exactly as EventBridge constructed it (including the auto-filled `id`, `account`, `region`, `time`, and `version` fields), with no transformation applied to either.
</details>

<details>
<summary>9. Who has to add the resource-based policy statement that lets EventBridge send messages to an SQS target — you, or AWS automatically?</summary>

The console adds it automatically when you create the rule and target through the AWS Management Console. If you build the same rule via the CLI or infrastructure as code, you must add that policy statement yourself (see note 07 for the exact statement).
</details>

<details>
<summary>10. What does AWS now call the bus/rule/target model this entire video demonstrates, and why does it matter?</summary>

"Custom Event Bus - Classic" — AWS has since introduced a separate, subscriber-based Custom Event Bus model that publishes metrics under a different CloudWatch namespace (`AWS/EventsV2` instead of `AWS/Events`). The Classic model this video uses remains fully supported, but the metric names in section 4 are specific to it.
</details>
