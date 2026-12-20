# Procurement and Finance Management

## 1. Purpose

The finance module begins with procurement management and creates a traceable workflow from a member's request through grouping, purchasing, payment, and supporting documentation.

There is no faculty approval layer in the described TARSR process. The platform should rely on designated team roles and recorded accountability.

## 2. Procurement workflow overview

1. A member raises a purchase request.
2. A request is reviewed or collected by the relevant lead.
3. Leads group multiple requests into a procurement group.
4. Members can continue submitting requests to an open group until its closing point.
5. The group closes.
6. The platform generates a consolidated purchase list.
7. An authorised senior role processes the list for purchasing.
8. Items are purchased.
9. Whoever pays records the payment and uploads proof.
10. Bills, invoices, and payment records are linked to the procurement records.
11. Finance analytics are updated.

The exact approval checkpoints are still to be confirmed. The current agreed direction is that designated senior roles can process procurement without external faculty approval.

## 3. Purchase requests

Any member should be able to raise a purchase request.

Suggested fields:
- Item name.
- Description and specifications.
- Quantity.
- Unit, if applicable.
- Estimated unit cost.
- Estimated total cost.
- Purpose or justification.
- General expense category.
- Related domain, project, or activity, where applicable.
- Required-by date.
- Requesting member.
- Attachments or reference links.

A request should have a traceable status, such as:
- Submitted.
- Under review.
- Added to purchase group.
- Approved for purchase.
- Rejected.
- Purchased / fulfilled.
- Partially fulfilled.
- Cancelled.

The exact status transitions can be refined.

## 4. General expense categories

The requester should select a general category rather than being forced to choose a highly specific tool or a single technical domain.

Initial category examples:
- Electronics.
- Manufacturing.
- Hardware.
- Software.
- Mechanical components.
- Raw materials.
- Logistics and transport.
- Safety and field operations.
- Administrative.
- Other.

These are initial examples, not a final locked category list. Categories should be configurable by authorised leadership.

The platform should separately support domain and project associations where useful. An expense category is not the same thing as a domain.

## 5. Purchase request grouping

Leads should be able to group multiple members' requests into a single procurement group.

Example:
- Member A requests two electronic components.
- Member B requests three manufacturing materials.
- Member C requests one hardware item.
- A lead groups all six requested item lines into “January Procurement”.
- The group remains open until 12 January.
- Members can add further requests before closure.
- On 12 January, the group closes and a consolidated list can be forwarded for purchasing.

Each group should have:
- Group name.
- Description or purpose.
- Created by.
- Responsible lead.
- Opening date.
- Closing deadline.
- Current status.
- Included requests.
- Consolidated item list.
- Estimated total cost.
- Notes and attachments.

A request may contain several item lines. The consolidated list should preserve the original requester and source request for each line.

### 5.1 Group closing

At the closing point:
- No new requests should be added to the closed group.
- The platform generates a final consolidated list.
- The lead can review quantities and duplicates.
- The list can be processed for purchasing.
- The original individual requests remain accessible.

Whether closure happens automatically at the configured deadline, manually, or with both options is an **Open decision**. The group must not silently change its contents after finalisation; later additions should be handled through a new group or an explicitly reopened group with an audit entry.

## 6. Purchasing and order tracking

After a group is closed, authorised senior roles can process the consolidated purchase list.

The platform should be able to record:
- Whether the list has been sent for purchasing.
- Vendor or supplier, where known.
- Order or purchase reference.
- Purchase date.
- Expected delivery date, if known.
- Actual purchased quantity.
- Unavailable or substituted items.
- Fulfilment status.
- Related bill or invoice.

The exact purchasing execution process (whether the platform itself places orders or merely prepares and tracks orders) has not been specified. The current requirement is to prepare, forward, and monitor the consolidated purchase list.

## 7. Payment recording

The person who actually pays should be able to create the payment record, even if they are not the original requester or procurement lead.

The payment form should capture:
- Actual amount paid.
- Paid by.
- Payment date and time.
- Payment method (UPI, cash, bank transfer, card, or other).
- General expense category.
- Related domain or team area, where applicable.
- Related project, if applicable.
- Related purchase group.
- Related purchase request or item lines.
- Payment proof.
- Bill or invoice.
- Notes.

The platform should automatically record the submitting member and submission timestamp. The actual payment date/time should be captured as a distinct field if it differs from the upload time.

## 8. Payment proof and attachments

Payment proof may be:
- Screenshot.
- Image or photograph.
- PDF.
- Other approved document format.

The bill or invoice may be a separate attachment from the payment proof.

Where available, retain:
- UPI/payment QR or transaction reference visible in the proof.
- Transaction ID/reference.
- Payment screenshot or receipt.
- Bill/invoice photo or PDF.

The system must not treat an uploaded QR code alone as proof that a payment was completed. The payment record should include the actual amount and the evidence available.

## 9. Payment accountability

A payment record should identify:
- Who paid.
- How much was paid.
- When the payment occurred.
- What the payment was for.
- Which category it belongs to.
- Which domain or project benefited.
- Which request or purchase group it fulfils.
- Which supporting documents were uploaded.

A separate payment verification or reconciliation step has not yet been confirmed and remains an **Open decision**.

## 10. Finance documentation

Procurement and payment records should link directly to the central documentation system.

Opening a purchase group should make it possible for an authorised user to access:
- Original requests.
- Consolidated item list.
- Purchase details.
- Payment entries.
- Payment proofs.
- Bills and invoices.
- Outstanding or unfulfilled items.

The user should not have to search a separate folder manually to find the financial evidence associated with a purchase.

## 11. Finance analytics

The system should generate:
- Total expenditure.
- Expenditure by general category.
- Expenditure by domain or team area.
- Expenditure by project.
- Expenditure by purchase group.
- Member-wise payment records.
- Pending purchase requests and estimated costs.
- Approved/estimated versus actual expenditure, where approval data exists.
- Paid, unpaid, partially paid, and pending purchase totals.
- Purchase history over selected time periods.

Reports should support filtering by date range, category, domain, project, member, supplier, and purchase group where data is available.

## 12. Exports

Authorised users should be able to generate a consolidated procurement/finance report containing:
- Requests and requesters.
- Items and quantities.
- Purchase groups.
- Vendors and order information, where recorded.
- Actual costs.
- Payers and payment dates.
- Payment proofs and invoices.
- Categories and project/domain associations.
- Outstanding items and payments.

The preferred export formats (PDF, spreadsheet, CSV) can be finalised during detailed design.
