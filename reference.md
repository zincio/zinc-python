# Reference
## Orders
<details><summary><code>client.orders.<a href="src/zinc/orders/client.py">validate_bulk_upload</a>(...) -> BulkValidateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Dry-run a CSV upload: validate every row and report estimated spend.

No orders are placed. Use this to show the confirmation preview before
calling POST /orders/bulk.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.orders.validate_bulk_upload()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `BulkUploadRequest` 
    
</dd>
</dl>

<dl>
<dd>

**authorization:** `typing.Optional[str]` — Your API key, as `Bearer YOUR_API_KEY`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.orders.<a href="src/zinc/orders/client.py">list_bulk_uploads</a>(...) -> BulkBatchListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List the current user's bulk-upload batches, newest first.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.orders.list_bulk_uploads()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Number of batches to return
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Number of batches to skip
    
</dd>
</dl>

<dl>
<dd>

**authorization:** `typing.Optional[str]` — Your API key, as `Bearer YOUR_API_KEY`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.orders.<a href="src/zinc/orders/client.py">create_bulk_upload</a>(...) -> BulkBatchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a bulk-upload batch and place its rows asynchronously.

The 201 returns the batch before its rows are placed; each row becomes an
order that is placed asynchronously like any POST /orders order. Poll
GET /orders/bulk/{batch_id} for per-row results and live order statuses.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.orders.create_bulk_upload()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `BulkUploadRequest` 
    
</dd>
</dl>

<dl>
<dd>

