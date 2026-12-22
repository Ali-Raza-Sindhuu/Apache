# Shared contract

Draft action list, taken from the project plan. Both people agree the exact
inputs and answers here before building against them.

A **read** returns a status. A **write** changes something and always opens the
owner site's own confirmation window.

| Site | Action | Type | Returns or does |
| --- | --- | --- | --- |
| Shop | `get_order_payment` | Read | Paid or unpaid, amount |
| Shop | `get_refund` | Read | Refund status, date, ARN |
| Shop | `resend_refund` | Write | Sends a failed refund again, once |
| Shop bank | `trace_payment` | Read | Received, sent, held or not found |
| Shop bank | `request_return` | Write | Asks the wrong receiver to agree |
| Customer bank | `trace_payment` | Read | Debited, reversed, posted or not found |
| Customer bank | `fix_payment` | Write | Completes, reverses or posts it, once |
| Customer bank | `get_freeze_reason` | Read | Reason and document needed |
| Customer bank | `submit_document` | Write | Sends a sample document for review |
