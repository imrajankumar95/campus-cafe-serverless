# 02 · Staff keys

**Use it when:** a new staff member needs to move orders forward, or someone leaves or a key leaks.

**Background:** the staff route `PUT /api/orders/{orderId}/status` needs a **function key** in the `x-functions-key` header. No key → `401`. Customers never need a key.

**Rule:** one key **per person**, scoped to **this one function**. Then you can remove one person without touching anyone else, and the key can't call anything else.

**Time:** ~5 min.

> **Security:** a key works like a password. Never commit it, paste it in chat, put it in `frontend/`, or show it in a screenshot or video. Send it to the person through a private channel.

## Add a staff member

1. Function App `func-campus-cafe-rk` → **Functions** → `update_order_status`.
2. **Function Keys** → **+ New function key**.
3. Name: `staff-<firstname>` (e.g. `staff-alex`). Leave the value empty so Azure generates it → **OK**.
4. Click **Show value**, copy it, send it to the person privately.

**Check:** the person runs (or you run with their key):

```bash
curl -X PUT "https://<api-host>/api/orders/<orderId>/status" \
  -H "x-functions-key: $KEY" -H "Content-Type: application/json" \
  -d '{"status":"Preparing"}'
```

Expect `200` (or `409` if the order isn't at the right step). **Not** `401`.

## Remove a staff member (or a leaked key)

1. Function App → **Functions** → `update_order_status` → **Function Keys**.
2. Find `staff-<firstname>` → **Delete**.

Leaked key but the person stays? Delete it and create a new one with the same name (new value).

**Check:** the same `curl` with the old key now returns **`401`**. Other staff keys still work.

## Don't

- Don't share the **host keys** (`default`, `_master`) on the **App keys** page. They work on every function. Keep them for admin use only.
- Don't create keys with a value you typed yourself. Let Azure generate them.
