# 01 · Replay poison messages

**Use it when:** the alert *message moved to poison* (`alert-poison-message`) fired, the alert *failed email runs* fired, or a customer says an email never arrived.

**What happened:** the Logic App tried to send an email 5 times and failed every time. It copied the message to queue `notify-poison` and removed it from `notify`. The order itself is safe in table `orders`. Only the email is missing.

**Time:** ~10 min.

## 1. Find the cause first

Replaying before fixing just sends the message back to poison.

1. Logic App `logic-campus-cafe-notify-rk` → **Run history** → open the latest **Failed** run.
2. Find the red step:

   | Red step | Likely cause | Fix |
   |---|---|---|
   | `Parse_JSON` | Message isn't valid JSON (often added in the portal with Base64 on) | Don't replay it. Delete it (step 3.4) |
   | `Get_entity_(V2)` | Order row not found, or Logic App lost **Storage Table Data Reader** | Check the row exists; recheck IAM on the storage account |
   | `HTTP` (send email) | Communication Services down, or Logic App lost **Communication and Email Service Owner** | Check Communication Services → Overview; recheck IAM |
   | Trigger itself | Logic App lost **Storage Queue Data Message Processor** | Recheck IAM on the storage account |

3. Fix it. Wait 5 minutes if you changed a role.

## 2. Make sure the Logic App is on

Logic App → Overview → status **Enabled**. If it's **Disabled**, click **Enable**.

## 3. Replay each message

Storage account `stcampuscaferk` → **Storage browser** → **Queues**.

1. Open `notify-poison` and click the message. Copy its **message text**, e.g. `{"orderId":"…","status":"Preparing","rank":2}`.
2. Open `notify` → **Add message** → paste the text.
3. **Untick "Encode the message body in Base64"** → OK.
4. Back in `notify-poison` → select the same message → **Dequeue** (removes it).

Repeat for every message. Several messages for the same order? Replay them in rank order (1 Accepted, 2 Preparing, 3 Ready).

> The message holds IDs only, never an email address. The Logic App reads the email from the table, so you never handle personal data here.

## Check

- Within ~3 minutes (polling interval), **Run history** shows a green run for each replayed message.
- The customer receives the email.
- `notify-poison` is empty.
- The alert moves to **Resolved** (Monitor → Alerts) on its next evaluation.

Not green? Go back to step 1. The cause isn't fixed yet.
