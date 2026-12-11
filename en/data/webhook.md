---
layout: doc
title: Webhook delivery
description: Send newly saved rows from a dataset to an endpoint and check delivery history.
---

# Webhook delivery

To send new orders to your system as they arrive, create a webhook for the orders dataset. Each time the workflow saves a batch, the extension sends the rows written by that batch, including rows it updated. Enabling a rule does not send earlier collections.

## Create and test a webhook

1. Open the Jiutouchong sidebar, go to **Settings → Webhook delivery**, and click **New webhook**.
2. Enter a **Webhook name** and choose the **Dataset** your workflow writes to. You can choose a dataset named in the workflow before its first collection.
3. Paste the receiver's full HTTP or HTTPS address into **Endpoint URL**. If it redirects, enter the final address.
4. Under **Fields to send**, the default is **All data fields**. To send only the order number and amount, for example, select **Choose fields to send** and check those two dataset columns. Select at least one column in this mode.
5. If the receiver verifies signatures, click **Set signing secret**. Enter the agreed secret, preserving any line breaks. Click **Send test**, check the reply in the form, and ask the receiver to confirm the sample arrived.
6. **Enable webhook** is on by default. Click **Save**, then run a workflow that writes to this dataset to check the first real delivery.

**Only want certain columns, but the list is empty?** Before the first collection, keep **All data fields** selected, turn off **Enable webhook**, and save. Run the collection once to populate the dataset columns. On the rule card, click **Edit**, select the columns, turn the rule on, and save. The next batch written to the dataset will use your selection.

## Manage webhooks and troubleshoot deliveries

Open **Delivery history** on the rule card. It shows the 30 most recently updated deliveries. Filter by status or search by delivery ID. Test results appear in the form where you clicked **Send test**.

| What you see | What to do |
| --- | --- |
| Waiting for data | Check that your workflow writes to the dataset selected in this rule, then run it once. |
| Waiting to retry | The extension has scheduled another attempt. After the receiver recovers, look up the batch by delivery ID. |
| Delivery failed | In **Delivery history**, find the failed delivery and read the error or HTTP status code shown in its row. After fixing the receiver, click **Retry** if the entry offers it. If you changed the endpoint, secret, dataset, or fields, collect a fresh batch to test the new settings. |

**Pause sending.** Turn off **Enable webhook** on the rule card. When you turn it back on, batches already queued before the pause can resume.

**Clear delivery history.** Open **Delivery history → Clear delivery history**, check the total, and click **Confirm clear**. This clears every delivered or failed entry for this rule, including entries outside the current filter or the latest 30. Pending retries continue. Once you clear a failed entry, you can no longer retry that batch from history.

**Delete a rule.** Click **Delete** next to **Edit** on the rule card and confirm. This removes the configuration and its delivery records. Collected data stays available in **Storage**.

## Signatures and repeat deliveries

When a secret is configured, the extension signs the raw request body with HMAC-SHA256 and sends the result in the `X-Webhook-Signature` HTTP header. The receiver verifies the signature with the same secret and the original body bytes. The header value consists of `sha256=` followed by the hexadecimal digest. Leaving the secret blank sends an unsigned request.

Automatic and manual retries keep the same `X-Webhook-Delivery-Id`. The receiver can use this ID to recognize a repeated delivery and process it once. The next batch gets a new delivery ID.

### Verify signatures in a Node.js receiver {#verify-signature}

Keep the raw request body as a `Buffer`. Read `X-Webhook-Signature` and call this function before parsing the JSON. Use the same secret configured in the extension, for example from the receiver's `WEBHOOK_SECRET` environment variable.

```js
import { createHmac, timingSafeEqual } from 'node:crypto'

export function verifyWebhookSignature(rawBody, signature, secret) {
  if (!secret || typeof signature !== 'string') return false

  const digest = createHmac('sha256', secret).update(rawBody).digest('hex')
  const expected = Buffer.from(`sha256=${digest}`, 'utf8')
  const received = Buffer.from(signature, 'utf8')

  return received.length === expected.length && timingSafeEqual(received, expected)
}
```

In a native Node.js HTTP server, read the signature from `req.headers['x-webhook-signature']`. Return `401` if verification returns `false`. Parse and process the body after it returns `true`. Use **Send test** to confirm the receiver has the original bytes. Formatting or reserializing the JSON changes the bytes used for verification. [Node.js crypto module](https://nodejs.org/api/crypto.html#cryptotimingsafeequala-b)
