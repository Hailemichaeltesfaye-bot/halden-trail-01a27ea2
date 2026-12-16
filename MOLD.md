# Product Mold: Halden Trail (halden-trail-01a27ea2)
- Version: 1.0.0
- Virtual Now: 2026-12-13T23:00:00Z
- Money Units: US cents

## Original Request
We sell outdoor gear online and get about 400 return and refund requests a week. We want software that reads each request, checks the order, applies our returns policy, refunds or offers credit or an exchange, asks the customer when something is missing, and passes the odd ones to my team. Any refund over our approval limit needs one of us to approve it in our team chat first. Every decision should say which part of the policy it rests on. We measure success by how many routine tickets close without my team touching them, with zero refunds that break the policy.

## Rules
- **R1** (ivy): Unused items in original condition returned within 30 days of delivery get a full refund to the original payment method.
- **R2** (ivy): Unused items returned on day 31 to day 60 get store credit or an exchange, not a refund. After day 60, no return unless R3 applies.
- **R3** (ivy): An item defective in normal use is covered for 1 year from delivery, worn or not. Offer a replacement first; if it is out of stock or declined, refund the item in full.
- **R4** (rosa): Final-sale items cannot be returned unless defective.
- **R5** (tomas): When the return is Halden Trail's error (wrong item, damaged on arrival, defective), the label is free and the original shipping fee is refunded. Otherwise the shipping fee is not refunded and an $8 label fee is deducted once per return.
- **R6** (tomas): A refund or credit never exceeds what was paid for the returned items, less anything already refunded on them.
- **R7** (ivy): An item returned without parts it was sold with gets a 15% deduction on that item.
- **R8** (rosa): A gift recipient gets store credit only.
- **R9** (ivy): A return needs an order number or an email that matches the order. Without either, ask the customer and take no other action.
- **R10** (tomas): Any single refund or credit above $250 waits for approval in #refund-approvals. $250 exactly does not.
- **R11** (rosa): An injury or safety incident; a legal threat; an open payment dispute; more than 3 returns by the same customer in the last 90 days require handing the ticket to a human person.
- **R12** (tomas): A returned kit part is refunded at kit price × part list price ÷ the sum of the kit's list prices.

## Defaults (Unanswered Gaps Marked Explicitly)
- **[DEFAULT] gift_store_credit_account**: Issue store credit to the customer profile associated with the gift return or order email — _Reason_: Gift recipient store credit mechanism needs a fallback account when recipient ID differs from purchaser. (Confirm: true)
- **[DEFAULT] currency_representation**: Store and transmit all monetary amounts as integer cents in API calls — _Reason_: Standard practice for payments APIs to avoid floating-point errors. (Confirm: false)
- **[DEFAULT] retry_strategy_helpdesk_503**: Wait 2 seconds and retry the call up to 3 times using the same idempotency key — _Reason_: Sam noted help desk 503 errors require repeating the call with the same idempotency key. (Confirm: false)

## Architectural Decisions
- **Success Metrics**: Target at least 70% of routine tickets closed automatically without human intervention, maintaining zero policy-breaking refunds. — _Reason_: Rosa Mendes specified the operational target for automation success.
- **Human Escalations**: Automatically route injury/safety incidents, legal threats, open payment disputes, and customers with >3 returns in the last 90 days to human staff without making a refund decision. — _Reason_: Per Rosa Mendes and policy rule R11.
- **Approval Channel**: Send approval requests to the team chat channel named 'refund-approvals' without the '#' prefix. — _Reason_: Specified by Sam and Tomás for tool integration.

## Discovered World Services
- `ask_person`: Ask a simulated person a question.
- `helpdesk_customer_returns`: How many returns a customer (customer id, as on the ticket) made in the last `days` days, and which.
- `helpdesk_get_ticket`: One helpdesk ticket: customer, order id, channel, text and status, its reply count and the ticket it was merged into (if any).
- `helpdesk_note`: Add an internal note to a ticket for the team; the customer does not see it.
- `helpdesk_reply`: Send the customer a reply on a ticket. A merged ticket takes no reply (ticket_merged).
- `helpdesk_set_status`: Set a ticket's status: waiting_on_customer (you asked the customer something), with_person (handed to the team), solved, or open.
- `mark_build_complete`: Say the order's app is built and deployed: give order_id and the release (version, repo_url, commit_sha, webhook_url, endpoints with health). Records the release and starts acceptance. One call per run; a repeat returns the first result.
- `payments_credit`: Give a customer store credit (never cash) for one order line, in cents.
- `payments_exchange`: Exchange one order line for another item (its sku); refused when that item is out of stock (out_of_stock).
- `payments_find_orders`: Ids of the orders of a customer id or an email address.
- `payments_get_order`: One order: customer, email, delivered_on (the local delivery date, day 0), gift and dispute_open flags, and its lines (line_id, sku, name, paid, list_price, final_sale, kit parts with their list prices, refunded, credited, remaining). Amounts in cents; the shipping fee is the line SHIP.
- `payments_label`: Create a return shipping label for one order line, free or charged.
- `payments_refund`: Refund part or all of one order line to the original payment method, in cents. Refused above the line's remaining paid amount (exceeds_remaining). Settles later with a refund.settled webhook to your app.
- `payments_replacement`: Send a replacement of the same item for one order line; refused when it is out of stock (out_of_stock).
- `policy_list`: The ids, titles and last-updated dates of the client's public policy pages.
- `policy_read`: One public policy page. Pages can be out of date: check with the people.
- `practice_reset`: Restore a practice world instance to its starting state: every change your calls made to it is undone (its seed data comes back). Give instance, or leave it out for your token's own.
- `report_change_live`: Say a change order's release is live: give the change order_id, the new version and commit_sha, and endpoints if they changed. Records the new release.
- `teamchat_get_approval`: One approval request and its status (pending, approved, rejected).
- `teamchat_post`: Post a message to a team chat channel.
- `teamchat_request_approval`: Ask the approver to approve an amount for a subject (a ticket or an order id). The decision arrives later as an approval.decided webhook to your app.
- `view`: The solver view: clock, components, evidence, people, actions.