**authorization:** `typing.Optional[str]` — Your API key, as `Bearer YOUR_API_KEY`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.orders.<a href="src/zinc/orders/client.py">get_bulk_upload</a>(...) -> BulkBatchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a batch with per-row results and live order statuses.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.orders.get_bulk_upload(
    batch_id="batch_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**batch_id:** `str` — Bulk-upload batch ID.
    
</dd>
</dl>

<dl>
<dd>

**authorization:** `typing.Optional[str]` — Your API key, as `Bearer YOUR_API_KEY`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.orders.<a href="src/zinc/orders/client.py">download_bulk_results</a>(...) -> str</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Download the batch results as a CSV (status + echoed custom columns).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.orders.download_bulk_results(
    batch_id="batch_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**batch_id:** `str` — Bulk-upload batch ID.
    
</dd>
</dl>

<dl>
<dd>

**authorization:** `typing.Optional[str]` — Your API key, as `Bearer YOUR_API_KEY`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.orders.<a href="src/zinc/orders/client.py">list_orders</a>(...) -> OrderListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a list of orders for the current user
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.orders.list_orders()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Number of orders to return
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Number of orders to skip
    
</dd>
</dl>

<dl>
<dd>

**order_id:** `typing.Optional[str]` — Filter by order ID (partial match)
    
</dd>
</dl>

<dl>
<dd>

**search:** `typing.Optional[str]` — Partial match on order ID OR tracking number
    
</dd>
</dl>

<dl>
<dd>

**merchant_order_id:** `typing.Optional[str]` — Filter by the retailer's own order number (e.g. an Amazon `113-…` ID), matched exactly against any of the order's order-placing jobs. Exact, not partial — dashes in the term are matched both as typed and stripped.
    
</dd>
</dl>

<dl>
<dd>

**shipping_name:** `typing.Optional[str]` — Filter by the shipping recipient's name, matched as a case-insensitive substring of `first_name last_name`.
    
</dd>
</dl>

<dl>
<dd>

**status_filter:** `typing.Optional[str]` — Filter by order status; comma-separate to match any of several. `delivered` matches placed orders whose items have all been delivered.
    
</dd>
</dl>

<dl>
<dd>

**hide_failed_and_cancelled:** `typing.Optional[bool]` — Exclude `order_failed`, `cancelled`, and `cancelled_by_retailer` orders. ANDed with `status_filter`, so combining it with one of those statuses returns nothing.
    
</dd>
</dl>

<dl>
<dd>

**tracking_status:** `typing.Optional[str]` — Filter to orders having at least one tracking number with this status
    
</dd>
</dl>

<dl>
<dd>

**has_tracking:** `typing.Optional[bool]` — If true, only orders with at least one tracking number; if false, only orders with none
    
</dd>
</dl>

<dl>
<dd>

**return_status:** `typing.Optional[str]` — Filter by return-request status. `open` → orders with at least one open return. `closed` → orders with at least one approved or denied return. Omit for no filter.
    
</dd>
</dl>

<dl>
<dd>

**created_after:** `typing.Optional[datetime.datetime]` — Only orders created at/after this instant (inclusive)
    
</dd>
</dl>

<dl>
<dd>

**created_before:** `typing.Optional[datetime.datetime]` — Only orders created before this instant (exclusive)
    
</dd>
</dl>

<dl>
<dd>

**metadata_key:** `typing.Optional[str]` — Top-level `metadata` key to match, e.g. `po_number`. Must be sent together with `metadata_value`. Nested paths are not supported.
    
</dd>
</dl>

<dl>
<dd>

**metadata_value:** `typing.Optional[str]` — Exact value `metadata_key` must equal. Matching is exact, not partial, and case-sensitive. Must be sent together with `metadata_key`.
    
</dd>
</dl>

<dl>
<dd>

**user_email:** `typing.Optional[str]` — Filter to orders placed by one org teammate, matched as a case-insensitive substring of their email. Only ever narrows within the caller's organization; a solo user can only match their own address.
    
</dd>
</dl>

<dl>
<dd>

**include:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Optional expansions. `tracking_events` embeds the full carrier checkpoint timeline (and latest status) on each tracking number; omitted by default to keep list payloads small.
    
</dd>
</dl>

<dl>
<dd>

**authorization:** `typing.Optional[str]` — Your API key, as `Bearer YOUR_API_KEY`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.orders.<a href="src/zinc/orders/client.py">create_order</a>(...) -> OrderResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Posts an order to a queue for processing

**Placement is asynchronous.** A 201 means the order was accepted and queued, not that the retailer order exists: the returned order is normally `pending`, with an empty `job_result` and `merchant_order_ids`. A worker then places it at the retailer, which usually takes a few minutes. Learn the outcome either by polling GET /orders/{order_id} (linked from this response) until `status` is no longer `pending` or `in_progress` — `order_placed`, `order_failed`, or `cancelled` — or by registering a URL with PUT /webhooks/endpoint and waiting for `order.placed` or `order.failed`. To retry safely after a timeout, send an `Idempotency-Key` and resend the same value.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient, OrderProduct
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.orders.create_order(
    products=[
        OrderProduct(
            url="https://www.amazon.com/dp/B07JGBW826",
        )
    ],
    max_price=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**products:** `typing.List[OrderProduct]` — Products to buy in this order. At least one.
    
</dd>
</dl>

<dl>
<dd>

**max_price:** `int` — Maximum price (in cents) allowed for an order before it is finalized.
    
</dd>
</dl>

<dl>
<dd>

**idempotency_key_header:** `typing.Optional[str]` — Optional key (max 36 characters) that makes this request safe to retry after a timeout or dropped connection. Equivalent to the `idempotency_key` body field: send either one, or both with the same value. A header and body field that differ are rejected with 400 before anything is created or charged. Use a fresh unique value (e.g. a UUID) for each distinct order, and the same value when retrying that order. Keys never expire. Keys are scoped to your account. The first request with a key creates the order; a later request with the same key creates no second order and charges nothing, whatever its body says, and answers 409 `already_exists` with the original order's id in `error.details.order_id` — read it with GET /orders/{order_id}. `order_id` is absent when the two requests arrived concurrently, or when the key was already used for a different `payment.mode=card` basket; either way the key is spent, so use a new one for a new order. A `payment.mode=card` order whose payment page is still open answers with its original 402 instead.
    
</dd>
</dl>

<dl>
<dd>

**authorization:** `typing.Optional[str]` — Your API key, as `Bearer YOUR_API_KEY`.
    
</dd>
</dl>

<dl>
<dd>

**shipping_address:** `typing.Optional[Address]` — Where to ship. Required for wallet and Connect orders.
    
</dd>
</dl>

<dl>
<dd>

**idempotency_key:** `typing.Optional[str]` — Optional idempotency key to prevent duplicate orders. If not provided, one will be generated.
    
</dd>
</dl>

<dl>
<dd>

**retailer_credentials_id:** `typing.Optional[str]` — Optional short ID (e.g. 'zn_acct_XXXXXXXX') of one of your own saved retailer accounts to place this order on. The item is then paid for by the payment method saved on that account, and your wallet is charged the API fee only — so the balance needed to place the order is the fee, not max_price + fee. Omit it and the order is placed on a Zinc account and funded from your wallet; Zinc never substitutes one of your saved accounts, so send this field on every order that has to run on yours.
    
</dd>
</dl>

<dl>
<dd>

**metadata:** `typing.Optional[typing.Dict[str, typing.Any]]` — Optional metadata to attach to the order. Can contain arbitrary key-value pairs.
    
</dd>
</dl>

<dl>
<dd>

**po_number:** `typing.Optional[str]` — Optional purchase order number for the order.
    
</dd>
</dl>

<dl>
<dd>

**max_delivery_days:** `typing.Optional[int]` — Latest acceptable delivery, in calendar days from when Zinc places the order at the retailer: the order is placed only if the retailer's delivery estimate at checkout is at most this many days out, and otherwise fails with `delivery_date_exceeded` (with the estimated date in the message) before anything is placed or charged. Outside Amazon Business, a checkout that shows no delivery date fails the same way. Counted in UTC. Omit or send null for no limit. Orders placed through Zinc API v1 apply it as a ceiling on the seller's handling days instead.
    
</dd>
</dl>

<dl>
<dd>

**max_delivery_date:** `typing.Optional[datetime.date]` — Latest acceptable delivery day, as an ISO date (`2026-12-22`): like `max_delivery_days`, but a fixed day, so an order that waits in the queue keeps the same deadline. Must not be in the past (UTC). When both are sent, the earlier limit applies. Orders placed through Zinc API v1 apply it as a ceiling on the seller's handling days, counted from when the order is sent to v1.
    
</dd>
</dl>

<dl>
<dd>

**handling_days_max:** `typing.Optional[int]` — Deprecated: use `max_delivery_days`, which this is the old name of and behaves exactly like. Sending it together with `max_delivery_days` or `max_delivery_date` returns a 422.
    
</dd>
</dl>

<dl>
<dd>

**is_gift:** `typing.Optional[bool]` — Mark the order as a gift, suppressing prices on the packing slip. If the retailer's checkout offers no free gift option, the order FAILS with `gift_option_unavailable` rather than being placed as a normal order — a gift that arrives with prices visible to the recipient is treated as worse than no order.
    
</dd>
</dl>

<dl>
<dd>

**gift_message:** `typing.Optional[str]` — Optional note for the recipient, entered into the retailer's gift-message field at checkout. Requires `is_gift` to be true. Max 240 characters. Delivered where the retailer's checkout offers a gift message; the order is still placed without it where one isn't available.
    
</dd>
</dl>

<dl>
<dd>

**payment:** `typing.Optional[OrderPayment]` — Optional payment block. Omit for prepaid-wallet billing (default).
    
</dd>
</dl>

<dl>
<dd>

**customer_notifications:** `typing.Optional[CustomerNotifications]` — Opt in to emailing the end customer order updates (and unlock the public tracking page for this order). Adds a per-order surcharge. Omit for no customer notifications (default).
    
</dd>
</dl>

<dl>
<dd>

**fulfillment:** `typing.Optional[FulfillmentPreferences]` — Loosen the order's strict-by-default rules. Omit for today's behaviour: any rule that can't be met fails the order. Set a rule (`gift`, `items`, `quantity`) to `best_effort` to have the order placed anyway; anything left unset stays strict. Whatever was relaxed is reported back in `fulfillment.concessions` on the order. `max_price` is never relaxed. `excluded_merchants`, `included_merchants` and `first_party_only` tighten instead: which merchants this order may be bought from. `require_prime: false` lets an Amazon Business order buy a non-Prime offer. `shipping` picks a preferred delivery speed.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.orders.<a href="src/zinc/orders/client.py">export_orders_csv</a>(...) -> str</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Stream the current user's orders as a CSV file.

Takes the same filters as ``GET /orders`` (via the shared
``_visible_orders_filter``) so an export always contains exactly the rows
the caller was looking at — but no ``limit``/``offset``: the export covers
the whole filtered set, paged internally so memory stays flat.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.orders.export_orders_csv()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**order_id:** `typing.Optional[str]` — Filter by order ID (partial match)
    
</dd>
</dl>

<dl>
<dd>

**search:** `typing.Optional[str]` — Partial match on order ID OR tracking number
    
</dd>
</dl>

<dl>
<dd>

**status_filter:** `typing.Optional[str]` — Filter by order status; comma-separate to match any of several. `delivered` matches placed orders whose items have all been delivered.
    
</dd>
</dl>

<dl>
<dd>

**hide_failed_and_cancelled:** `typing.Optional[bool]` — Exclude `order_failed`, `cancelled`, and `cancelled_by_retailer` orders. ANDed with `status_filter`, so combining it with one of those statuses returns nothing.
    
</dd>
</dl>

<dl>
<dd>

**merchant_order_id:** `typing.Optional[str]` — Filter by the retailer's own order number (exact match)
    
</dd>
</dl>

<dl>
<dd>

**shipping_name:** `typing.Optional[str]` — Shipping recipient's name (case-insensitive partial match)
    
</dd>
</dl>

<dl>
<dd>

**tracking_status:** `typing.Optional[str]` — Filter to orders having at least one tracking number with this status
    
</dd>
</dl>

<dl>
<dd>

**has_tracking:** `typing.Optional[bool]` — Only orders with (true) or without (false) tracking
    
</dd>
</dl>

<dl>
<dd>

**return_status:** `typing.Optional[str]` — `open` or `closed` return requests; omit for no filter
    
</dd>
</dl>

<dl>
<dd>

**created_after:** `typing.Optional[datetime.datetime]` — Only orders created at/after this instant (inclusive)
    
</dd>
</dl>

<dl>
<dd>

**created_before:** `typing.Optional[datetime.datetime]` — Only orders created before this instant (exclusive)
    
</dd>
</dl>

<dl>
<dd>

**metadata_key:** `typing.Optional[str]` — Top-level `metadata` key to match; send with `metadata_value`
    
</dd>
</dl>

<dl>
<dd>

**metadata_value:** `typing.Optional[str]` — Exact value `metadata_key` must equal; send with `metadata_key`
    
</dd>
</dl>

<dl>
<dd>

**user_email:** `typing.Optional[str]` — Filter to orders placed by one org teammate, matched as a case-insensitive substring of their email. Only ever narrows within the caller's organization; a solo user can only match their own address.
    
</dd>
</dl>

<dl>
<dd>

**authorization:** `typing.Optional[str]` — Your API key, as `Bearer YOUR_API_KEY`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.orders.<a href="src/zinc/orders/client.py">list_test_products</a>() -> typing.Dict[str, typing.Any]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get list of test products for sandbox testing.

Returns list of test product URLs that can be used with test API keys
to trigger different test scenarios.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.orders.list_test_products()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.orders.<a href="src/zinc/orders/client.py">get_order</a>(...) -> OrderResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves an order by its ID
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.orders.get_order(
    order_id="order_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**order_id:** `str` — Order ID.
    
</dd>
</dl>

<dl>
<dd>

**authorization:** `typing.Optional[str]` — Your API key, as `Bearer YOUR_API_KEY`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.orders.<a href="src/zinc/orders/client.py">get_order_timeline</a>(...) -> OrderTimelineResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Customer-facing lifecycle timeline for an order.

Derived on read from existing data — no dedicated storage. Merges the
placement outcome (OrderLog) with carrier tracking state (TrackingNumber /
TrackingCheckpoint) into an ordered list of milestones. This is the order's
story to the customer, distinct from the admin-only job/automation log.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.orders.get_order_timeline(
    order_id="order_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**order_id:** `str` — Order ID.
    
</dd>
</dl>

<dl>
<dd>

**authorization:** `typing.Optional[str]` — Your API key, as `Bearer YOUR_API_KEY`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.orders.<a href="src/zinc/orders/client.py">cancel_order</a>(...) -> typing.Optional[OrderCancellationResponse]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Cancel an order by its ID.

A pending order is cancelled and refunded at once (`204`). Where enabled, a
placed order that hasn't shipped can be cancelled too: Zinc asks the
retailer and answers `202` with the cancellation, which ends in
`order.cancelled` or `order.cancellation_failed`; calling again while it
runs returns the same cancellation. Otherwise `409 order_not_cancellable`
with `details.reason`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient, CancelOrderRequest
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.orders.cancel_order(
    order_id="order_id",
    request=CancelOrderRequest(),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**order_id:** `str` — Order ID.
    
</dd>
</dl>

<dl>
<dd>

**authorization:** `typing.Optional[str]` — Your API key, as `Bearer YOUR_API_KEY`.
    
</dd>
</dl>

<dl>
<dd>

**request:** `typing.Optional[CancelOrderRequest]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Products
<details><summary><code>client.products.<a href="src/zinc/products/client.py">search_products</a>(...) -> ProductSearchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search for products on a retailer.

**Best Buy product data is not available yet**: `retailer=bestbuy` is
rejected with a 400, in test mode too.

**Shopify stores are their own retailer**: pass the store's Zinc retailer
slug as `retailer` (e.g. `retailer=yetch`; its domain, `yetch.studio`, also
works). A store not yet in Zinc's catalog is added on your first request
for it by domain, with a live key: the store is checked (a few seconds),
catalogued and served, and its slug is in the response. A domain that is
not a usable Shopify store is a 422 saying why; a 503 with `Retry-After`
means the check couldn't run just now. In test mode, an uncatalogued store
is a 422. `GET /retailers/check?url=...` returns a catalogued store's slug. Results are the store's own top matches (~10) and there is no
pagination, so `next_page` is always null and `page` must be omitted or 1.
`product_id` is the store-scoped product handle to pass to the details
endpoint with the same `retailer`.

**Etsy search covers US shops, priced in USD.** Etsy sellers price in their
own currency and a single page routinely mixes several, which makes `price`
incomparable across a result set — so search is narrowed to US-located
shops and any remaining non-USD listing is dropped. `currency_code` is set
on every result and is always `USD` here, and prices are never converted,
so the number is what the seller charges. Because the currency check runs
after Etsy paginates, **a page can come back short while more results still
exist** — page on with `next_page`. (Details is neither narrowed nor
filtered: it returns any listing, in its own currency.)

Etsy results carry no `stars`/`num_reviews` — Etsy publishes a rating for
the *shop*, not the listing, and reporting a seller's rating as the
product's would be misleading; `brand` carries the shop name, and the
details endpoint reports the shop's rating explicitly. `product_id` is the
numeric listing id.

**amazon-ae results are priced in UAE dirhams**: `price` is in fils
(hundredths of a dirham) and `currency_code` is `AED` on every result.
Prices are not converted.

A search page that comes back with no results is not billed.

**Billing.** This is a metered data call: $0.01 is drawn from your wallet per successful request, before any order is placed. An empty wallet gets `402` instead. Sandbox (`zn_test_`) calls are free, return synthetic sample data (marked `X-Zinc-Test-Data: synthetic`) and never touch the live wallet, up to 10,000 per account per UTC day; past that they get `429` until midnight UTC.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.products.search_products(
    query="query",
    retailer="retailer",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**query:** `str` — Search term
    
</dd>
</dl>

<dl>
<dd>

**retailer:** `str` — Zinc retailer slug: amazon, amazon-uk, amazon-ca, amazon-de, amazon-mx, amazon-fr, amazon-au, amazon-ae, walmart, bestbuy, etsy, or a catalogued Shopify store's slug (e.g. retailer=yetch; GET /retailers/check?url=... returns a store's slug). A store's domain is also accepted, as are the older amazon_uk-style codes. A Shopify store not yet in Zinc's catalog is added on a live key's first request for it by domain; any other unknown value is a 422. Responses carry the slug.
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number for pagination
    
</dd>
</dl>

<dl>
<dd>

**free_shipping:** `typing.Optional[bool]` — Only return items that ship for free (Walmart and Best Buy: ship price of 0). Currently a no-op for Amazon: the upstream search data under-reports Prime, so filtering on it would drop valid items — Amazon results are returned unfiltered. Filtering happens after pagination, so per-page counts vary; use `next_page` in the response to keep paging — an empty page with a non-null `next_page` is not the end of results. Rejected for Shopify stores: their search data carries no shipping information, so the filter cannot be honored.
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[str]` — Amazon only (any other retailer is a 400). Amazon's sort order, its `s` value: `price-asc-rank`, `price-desc-rank`, `review-rank`, `date-desc-rank` or `exact-aware-popularity-rank`. Omit for Amazon's own relevance order.
    
</dd>
</dl>

<dl>
<dd>

**rh:** `typing.Optional[str]` — Amazon only (any other retailer is a 400). Filters to apply, as Amazon's `rh` string: comma-separated refinement option `id`s from a previous response's `refinements`. To narrow a search, append an option's `id` to that response's `rh`.
    
</dd>
</dl>

<dl>
<dd>

**bbn:** `typing.Optional[str]` — Amazon only (any other retailer is a 400). Browse node: an Amazon category id to search within.
    
</dd>
</dl>

<dl>
<dd>

**i:** `typing.Optional[str]` — Amazon only (any other retailer is a 400). Amazon department (search index), e.g. `electronics` or `stripbooks`.
    
</dd>
</dl>

<dl>
<dd>

**extra_params:** `typing.Optional[str]` — Amazon only (any other retailer is a 400). Further query-string parameters for Amazon's search page, URL-encoded as one value (`a=1&b=2`).
    
</dd>
</dl>

<dl>
<dd>

**authorization:** `typing.Optional[str]` — Your API key, as `Bearer YOUR_API_KEY`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.products.<a href="src/zinc/products/client.py">get_wishlist</a>(...) -> WishlistResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The products on a public Amazon wishlist or gift list.

Each product carries its ASIN as `product_id` (pass it to the details or
offers endpoints with the same `retailer`), the price shown on the list in
cents as `buy_box_price`, whether it can be added to cart as `available`,
and the list owner's `quantity_requested` / `quantity_purchased`. A long
list takes a while to read: `pages` bounds it. A private list, or a url
that is not a list, comes back from the upstream as an error.

**Billing.** This is a metered data call: $0.01 is drawn from your wallet per successful request, before any order is placed. An empty wallet gets `402` instead. Sandbox (`zn_test_`) calls are free, return synthetic sample data (marked `X-Zinc-Test-Data: synthetic`) and never touch the live wallet, up to 10,000 per account per UTC day; past that they get `429` until midnight UTC.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.products.get_wishlist(
    url="url",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**url:** `str` — A public Amazon wishlist or gift list url, on amazon.com, amazon.co.uk, amazon.ca or amazon.com.au
    
</dd>
</dl>

<dl>
<dd>

**pages:** `typing.Optional[int]` — Read at most this many pages of the list (default: all)
    
</dd>
</dl>

<dl>
<dd>

**authorization:** `typing.Optional[str]` — Your API key, as `Bearer YOUR_API_KEY`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.products.<a href="src/zinc/products/client.py">get_product_offers</a>(...) -> GetProductOffersProductsProductIdOffersGetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get offers for a product from a retailer.

Not available for Shopify stores: a storefront lists one seller (itself),
so per-variant price and availability live on the details endpoint instead.
Not available for Best Buy, whose product data is not available yet: a
400, in test mode too.

**Billing.** This is a metered data call: $0.01 is drawn from your wallet per successful request, before any order is placed. An empty wallet gets `402` instead. Sandbox (`zn_test_`) calls are free, return synthetic sample data (marked `X-Zinc-Test-Data: synthetic`) and never touch the live wallet, up to 10,000 per account per UTC day; past that they get `429` until midnight UTC.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.products.get_product_offers(
    product_id="product_id",
    retailer="retailer",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**product_id:** `str` — The retailer's product identifier, e.g. an Amazon ASIN.
    
</dd>
</dl>

<dl>
<dd>

**retailer:** `str` — Zinc retailer slug: amazon, amazon-uk, amazon-ca, amazon-de, amazon-mx, amazon-fr, amazon-au, amazon-ae, walmart, bestbuy, etsy, or a catalogued Shopify store's slug (e.g. retailer=yetch; GET /retailers/check?url=... returns a store's slug). A store's domain is also accepted, as are the older amazon_uk-style codes. Stores not in Zinc's catalog are rejected with a 422. Responses carry the slug.
    
</dd>
</dl>

<dl>
<dd>

**max_age:** `typing.Optional[int]` — Max response age in seconds, at least 31 (mutually exclusive with newer_than)
    
</dd>
</dl>

<dl>
<dd>

**newer_than:** `typing.Optional[int]` — Minimum retrieval timestamp, as a unix time (mutually exclusive with max_age). Windows shorter than 31s are widened to it.
    
</dd>
</dl>

<dl>
<dd>

**async:** `typing.Optional[bool]` — Return immediately with status=processing
    
</dd>
</dl>

<dl>
<dd>

**authorization:** `typing.Optional[str]` — Your API key, as `Bearer YOUR_API_KEY`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.products.<a href="src/zinc/products/client.py">get_product_details</a>(...) -> GetProductDetailsProductsProductIdGetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get details for a product from a retailer.

**Best Buy product data is not available yet**: `retailer=bestbuy` is
rejected with a 400, in test mode too.

**Shopify is addressed by (store, handle)**: pass the store's retailer slug
as `retailer` (e.g. `retailer=yetch`) and the product handle — the slug
in `/products/{handle}`, returned as `product_id` by search — as
`product_id`. The response includes per-variant price and availability,
`retailer` (the store's slug) and `platform: "shopify"`. `async` is not
supported for Shopify stores.

**Etsy is addressed by the numeric listing id** (returned as `product_id` by
search). `price` is in minor units of `currency_code`, not converted to USD.

Etsy ratings are the **shop's**, reported as `shop_review_average` /
`shop_review_count`, and both cover only the **past year** — an established
shop with no recent sales reports 0, and an unrated shop reports a null
average rather than 0.0 stars. `stars` and `num_reviews` are deliberately
not set: they mean a product's rating everywhere else in this API, and a
seller's rating is a different claim.

`listing_type` is `physical`, `download` or `both` — a download has nothing
to ship. `available` accounts for the shop being on vacation as well as
stock, so it can be false on an in-stock active listing; `shop_is_vacation`
says which it was. `variants` is always empty: Etsy shares a listing's
inventory only with its own shop. `has_variations` says whether the listing
has options that must be chosen before ordering; read them from the listing
page and pass the choice as `variant` on the order. `taxonomy_id` is Etsy's
raw category id; there is no category name yet. `async` is not supported for Etsy.

**Billing.** This is a metered data call: $0.01 is drawn from your wallet per successful request, before any order is placed. An empty wallet gets `402` instead. Sandbox (`zn_test_`) calls are free, return synthetic sample data (marked `X-Zinc-Test-Data: synthetic`) and never touch the live wallet, up to 10,000 per account per UTC day; past that they get `429` until midnight UTC.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.products.get_product_details(
    product_id="product_id",
    retailer="retailer",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**product_id:** `str` — The retailer's product identifier, e.g. an Amazon ASIN.
    
</dd>
</dl>

<dl>
<dd>

**retailer:** `str` — Zinc retailer slug: amazon, amazon-uk, amazon-ca, amazon-de, amazon-mx, amazon-fr, amazon-au, amazon-ae, walmart, bestbuy, etsy, or a catalogued Shopify store's slug (e.g. retailer=yetch; GET /retailers/check?url=... returns a store's slug). A store's domain is also accepted, as are the older amazon_uk-style codes. A Shopify store not yet in Zinc's catalog is added on a live key's first request for it by domain; any other unknown value is a 422. Responses carry the slug.
    
</dd>
</dl>

<dl>
<dd>

**max_age:** `typing.Optional[int]` — Max response age in seconds, at least 31 (mutually exclusive with newer_than)
    
</dd>
</dl>

<dl>
<dd>

**newer_than:** `typing.Optional[int]` — Minimum retrieval timestamp, as a unix time (mutually exclusive with max_age). Windows shorter than 31s are widened to it.
    
</dd>
</dl>

<dl>
<dd>

**async:** `typing.Optional[bool]` — Return immediately with status=processing
    
</dd>
</dl>

<dl>
<dd>

**authorization:** `typing.Optional[str]` — Your API key, as `Bearer YOUR_API_KEY`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Search
<details><summary><code>client.search.<a href="src/zinc/search/client.py">search</a>(...) -> SearchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search for products across retailers; returns orderable zn_sku_ listings.

**Billing.** This is a metered data call: $0.01 is drawn from your wallet per successful request, before any order is placed. An empty wallet gets `402` instead. Sandbox (`zn_test_`) calls are free, return synthetic sample data (marked `X-Zinc-Test-Data: synthetic`) and never touch the live wallet, up to 10,000 per account per UTC day; past that they get `429` until midnight UTC.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.search.search(
    q="q",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**q:** `str` — Search term
    
</dd>
</dl>

<dl>
<dd>

**min_price:** `typing.Optional[int]` — Cents. Drop results priced below this.
    
</dd>
</dl>

<dl>
<dd>

**max_price:** `typing.Optional[int]` — Cents. Drop results priced above this. Pass the `max_price` you intend to send to POST /orders and every result returned fits it. Results with no known price are dropped when a clamp is set.
    
</dd>
</dl>

<dl>
<dd>

**retailer:** `typing.Optional[typing.List[str]]` — Only return results from these retailers. Repeat the param for several: `?retailer=amazon&retailer=target`. Takes the discovery retailers (amazon, bestbuy, bhphotovideo, chewy, costco, homedepot, kohls, lowes, macys, newegg, staples, target, walmart, wayfair), `etsy`, and up to 3 catalogued Shopify stores by their Zinc retailer slug (e.g. `retailer=yetch`; a store's domain also works). Etsy and stores are searched directly, and only when named here: an unfiltered search never includes them. Etsy results are listings: when `has_variants` is true the order needs a `variant`, and the options must be read from the listing page, because Etsy shares them only with the listing's own shop. With a live key, a Shopify store not yet catalogued is added on first use by its domain.
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[SearchSort]` — Result order. `relevance` (default) blends query match, source rank and rating, and mixes retailers. The explicit sorts order the 20 most relevant results (or `limit`, if larger) that match at least half the query, so accessories that merely name the product don't lead; results with no price (or no rating, for `rating`) sort last.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Return at most this many results (1-50). One search is one billed call either way.
    
</dd>
</dl>

<dl>
<dd>

**authorization:** `typing.Optional[str]` — Your API key, as `Bearer YOUR_API_KEY`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## ManagedAccounts
<details><summary><code>client.managed_accounts.<a href="src/zinc/managed_accounts/client.py">list_retailer_credentials</a>(...) -> RetailerCredentialsListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List all retailer credentials for the current user.
If is_global=True (admin only), list global credentials instead.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.managed_accounts.list_retailer_credentials()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Page size (default 50, max 500). Responses include `total` for paging past it.
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Number of credentials to skip
    
</dd>
</dl>

<dl>
<dd>

**search:** `typing.Optional[str]` — Partial match on email or retailer
    
</dd>
</dl>

<dl>
<dd>

**authorization:** `typing.Optional[str]` — Your API key, as `Bearer YOUR_API_KEY`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.managed_accounts.<a href="src/zinc/managed_accounts/client.py">create_retailer_credentials</a>(...) -> RetailerCredentialsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create new retailer credentials for the current user.

Saving an account does not, on its own, change how orders are placed: an
order runs on this account only when it passes the returned `short_id` as
`retailer_credentials_id`. Orders that do are paid for by the payment
method saved on the account and charged the API fee only; every other
order runs on a Zinc account and draws the item cost from the wallet.

If is_global=True (admin only), creates global credentials owned by the system user.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.managed_accounts.create_retailer_credentials(
    email="email",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**email:** `str` — Login email for the retailer account.
    
</dd>
</dl>

<dl>
<dd>

**authorization:** `typing.Optional[str]` — Your API key, as `Bearer YOUR_API_KEY`.
    
</dd>
</dl>

<dl>
<dd>

**password:** `typing.Optional[str]` — Login password for the retailer account. Never returned.
    
</dd>
</dl>

<dl>
<dd>

**retailer:** `typing.Optional[str]` — Retailer name (e.g., 'amazon'). If null, applies as default credentials.
    
</dd>
</dl>

<dl>
<dd>

**totp_secret:** `typing.Optional[str]` — TOTP secret key for 2FA (will be encrypted at rest).
    
</dd>
</dl>

<dl>
<dd>

**card_number:** `typing.Optional[str]` — Full number of the account's payment card, for retailers that ask to re-enter it at checkout (encrypted at rest, never returned).
    
</dd>
</dl>

<dl>
<dd>

**retailer_config:** `typing.Optional[typing.Dict[str, typing.Any]]` — Retailer-specific settings for the account.
    
</dd>
</dl>

<dl>
<dd>

**account_type:** `typing.Optional[CredentialAccountType]` — `business` for a Walmart Business or Amazon Business login, else `personal`. Only the `walmart` and `amazon` storefronts accept `business`. A Walmart Business order runs on business.walmart.com; an Amazon Business login signs in at business.amazon.com and shops on www.amazon.com.
    
</dd>
</dl>

<dl>
<dd>

**proxy_url:** `typing.Optional[str]` — Your own proxy for orders on this account, as `scheme://[user:pass@]host:port` with scheme `http` or `socks5`. The host must be publicly reachable, and the username and password must not contain `&`, `%`, `\` or whitespace. When the host is an IP address, each job checks that its traffic leaves from that same IP, so a gateway that rotates exit IPs must be given by hostname. Without a proxy, orders use Zinc's proxies.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.managed_accounts.<a href="src/zinc/managed_accounts/client.py">update_retailer_credentials</a>(...) -> RetailerCredentialsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update retailer credentials for the current user.
Admins can also update global credentials.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.managed_accounts.update_retailer_credentials(
    short_id="short_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**short_id:** `str` — Short ID of the saved account (`zn_acct_…`).
    
</dd>
</dl>

<dl>
<dd>

**authorization:** `typing.Optional[str]` — Your API key, as `Bearer YOUR_API_KEY`.
    
</dd>
</dl>

<dl>
<dd>

**email:** `typing.Optional[str]` — New login email. Omit to keep the current one.
    
</dd>
</dl>

<dl>
<dd>

**password:** `typing.Optional[str]` — New login password. Omit to keep the current one.
    
</dd>
</dl>

<dl>
<dd>

**retailer:** `typing.Optional[str]` — New retailer, e.g. `amazon`. Omit to keep the current one.
    
</dd>
</dl>

<dl>
<dd>

**totp_secret:** `typing.Optional[str]` — New two-factor (TOTP) secret. Omit to keep the current one.
    
</dd>
</dl>

<dl>
<dd>

**card_number:** `typing.Optional[str]` — Full payment card number (encrypted at rest, never returned). Omit or null to keep the stored number; an empty string removes it.
    
</dd>
</dl>

<dl>
<dd>

**retailer_config:** `typing.Optional[typing.Dict[str, typing.Any]]` — Merged into the stored config key by key: a key you send replaces that key, a key set to null is removed, and keys you omit are kept.
    
</dd>
</dl>

<dl>
<dd>

**account_type:** `typing.Optional[CredentialAccountType]` — `business` for a Walmart Business or Amazon Business login, else `personal`. Only the `walmart` and `amazon` storefronts accept `business`. A Walmart Business order runs on business.walmart.com; an Amazon Business login signs in at business.amazon.com and shops on www.amazon.com. Omit to keep the current type. Moving the account to a storefront without business accounts resets it to `personal`.
    
</dd>
</dl>

<dl>
<dd>

**proxy_url:** `typing.Optional[str]` — Your own proxy for orders on this account, as `scheme://[user:pass@]host:port` with scheme `http` or `socks5`. The host must be publicly reachable, and the username and password must not contain `&`, `%`, `\` or whitespace. When the host is an IP address, each job checks that its traffic leaves from that same IP, so a gateway that rotates exit IPs must be given by hostname. Without a proxy, orders use Zinc's proxies. Omit or null to keep the current proxy; an empty string removes it.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.managed_accounts.<a href="src/zinc/managed_accounts/client.py">delete_retailer_credentials</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete retailer credentials for the current user.
Admins can also delete global credentials.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.managed_accounts.delete_retailer_credentials(
    short_id="short_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**short_id:** `str` — Short ID of the saved account (`zn_acct_…`).
    
</dd>
</dl>

<dl>
<dd>

**authorization:** `typing.Optional[str]` — Your API key, as `Bearer YOUR_API_KEY`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Agent
<details><summary><code>client.agent.<a href="src/zinc/agent/client.py">create_mpp_order</a>(...) -> OrderResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Place an order and pay for it in the same request — no Zinc account.

The agent pays ``max_price`` + the API fee upfront over HTTP 402 on any
configured rail: Link (a Stripe Shared Payment Token over MPP), MPP Tempo,
or x402 (USDC on Base or Solana). Unused budget is refunded to the original
payment. If no valid payment proof is provided, returns HTTP 402 with a
challenge for every configured rail (``?method=`` narrows it to one).

Payment is the gate, but only for a genuine discovery probe: a bodyless
POST (from a registry like mppscan) is parsed leniently and reaches the 402
challenge instead of a 422. A *present-but-invalid* body, by contrast —
including malformed JSON and non-object JSON — is a real order attempt
and is rejected with a 422 up front, before any payment
challenge is issued or honored. Otherwise an agent could settle an on-chain
payment against the challenge and then be rejected on the retry, with no way
to refund the settlement (the MPP layer cannot verify or reverse a payment
whose retry body no longer matches the challenge).

``X-Test-Mode: true`` runs the same flow on testnets: every rail is swapped
for a testnet-only twin, and the order is created in the sandbox, where it
is simulated like any ``zn_test_`` order. Testnet payments are not refunded.

**Placement is asynchronous.** A 201 means the order was accepted and queued, not that the retailer order exists: the returned order is normally `pending`, with an empty `job_result` and `merchant_order_ids`. A worker then places it at the retailer, which usually takes a few minutes. Learn the outcome either by polling GET /orders/{order_id} (linked from this response) until `status` is no longer `pending` or `in_progress` — `order_placed`, `order_failed`, or `cancelled` — or by registering a URL with PUT /webhooks/endpoint and waiting for `order.placed` or `order.failed`. To retry safely after a timeout, send an `Idempotency-Key` and resend the same value.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient, OrderProduct, Address
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.agent.create_mpp_order(
    products=[
        OrderProduct(
            url="https://www.amazon.com/dp/B07JGBW826",
        )
    ],
    shipping_address=Address(
        first_name="first_name",
        last_name="last_name",
        address_line1="address_line1",
        city="city",
        postal_code="postal_code",
        phone_number="phone_number",
    ),
    max_price=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**products:** `typing.List[OrderProduct]` — Products to buy in this order. At least one.
    
</dd>
</dl>

<dl>
<dd>

**shipping_address:** `Address` — Where to ship the order.
    
</dd>
</dl>

<dl>
<dd>

**max_price:** `int` — Maximum price (in cents) allowed for an order before it is finalized.
    
</dd>
</dl>

<dl>
<dd>

**method:** `typing.Optional[str]` — Restrict the 402 to a single payment method (e.g. 'stripe', 'tempo', or 'x402'). Omit to advertise every configured method. Use this when your client can satisfy only one rail — it avoids returning multiple WWW-Authenticate challenges, which many HTTP clients mishandle.
    
</dd>
</dl>

<dl>
<dd>

**authorization:** `typing.Optional[str]` — Payment credential answering the 402 challenge. Omit it on the first request.
    
</dd>
</dl>

<dl>
<dd>

**test_mode:** `typing.Optional[str]` — Set to 'true' for test mode: the 402 offers testnet rails only (Tempo testnet, Base Sepolia, Solana devnet), and the order is simulated in the sandbox — no real funds, no retailer order. The X-Api-Key returned is a zn_test_ key.
    
</dd>
</dl>

<dl>
<dd>

**idempotency_key_header:** `typing.Optional[str]` — Optional key (max 36 characters) that makes this request safe to retry after a timeout or dropped connection. Equivalent to the `idempotency_key` body field: send either one, or both with the same value. A header and body field that differ are rejected with 400 before anything is created or charged. Use a fresh unique value (e.g. a UUID) for each distinct order, and the same value when retrying that order. Keys never expire. Keys are scoped to the paying wallet. A replay is detected after the payment proof is verified but before it is settled, so the retry is never charged: it answers 409 `already_exists` with the original order's id in `error.details.order_id` (absent only if the two requests arrived concurrently) and the payer's API key in the `X-Api-Key` response header — read the order with GET /orders/{order_id}.
    
</dd>
</dl>

<dl>
<dd>

**idempotency_key:** `typing.Optional[str]` — Optional idempotency key to prevent duplicate orders. If not provided, one will be generated.
    
</dd>
</dl>

<dl>
<dd>

**retailer_credentials_id:** `typing.Optional[str]` — Optional short ID (e.g. 'zn_acct_XXXXXXXX') of one of your own saved retailer accounts to place this order on. The item is then paid for by the payment method saved on that account, and your wallet is charged the API fee only — so the balance needed to place the order is the fee, not max_price + fee. Omit it and the order is placed on a Zinc account and funded from your wallet; Zinc never substitutes one of your saved accounts, so send this field on every order that has to run on yours.
    
</dd>
</dl>

<dl>
<dd>

**metadata:** `typing.Optional[typing.Dict[str, typing.Any]]` — Optional metadata to attach to the order. Can contain arbitrary key-value pairs.
    
</dd>
</dl>

<dl>
<dd>

**po_number:** `typing.Optional[str]` — Optional purchase order number for the order.
    
</dd>
</dl>

<dl>
<dd>

**max_delivery_days:** `typing.Optional[int]` — Latest acceptable delivery, in calendar days from when Zinc places the order at the retailer: the order is placed only if the retailer's delivery estimate at checkout is at most this many days out, and otherwise fails with `delivery_date_exceeded` (with the estimated date in the message) before anything is placed or charged. Outside Amazon Business, a checkout that shows no delivery date fails the same way. Counted in UTC. Omit or send null for no limit. Orders placed through Zinc API v1 apply it as a ceiling on the seller's handling days instead.
    
</dd>
</dl>

<dl>
<dd>

**max_delivery_date:** `typing.Optional[datetime.date]` — Latest acceptable delivery day, as an ISO date (`2026-12-22`): like `max_delivery_days`, but a fixed day, so an order that waits in the queue keeps the same deadline. Must not be in the past (UTC). When both are sent, the earlier limit applies. Orders placed through Zinc API v1 apply it as a ceiling on the seller's handling days, counted from when the order is sent to v1.
    
</dd>
</dl>

<dl>
<dd>

**handling_days_max:** `typing.Optional[int]` — Deprecated: use `max_delivery_days`, which this is the old name of and behaves exactly like. Sending it together with `max_delivery_days` or `max_delivery_date` returns a 422.
    
</dd>
</dl>

<dl>
<dd>

**is_gift:** `typing.Optional[bool]` — Mark the order as a gift, suppressing prices on the packing slip. If the retailer's checkout offers no free gift option, the order FAILS with `gift_option_unavailable` rather than being placed as a normal order — a gift that arrives with prices visible to the recipient is treated as worse than no order.
    
</dd>
</dl>

<dl>
<dd>

**gift_message:** `typing.Optional[str]` — Optional note for the recipient, entered into the retailer's gift-message field at checkout. Requires `is_gift` to be true. Max 240 characters. Delivered where the retailer's checkout offers a gift message; the order is still placed without it where one isn't available.
    
</dd>
</dl>

<dl>
<dd>

**payment:** `typing.Optional[OrderPayment]` — Optional payment block. Omit for prepaid-wallet billing (default).
    
</dd>
</dl>

<dl>
<dd>

**customer_notifications:** `typing.Optional[CustomerNotifications]` — Opt in to emailing the end customer order updates (and unlock the public tracking page for this order). Adds a per-order surcharge. Omit for no customer notifications (default).
    
</dd>
</dl>

<dl>
<dd>

**fulfillment:** `typing.Optional[FulfillmentPreferences]` — Loosen the order's strict-by-default rules. Omit for today's behaviour: any rule that can't be met fails the order. Set a rule (`gift`, `items`, `quantity`) to `best_effort` to have the order placed anyway; anything left unset stays strict. Whatever was relaxed is reported back in `fulfillment.concessions` on the order. `max_price` is never relaxed. `excluded_merchants`, `included_merchants` and `first_party_only` tighten instead: which merchants this order may be bought from. `require_prime: false` lets an Amazon Business order buy a non-Prime offer. `shipping` picks a preferred delivery speed.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agent.<a href="src/zinc/agent/client.py">search</a>(...) -> SearchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

**Beta** — response shape may change. Cross-retailer product search for agents. Returns orderable listings whose
`url` can be passed straight to POST /agent/orders.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.agent.search(
    q="q",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**q:** `str` — Search term
    
</dd>
</dl>

<dl>
<dd>

**min_price:** `typing.Optional[int]` — Cents. Drop results priced below this.
    
</dd>
</dl>

<dl>
<dd>

**max_price:** `typing.Optional[int]` — Cents. Drop results priced above this. Pass the `max_price` you intend to send to POST /orders and every result returned fits it. Results with no known price are dropped when a clamp is set.
    
</dd>
</dl>

<dl>
<dd>

**retailer:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` — Only return results from these retailers. Repeat the param for several: `?retailer=amazon&retailer=target`. Takes the discovery retailers (amazon, bestbuy, bhphotovideo, chewy, costco, homedepot, kohls, lowes, macys, newegg, staples, target, walmart, wayfair), `etsy`, and up to 3 catalogued Shopify stores by their Zinc retailer slug (e.g. `retailer=yetch`; a store's domain also works). Etsy and stores are searched directly, and only when named here: an unfiltered search never includes them. Etsy results are listings: when `has_variants` is true the order needs a `variant`, and the options must be read from the listing page, because Etsy shares them only with the listing's own shop.
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[AgentSearchRequestSort]` — Result order. `relevance` (default) blends query match, source rank and rating, and mixes retailers. The explicit sorts order the 20 most relevant results (or `limit`, if larger) that match at least half the query, so accessories that merely name the product don't lead; results with no price (or no rating, for `rating`) sort last.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Return at most this many results (1-50). One search is one billed call either way.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agent.<a href="src/zinc/agent/client.py">product_search</a>(...) -> ProductSearchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Per-retailer product search for agents.

**Best Buy product data is not available yet**: `retailer=bestbuy` is
rejected with a 400, in test mode too.

**Shopify stores are their own retailer**: pass the store's Zinc retailer
slug as `retailer` (e.g. `retailer=yetch`; its domain, `yetch.studio`, also
works). The store must be in Zinc's catalog: an uncatalogued store is
rejected with a 422, and `GET /retailers/check?url=...` returns a
catalogued store's slug. Results are the store's own top matches (~10) and there is no
pagination, so `next_page` is always null and `page` must be omitted or 1.
`product_id` is the store-scoped product handle to pass to the details
endpoint with the same `retailer`.

**Etsy search covers US shops, priced in USD.** Etsy sellers price in their
own currency and a single page routinely mixes several, which makes `price`
incomparable across a result set — so search is narrowed to US-located
shops and any remaining non-USD listing is dropped. `currency_code` is set
on every result and is always `USD` here, and prices are never converted,
so the number is what the seller charges. Because the currency check runs
after Etsy paginates, **a page can come back short while more results still
exist** — page on with `next_page`. (Details is neither narrowed nor
filtered: it returns any listing, in its own currency.)

Etsy results carry no `stars`/`num_reviews` — Etsy publishes a rating for
the *shop*, not the listing, and reporting a seller's rating as the
product's would be misleading; `brand` carries the shop name, and the
details endpoint reports the shop's rating explicitly. `product_id` is the
numeric listing id.

**amazon-ae results are priced in UAE dirhams**: `price` is in fils
(hundredths of a dirham) and `currency_code` is `AED` on every result.
Prices are not converted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.agent.product_search(
    query="query",
    retailer="retailer",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**query:** `str` — Search term
    
</dd>
</dl>

<dl>
<dd>

**retailer:** `str` — Zinc retailer slug: amazon, amazon-uk, amazon-ca, amazon-de, amazon-mx, amazon-fr, amazon-au, amazon-ae, walmart, bestbuy, etsy, or a catalogued Shopify store's slug (e.g. retailer=yetch; GET /retailers/check?url=... returns a store's slug). A store's domain is also accepted, as are the older amazon_uk-style codes. Stores not in Zinc's catalog are rejected with a 422. Responses carry the slug.
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number for pagination
    
</dd>
</dl>

<dl>
<dd>

**free_shipping:** `typing.Optional[bool]` — Only return items that ship for free (Walmart and Best Buy: ship price of 0). Currently a no-op for Amazon: the upstream search data under-reports Prime, so filtering on it would drop valid items — Amazon results are returned unfiltered. Filtering happens after pagination, so per-page counts vary; use `next_page` in the response to keep paging — an empty page with a non-null `next_page` is not the end of results. Rejected for Shopify stores: their search data carries no shipping information, so the filter cannot be honored.
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[str]` — Amazon only (any other retailer is a 400). Amazon's sort order, its `s` value: `price-asc-rank`, `price-desc-rank`, `review-rank`, `date-desc-rank` or `exact-aware-popularity-rank`. Omit for Amazon's own relevance order.
    
</dd>
</dl>

<dl>
<dd>

**rh:** `typing.Optional[str]` — Amazon only (any other retailer is a 400). Filters to apply, as Amazon's `rh` string: comma-separated refinement option `id`s from a previous response's `refinements`. To narrow a search, append an option's `id` to that response's `rh`.
    
</dd>
</dl>

<dl>
<dd>

**bbn:** `typing.Optional[str]` — Amazon only (any other retailer is a 400). Browse node: an Amazon category id to search within.
    
</dd>
</dl>

<dl>
<dd>

**i:** `typing.Optional[str]` — Amazon only (any other retailer is a 400). Amazon department (search index), e.g. `electronics` or `stripbooks`.
    
</dd>
</dl>

<dl>
<dd>

**extra_params:** `typing.Optional[str]` — Amazon only (any other retailer is a 400). Further query-string parameters for Amazon's search page, URL-encoded as one value (`a=1&b=2`).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agent.<a href="src/zinc/agent/client.py">product_offers</a>(...) -> AgentProductOffersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Offers/pricing for a specific product on a retailer.

Not available for Shopify stores: a storefront lists one seller (itself),
so per-variant price and availability live on the details endpoint instead.
Not available for Best Buy, whose product data is not available yet: a
400, in test mode too.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.agent.product_offers(
    product_id="product_id",
    retailer="retailer",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**product_id:** `str` — Product identifier (e.g. ASIN)
    
</dd>
</dl>

<dl>
<dd>

**retailer:** `str` — Zinc retailer slug: amazon, amazon-uk, amazon-ca, amazon-de, amazon-mx, amazon-fr, amazon-au, amazon-ae, walmart, bestbuy, etsy, or a catalogued Shopify store's slug (e.g. retailer=yetch; GET /retailers/check?url=... returns a store's slug). A store's domain is also accepted, as are the older amazon_uk-style codes. Stores not in Zinc's catalog are rejected with a 422. Responses carry the slug.
    
</dd>
</dl>

<dl>
<dd>

**max_age:** `typing.Optional[int]` — Max response age in seconds, at least 31 (mutually exclusive with newer_than)
    
</dd>
</dl>

<dl>
<dd>

**newer_than:** `typing.Optional[int]` — Minimum retrieval timestamp, as a unix time (mutually exclusive with max_age). Windows shorter than 31s are widened to it.
    
</dd>
</dl>

<dl>
<dd>

**async:** `typing.Optional[bool]` — Return immediately with status=processing
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agent.<a href="src/zinc/agent/client.py">product_details</a>(...) -> AgentProductDetailsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Full product details for a specific product on a retailer.

**Best Buy product data is not available yet**: `retailer=bestbuy` is
rejected with a 400, in test mode too.

**Shopify is addressed by (store, handle)**: pass the store's retailer slug
as `retailer` (e.g. `retailer=yetch`) and the product handle — the slug
in `/products/{handle}`, returned as `product_id` by search — as
`product_id`. The response includes per-variant price and availability,
`retailer` (the store's slug) and `platform: "shopify"`. `async` is not
supported for Shopify stores.

**Etsy is addressed by the numeric listing id** (returned as `product_id` by
search). `price` is in minor units of `currency_code`, not converted to USD.

Etsy ratings are the **shop's**, reported as `shop_review_average` /
`shop_review_count`, and both cover only the **past year** — an established
shop with no recent sales reports 0, and an unrated shop reports a null
average rather than 0.0 stars. `stars` and `num_reviews` are deliberately
not set: they mean a product's rating everywhere else in this API, and a
seller's rating is a different claim.

`listing_type` is `physical`, `download` or `both` — a download has nothing
to ship. `available` accounts for the shop being on vacation as well as
stock, so it can be false on an in-stock active listing; `shop_is_vacation`
says which it was. `variants` is always empty: Etsy shares a listing's
inventory only with its own shop. `has_variations` says whether the listing
has options that must be chosen before ordering; read them from the listing
page and pass the choice as `variant` on the order. `taxonomy_id` is Etsy's
raw category id; there is no category name yet. `async` is not supported for Etsy.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.agent.product_details(
    product_id="product_id",
    retailer="retailer",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**product_id:** `str` — Product identifier (e.g. ASIN)
    
</dd>
</dl>

<dl>
<dd>

**retailer:** `str` — Zinc retailer slug: amazon, amazon-uk, amazon-ca, amazon-de, amazon-mx, amazon-fr, amazon-au, amazon-ae, walmart, bestbuy, etsy, or a catalogued Shopify store's slug (e.g. retailer=yetch; GET /retailers/check?url=... returns a store's slug). A store's domain is also accepted, as are the older amazon_uk-style codes. Stores not in Zinc's catalog are rejected with a 422. Responses carry the slug.
    
</dd>
</dl>

<dl>
<dd>

**max_age:** `typing.Optional[int]` — Max response age in seconds, at least 31 (mutually exclusive with newer_than)
    
</dd>
</dl>

<dl>
<dd>

**newer_than:** `typing.Optional[int]` — Minimum retrieval timestamp, as a unix time (mutually exclusive with max_age). Windows shorter than 31s are widened to it.
    
</dd>
</dl>

<dl>
<dd>

**async:** `typing.Optional[bool]` — Return immediately with status=processing
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Returns
<details><summary><code>client.returns.<a href="src/zinc/returns/client.py">list_return_requests</a>(...) -> ReturnRequestListResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.returns.list_return_requests()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Page size (default 50, max 500). Responses include `total` for paging past it.
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Number of returns to skip
    
</dd>
</dl>

<dl>
<dd>

**search:** `typing.Optional[str]` — Partial match on order ID
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[str]` — Filter by return status
    
</dd>
</dl>

<dl>
<dd>

**authorization:** `typing.Optional[str]` — Your API key, as `Bearer YOUR_API_KEY`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.returns.<a href="src/zinc/returns/client.py">create_return_request</a>(...) -> ReturnRequestResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient, ReturnRequestItem
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.returns.create_return_request(
    order_id="order_id",
    items=[
        ReturnRequestItem(
            order_item_id="order_item_id",
            quantity=1,
        )
    ],
    reason="damaged",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**order_id:** `str` — The order the items came from.
    
</dd>
</dl>

<dl>
<dd>

**items:** `typing.List[ReturnRequestItem]` — Per-product lines being returned
    
</dd>
</dl>

<dl>
<dd>

**reason:** `ReturnRequestReason` — Why the items are going back. `not_delivered` isn't filed with the retailer, since there is nothing to send back: the return is denied at once and a `not_received` support case is opened on the order to look into the delivery (or the order's open case is noted). Its items stay returnable if the package arrives later.
    
</dd>
</dl>

<dl>
<dd>

**authorization:** `typing.Optional[str]` — Your API key, as `Bearer YOUR_API_KEY`.
    
</dd>
</dl>

<dl>
<dd>

**notes:** `typing.Optional[str]` — Anything that helps explain the return, up to 2,000 characters.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.returns.<a href="src/zinc/returns/client.py">get_return_request</a>(...) -> ReturnRequestResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.returns.get_return_request(
    return_request_id="return_request_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**return_request_id:** `str` — Return ID.
    
</dd>
</dl>

<dl>
<dd>

**authorization:** `typing.Optional[str]` — Your API key, as `Bearer YOUR_API_KEY`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Cases
<details><summary><code>client.cases.<a href="src/zinc/cases/client.py">list_cases</a>(...) -> CaseListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Your team's support cases, newest activity first.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.cases.list_cases()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Number of cases to return
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Number of cases to skip
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[CaseStatus]` — Filter by case status
    
</dd>
</dl>

<dl>
<dd>

**reason:** `typing.Optional[CaseReason]` — Filter by case reason
    
</dd>
</dl>

<dl>
<dd>

**order_id:** `typing.Optional[str]` — Only cases on this order
    
</dd>
</dl>

<dl>
<dd>

**search:** `typing.Optional[str]` — Partial match on order ID or case ID
    
</dd>
</dl>

<dl>
<dd>

**authorization:** `typing.Optional[str]` — Your API key, as `Bearer YOUR_API_KEY`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cases.<a href="src/zinc/cases/client.py">create_case</a>(...) -> CaseResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Open a support case on an order.

Multipart form: `order_id`, `reason`, `body`, optional `return_request_id`,
and up to 5 `files` (JPEG, PNG, WebP, HEIC or PDF, 25 MB each). An order has
at most one open case at a time. `reason=return` is only valid together
with `return_request_id`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.cases.create_case(
    files=["example_files"],
    order_id="order_id",
    reason="not_received",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**order_id:** `str` — The order the case is about.
    
</dd>
</dl>

<dl>
<dd>

**reason:** `CaseReason` — What the case is about. `return` also needs `return_request_id`.
    
</dd>
</dl>

<dl>
<dd>

**authorization:** `typing.Optional[str]` — Your API key, as `Bearer YOUR_API_KEY`.
    
</dd>
</dl>

<dl>
<dd>

**body:** `typing.Optional[str]` — Your message to Zinc support.
    
</dd>
</dl>

<dl>
<dd>

**return_request_id:** `typing.Optional[str]` — The return the case is about. Only with `reason=return`.
    
</dd>
</dl>

<dl>
<dd>

**files:** `typing.Optional[typing.List[core.File]]` — Files to attach: up to 5, as JPEG, PNG, WebP, HEIC or PDF, 25 MB each.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cases.<a href="src/zinc/cases/client.py">get_case</a>(...) -> CaseResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

One case with its full thread. Attachment URLs are presigned for 7 days.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.cases.get_case(
    case_id="case_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**case_id:** `str` — Case ID.
    
</dd>
</dl>

<dl>
<dd>

**authorization:** `typing.Optional[str]` — Your API key, as `Bearer YOUR_API_KEY`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cases.<a href="src/zinc/cases/client.py">post_case_message</a>(...) -> CaseResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Reply on a case. Multipart form: `body` and up to 5 `files`.

Replying on a closed case reopens it, within the case window.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.cases.post_case_message(
    case_id="case_id",
    files=["example_files"],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**case_id:** `str` — Case ID.
    
</dd>
</dl>

<dl>
<dd>

**authorization:** `typing.Optional[str]` — Your API key, as `Bearer YOUR_API_KEY`.
    
</dd>
</dl>

<dl>
<dd>

**body:** `typing.Optional[str]` — Your message to Zinc support.
    
</dd>
</dl>

<dl>
<dd>

**files:** `typing.Optional[typing.List[core.File]]` — Files to attach: up to 5, as JPEG, PNG, WebP, HEIC or PDF, 25 MB each.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cases.<a href="src/zinc/cases/client.py">close_case</a>(...) -> CaseResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Close a case you no longer need help with. Idempotent.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.cases.close_case(
    case_id="case_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**case_id:** `str` — Case ID.
    
</dd>
</dl>

<dl>
<dd>

**authorization:** `typing.Optional[str]` — Your API key, as `Bearer YOUR_API_KEY`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Retailers
<details><summary><code>client.retailers.<a href="src/zinc/retailers/client.py">list_retailers</a>(...) -> PublicRetailerListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List the retailers Zinc supports — the public "what do you support?" catalog.

No authentication required. One flat object per retailer brand: identifier,
domain, countries shipped to, and the free-shipping policy. International
marketplaces (e.g. amazon.com / amazon.de) are grouped under one brand with
the country listed in `supported_countries`. Optionally filter by name.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.retailers.list_retailers()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Number of retailers to return
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Number of retailers to skip
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — Filter by name (case-insensitive partial match)
    
</dd>
</dl>

<dl>
<dd>

**include:** `typing.Optional[str]` — Pass `all` to include the long tail Zinc has ordered from but not curated (hundreds of brands). Omit for the curated set. This selects how much of the catalog to return; it is not a filter on an entry's `support` tier.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.retailers.<a href="src/zinc/retailers/client.py">check_retailer</a>(...) -> RetailerCheckResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Can Zinc buy from this store, and ship it to this country?

No authentication. This is the question `GET /retailers` cannot answer: the
list is the curated set, while the order path accepts most stores, so a
caller holding an arbitrary URL has no way to find out from the list alone.

`orderable` is the answer. `support` says how much we know:

| tier | meaning |
|---|---|
| `verified` | curated, and its daily test checkout is passing |
| `active` | real orders succeeded here in the last 90 days |
| `observed` | Zinc has attempted orders here |
| `untested` | never seen — and Zinc will still attempt it |
| `unsupported` | Zinc refuses; `unsupported_reason` says why |

Read-only: asking never adds a store to the catalog.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.retailers.check_retailer(
    url="url",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**url:** `str` — A product or store URL, e.g. https://shop.aloyoga.com/products/x
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[str]` — Destination country as an ISO 3166-1 alpha-2 code (e.g. 'US', 'GB'). Case-insensitive. Longer spellings such as 'USA' are rejected — the error names the code to use. Omit to skip the shipping check. Runs the same gate `POST /orders` applies, so the two cannot disagree.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Usage
<details><summary><code>client.usage.<a href="src/zinc/usage/client.py">get_my_usage</a>(...) -> UserUsageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Your placed orders and data API calls over a trailing window of whole
UTC days, each with a daily series, the previous window's total for
comparison, and the Zinc fees charged in the window (in cents).

Fees cover Zinc's own charges (per-order API fees and Data API fees), not
the cost of goods, and are reported as charged, before any refunds. On an
invoiced plan they appear as they accrue, before the monthly invoice.
Test-mode keys return test-mode usage.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.usage.get_my_usage()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**window_days:** `typing.Optional[int]` — Trailing window in days (max 90).
    
</dd>
</dl>

<dl>
<dd>

**recent:** `typing.Optional[int]` — How many recent calls to return.
    
</dd>
</dl>

<dl>
<dd>

**authorization:** `typing.Optional[str]` — Your API key, as `Bearer YOUR_API_KEY`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Wallet
<details><summary><code>client.wallet.<a href="src/zinc/wallet/client.py">get_wallet</a>(...) -> WalletResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get your wallet balance.

All amounts are integer cents. `balance` is the ledger balance;
`spendable_balance` is what `POST /orders` actually checks against (the two
differ only for Zinc Connect accounts with in-flight holds). An order needs
`max_price + order_fee_cents` spendable, so compare against that before
placing one instead of discovering a shortfall as a 402. Bulk-deal customers
(`billed_by_invoice: true`) are invoiced monthly and skip the balance check.

Under a `zn_test_` key (or `X-Test-Mode`) this reads the sandbox wallet,
which sandbox orders never draw down. Funds are added from the dashboard.

On a team with an organization wallet, `organization_wallet` carries its
balance (for every member but its holder, whose own wallet it is:
`is_organization_wallet`).

`pending_deposits` is money on its way in but not yet spendable, such as a
bank (ACH) debit, which takes 3-5 business days to settle.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.wallet.get_wallet()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**authorization:** `typing.Optional[str]` — Your API key, as `Bearer YOUR_API_KEY`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.wallet.<a href="src/zinc/wallet/client.py">get_transactions</a>(...) -> TransactionListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List your wallet transactions, newest first.

Paginate with `limit` and `offset`. Filter by `type`, repeating it to ask
for several (`?type=refund&type=return_credit`); `?type=deposit` lists your
deposits, pending ones included.

A deposit's `status` is `pending` until the money arrives, then `completed`
(counted in `balance`), `failed` (`failure_reason` says why) or
`cancelled`. A bank (ACH) debit (`payment_type: us_bank_account`) takes 3-5
business days; while pending it carries `expected_available_at`. `fee` is
the processing fee charged on top of a deposit.

On a team, a billing viewer sees every member's history, each row labelled
`created_by`; deposits a teammate paid into another wallet carry `paid_by`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.wallet.get_transactions()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Number of transactions to return
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Number of transactions to skip
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[typing.List[TransactionType]]` — Filter by transaction type. Repeat to ask for several.
    
</dd>
</dl>

<dl>
<dd>

**authorization:** `typing.Optional[str]` — Your API key, as `Bearer YOUR_API_KEY`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.wallet.<a href="src/zinc/wallet/client.py">get_transaction</a>(...) -> TransactionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get one wallet transaction, e.g. to check on a pending deposit.

Same fields as each row of `GET /wallet/transactions`: a pending bank
(ACH) debit carries `expected_available_at`, a completed one
`completed_at`, a failed one `failure_reason`. Returns 404 for a
transaction that isn't yours.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.wallet.get_transaction(
    transaction_id="transaction_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**transaction_id:** `str` — Transaction ID.
    
</dd>
</dl>

<dl>
<dd>

**authorization:** `typing.Optional[str]` — Your API key, as `Bearer YOUR_API_KEY`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Stats
<details><summary><code>client.stats.<a href="src/zinc/stats/client.py">get_delivery_map</a>() -> DeliveryMapResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Recent delivered orders as anonymized, city-level map points.

Public and unauthenticated — feeds the marketing site's globe. Points are
ZIP-centroid coordinates rounded to two decimals with a curated category
emoji; deduplicated and capped. Cached for about an hour.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.stats.get_delivery_map()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.stats.<a href="src/zinc/stats/client.py">get_lifetime_stats</a>() -> LifetimeStatsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Zinc's all-time successful-order count and GMV.

Public and unauthenticated. Top-level numbers are v2 (this service);
``v1`` is the worker-computed legacy snapshot (seed until the first
compute lands); ``combined`` sums both. Cached for about a day.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.stats.get_lifetime_stats()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Tracking
<details><summary><code>client.tracking.<a href="src/zinc/tracking/client.py">get_public_tracking</a>(...) -> PublicTrackingResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Public tracking view for a single order, keyed by its UUID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.tracking.get_public_tracking(
    order_id="order_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**order_id:** `str` — Order ID.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Sandbox
<details><summary><code>client.sandbox.<a href="src/zinc/sandbox/client.py">create_sandbox_key</a>(...) -> SandboxKeyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Mint a provisional sandbox user + test API key. No account needed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient, SandboxKeyCreate
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.sandbox.create_sandbox_key(
    request=SandboxKeyCreate(),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `typing.Optional[SandboxKeyCreate]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sandbox.<a href="src/zinc/sandbox/client.py">claim_sandbox</a>(...) -> SandboxClaimResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Fold a provisional sandbox into the authenticated account.

Always a merge: Stytch's callback creates a real user row on first login,
so a caller reaching this endpoint already has an account. The agent's key
is reassigned rather than revoked, so whatever it has hardcoded keeps
working — that is the point of claiming rather than starting over.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.sandbox.claim_sandbox(
    token="token",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**token:** `str` — The claim token from the claim URL.
    
</dd>
</dl>

<dl>
<dd>

**authorization:** `typing.Optional[str]` — Your API key, as `Bearer YOUR_API_KEY`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sandbox.<a href="src/zinc/sandbox/client.py">get_sandbox_status</a>(...) -> SandboxStatusResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Whether the sandbox this key belongs to has been claimed yet.

An agent hands its claim URL to a human and then has no way to learn what
happened — a device-code grant would tell it for free (issue #825). Until
we have one, polling this closes the loop.

Still provisional means nobody has claimed it. Past that, "not provisional"
alone would be a lie — every ordinary account would read as claimed — so
the answer comes from the claim event written on the account, which is
also the only durable evidence a claim happened once the provisional row
is deleted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.sandbox.get_sandbox_status()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**authorization:** `typing.Optional[str]` — Your API key, as `Bearer YOUR_API_KEY`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.sandbox.<a href="src/zinc/sandbox/client.py">get_quickstart</a>() -> str</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The agent quickstart, served as plain markdown.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.sandbox.get_quickstart()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Device
<details><summary><code>client.device.<a href="src/zinc/device/client.py">create_device_code</a>(...) -> DeviceCodeResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Mint a device code. No account needed.

Send your `zn_test_` sandbox key as the bearer and the sandbox comes along:
when the owner approves, its orders and key move onto their account and
your sandbox key keeps working, alongside the live key you receive.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient, DeviceCodeCreate
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.device.create_device_code(
    request=DeviceCodeCreate(),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**authorization:** `typing.Optional[str]` — Optional. Your sandbox key, as `Bearer zn_test_…`, to move its orders onto the account that approves.
    
</dd>
</dl>

<dl>
<dd>

**request:** `typing.Optional[DeviceCodeCreate]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.device.<a href="src/zinc/device/client.py">describe_device_code</a>(...) -> DeviceCodeInfo</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Public on purpose: it holds only what the agent said about itself, and
the approval page needs it before the human has signed in.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.device.describe_device_code(
    user_code="user_code",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_code:** `str` — The code shown to the person approving the sign-in.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.device.<a href="src/zinc/device/client.py">decide_device_code</a>(...) -> DeviceApproveResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The human's decision. A machine credential must never make it: an API
key approving a device code would be a key minting a key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.device.decide_device_code(
    user_code="user_code",
    granted=True,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_code:** `str` — The code shown to the person approving the sign-in.
    
</dd>
</dl>

<dl>
<dd>

**granted:** `bool` — True to approve the sign-in, false to deny it.
    
</dd>
</dl>

<dl>
<dd>

**authorization:** `typing.Optional[str]` — Your API key, as `Bearer YOUR_API_KEY`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.device.<a href="src/zinc/device/client.py">redeem_device_code</a>(...) -> ApiKeyExchangeResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.device.redeem_device_code(
    device_code="device_code",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**device_code:** `str` — The `device_code` returned when the sign-in was started.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Webhooks
<details><summary><code>client.webhooks.<a href="src/zinc/webhooks/client.py">get_webhook_endpoint</a>(...) -> WebhookEndpointResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The URL Zinc delivers this account's webhooks to, and the HMAC secret
that signs them. Both are null until ``PUT /webhooks/endpoint`` is called.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.webhooks.get_webhook_endpoint()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**authorization:** `typing.Optional[str]` — Your API key, as `Bearer YOUR_API_KEY`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.webhooks.<a href="src/zinc/webhooks/client.py">set_webhook_endpoint</a>(...) -> WebhookEndpointResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Register (or replace) the webhook URL for this account.

Every order and return event Zinc emits for the account is POSTed to this
URL. A signing secret is generated on first registration and returned so
the caller can verify the ``X-Webhook-Signature`` header; replacing the URL
keeps the existing secret, so a URL move never invalidates verification.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.webhooks.set_webhook_endpoint(
    url="https://example.com/zinc/webhook",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**url:** `str` — Absolute http(s) URL that receives order and return events.
    
</dd>
</dl>

<dl>
<dd>

**authorization:** `typing.Optional[str]` — Your API key, as `Bearer YOUR_API_KEY`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.webhooks.<a href="src/zinc/webhooks/client.py">clear_webhook_endpoint</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Stop webhook delivery for this account by clearing the URL.

The signing secret is kept, so re-registering a URL later resumes
deliveries signed with the same secret the caller already verifies against.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.webhooks.clear_webhook_endpoint()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**authorization:** `typing.Optional[str]` — Your API key, as `Bearer YOUR_API_KEY`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Health
<details><summary><code>client.health.<a href="src/zinc/health/client.py">get_public_health</a>() -> PublicHealthResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Customer-facing platform health.

No auth. Cached in-process for 4 minutes — at the marketing site's 5-min
cron cadence, the DB is touched at most ~once per tick.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from zinc import ZincClient
from zinc.environment import ZincClientEnvironment

client = ZincClient(
    api_key="<value>",
    environment=ZincClientEnvironment.PRODUCTION,
)

client.health.get_public_health()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

