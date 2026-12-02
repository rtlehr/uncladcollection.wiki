## Purpose

This guide explains how to use the Unclad Collection sponsorship and advertising pipeline from the first advertiser contact through proposal acceptance, campaign setup, creative approval, billing, public ad delivery, and performance review.

The workflow is designed so that sales activity, advertiser access, inventory, proposals, campaigns, creatives, invoices, payments, and reporting remain connected but controlled.

---

# 1. Advertising Pipeline Overview

The complete advertising workflow is:

1. Create or identify the advertiser.
2. Add advertiser portal members.
3. Create a sponsorship lead.
4. Record sales activities and follow-up dates.
5. Create or select a sponsorship package.
6. Check advertising inventory.
7. Create a sponsorship proposal.
8. Send the proposal to the advertiser.
9. Advertiser reviews and accepts or declines the proposal.
10. Admin converts an accepted proposal.
11. Conversion creates the advertising campaign, placement reservations, and invoice.
12. Create and upload campaign creatives.
13. Review and approve the creatives.
14. Issue the invoice and collect payment.
15. Activate and schedule the campaign.
16. Ads render in eligible public placements.
17. Review impressions, clicks, revenue, billing, and campaign performance.

---

# 2. Required Access and Permissions

Advertising administration is controlled by dedicated permissions.

Depending on the user’s responsibilities, they may need some or all of the following:

- `view_advertising`
- `manage_advertisers`
- `manage_ad_campaigns`
- `approve_ad_campaigns`
- `manage_ad_placements`
- `view_advertising_reports`
- `view_advertising_billing`
- `manage_advertising_invoices`
- `record_advertising_payments`
- `refund_advertising_payments`
- `view_sponsorship_sales`
- `manage_sponsorship_packages`
- `manage_sponsorship_leads`
- `manage_sponsorship_proposals`
- `manage_ad_inventory`
- `convert_sponsorship_proposals`

Advertiser portal users do not receive these admin permissions. Their access is controlled through advertiser memberships and portal roles.

---

# 3. Create the Advertiser

Go to:

```text
Admin → Advertisers
```

Or open:

```text
/admin/advertisers
```

## Steps

1. Select **Create Advertiser**.
2. Enter the advertiser organization name.
3. Add primary contact information.
4. Add billing contact information.
5. Add address and business information as available.
6. Add internal notes when needed.
7. Save the advertiser.

## Recommended practice

Create one advertiser record per organization. Do not create a new advertiser record for every campaign.

Examples:

- A resort company should have one advertiser record.
- A travel agency should have one advertiser record.
- An agency managing several brands may need separate advertiser records if contracts and billing must remain separate.

---

# 4. Add Advertiser Portal Members

Open the advertiser record and select **Edit Advertiser**.

The advertiser form includes a **Portal Members** section.

## Steps

1. Select an existing site user.
2. Assign the appropriate advertiser portal role.
3. Mark the primary owner when applicable.
4. Save the advertiser.

## Portal roles

### Advertiser Owner

Best for the main advertiser contact.

Can generally:

- View the advertiser dashboard
- View campaigns
- Manage creatives
- View invoices
- Make payments
- View reports
- Manage account contacts
- Accept or decline proposals

### Billing Contact

Best for accounting staff.

Can generally:

- View invoices
- View payment history
- Pay outstanding invoices
- Review refunds

Should not receive campaign-editing access unless separately needed.

### Campaign Manager

Best for the advertiser’s marketing lead.

Can generally:

- View campaigns
- Manage creatives
- Review performance
- Accept or decline proposals

### Creative Contributor

Best for a designer or content contributor.

Can generally:

- View campaign creative requirements
- Upload creatives
- Edit eligible creative submissions
- Review approval feedback

### Report Viewer

Best for executives or stakeholders who need read-only access.

Can generally:

- View campaign performance
- View campaign information
- View proposal details

Cannot accept proposals or manage creatives.

---

# 5. Create Sponsorship Packages

Go to:

```text
Admin → Sponsorship Packages
```

Or open:

```text
/admin/sponsorship-packages
```

Sponsorship packages are reusable commercial offerings.

## Example packages

- Homepage Sponsor
- Blog Sponsor
- Asset Gallery Sponsor
- Monthly Brand Partner
- Seasonal Sponsor
- Event Sponsor
- Custom Campaign Package

## Steps

1. Select **Create Sponsorship Package**.
2. Enter the package name.
3. Add a clear description.
4. Set the normal duration.
5. Set the base price.
6. Set a package price if discounted.
7. Set impression or click goals when applicable.
8. Set the included creative count.
9. Add billing terms.
10. Assign the placements included in the package.
11. Add internal sales notes.
12. Mark the package active.
13. Save the package.

## Recommended practice

Use packages for repeatable products. Use custom proposal line items for one-time arrangements.

---

# 6. Review Advertising Placements and Inventory

Go to:

```text
Admin → Ad Placements
```

Or open:

```text
/admin/ad-placements
```

Inventory can be reviewed at:

```text
/admin/ad-inventory
```

## Placements define

- Placement name
- Placement code
- Width and height
- Media compatibility
- Maximum active campaign capacity
- Pricing information
- Eligibility rules
- Active or inactive state

## Current public placement examples

```text
homepage-below-hero
asset-gallery-inline
blog-index-inline
blog-article-after-content
```

## Before creating a proposal

Check:

1. The requested placement is active.
2. The placement supports the requested media type.
3. The campaign dates do not exceed placement capacity.
4. Existing reservations do not create a conflict.
5. The selected sponsorship package includes compatible placements.

---

# 7. Create a Sponsorship Lead

Go to:

```text
Admin → Sponsorship Leads
```

Or open:

```text
/admin/sponsorship-leads
```

## Steps

1. Select **Create Lead**.
2. Select or create the advertiser.
3. Enter the lead title or opportunity name.
4. Choose the lead source.
5. Assign a sales owner.
6. Enter the estimated value.
7. Set the probability.
8. Set the target close date.
9. Set the current sales stage.
10. Set the next follow-up date.
11. Add notes.
12. Save the lead.

## Suggested sales stages

- New
- Contacted
- Qualified
- Proposal
- Negotiation
- Won
- Lost

## Recommended practice

Update the stage as the opportunity progresses. This improves pipeline forecasting and follow-up reporting.

---

# 8. Record Sales Activities

Open the sponsorship lead.

Use sales activities to create a running history.

## Examples

- Introductory email sent
- Discovery call completed
- Media kit shared
- Pricing discussed
- Proposal requested
- Follow-up scheduled
- Objection received
- Contract terms discussed
- Opportunity lost

## Steps

1. Add the activity type.
2. Add the activity date.
3. Enter the activity notes.
4. Set the next follow-up date when applicable.
5. Save the activity.

## Recommended practice

Record meaningful interactions instead of keeping the complete history only in personal email or notes.

---

# 9. Create a Sponsorship Proposal

Go to:

```text
Admin → Sponsorship Proposals
```

Or create the proposal from the lead.

## Steps

1. Select the advertiser.
2. Select the related sponsorship lead.
3. Select a sponsorship package when applicable.
4. Enter the proposal title.
5. Set the proposed campaign dates.
6. Add the expiration date.
7. Add proposal line items.
8. Review subtotal, discount, tax, and total.
9. Add terms and notes.
10. Save the proposal as **Draft**.

## Proposal line items may include

- Sponsorship package
- Placement fee
- Flat campaign fee
- CPM inventory
- CPC inventory
- Creative production fee
- Premium positioning
- Seasonal sponsorship
- Custom service

## Before sending

Confirm:

- Advertiser is correct
- Dates are correct
- Placements are available
- Pricing is correct
- Discount and tax are correct
- Expiration date is reasonable
- Terms are included
- Proposal total matches the agreed offer

---

# 10. Send the Proposal

Open the draft proposal and select the action to mark or send it as **Sent**.

The proposal becomes available in the advertiser portal.

Advertiser portal URL:

```text
/advertiser/proposals
```

Proposal detail:

```text
/advertiser/proposals/{proposal}
```

## Important

Once sent, the proposal should not be casually changed. Material changes should be handled through a revised proposal or a controlled reopening process.

---

# 11. Advertiser Reviews the Proposal

The advertiser signs into the advertiser portal.

They can review:

- Proposal title
- Package
- Campaign dates
- Placements
- Line items
- Discounts
- Tax
- Total
- Expiration date
- Terms
- Notes

Only authorized advertiser roles can respond.

Normally:

- Advertiser Owner can accept or decline.
- Campaign Manager can accept or decline.
- Other roles may have read-only access.

---

# 12. Advertiser Accepts the Proposal

To accept, the advertiser must provide:

- Signer name
- Signer title
- Signer email
- Signer company
- Terms acknowledgment

The system records:

- Acceptance timestamp
- Portal user
- IP address
- User agent
- Signer information
- Terms acknowledgment
- Proposal status history

## Acceptance requirements

The proposal must:

- Belong to the advertiser’s organization
- Have status `sent`
- Not be expired
- Not already be accepted
- Not already be declined
- Not already be converted
- Be accepted by an authorized portal role

Acceptance does not automatically create the live campaign. Admin still controls conversion.

---

# 13. Advertiser Declines the Proposal

The advertiser may decline the proposal through the portal.

A decline reason is required.

The system records:

- Decline timestamp
- Declining portal user
- Decline reason
- Status history

After a decline, the sales team should review the reason and decide whether to create a revised proposal.

---

# 14. Convert the Accepted Proposal

Go to:

```text
Admin → Sponsorship Proposals
```

Open the accepted proposal and select **Convert Proposal**.

## Conversion creates

- Advertising campaign
- Campaign placement assignments
- Inventory reservations
- Advertising invoice

## Conversion checks

The system should revalidate:

- Proposal is accepted
- Proposal has not already been converted
- Placement inventory remains available
- Campaign dates are valid
- Placement capacity is not exceeded
- Proposal values are preserved

## Important

A proposal can only be converted once.

After conversion, confirm that the created campaign and invoice contain the expected values.

---

# 15. Review the New Advertising Campaign

Go to:

```text
Admin → Ad Campaigns
```

Or open:

```text
/admin/ad-campaigns
```

## Confirm

- Advertiser
- Campaign name
- Start date
- End date
- Pricing model
- Budget
- Contract value
- Impression goal
- Click goal
- Assigned placements
- Status
- Approval state

## Campaign status workflow

Typical progression:

1. Draft
2. Submitted
3. Approved
4. Scheduled or active
5. Completed

Rejected campaigns should include a rejection reason.

Campaign approval and invoice payment are separate controls. A paid invoice does not automatically approve a campaign.

---

# 16. Manage Campaign Creatives

Open the campaign and select **Manage Creatives**.

Creative library URL:

```text
/admin/ad-campaigns/{campaign}/creatives
```

Add a creative:

```text
/admin/ad-campaigns/{campaign}/creatives/create
```

Advertisers may also manage eligible creatives through:

```text
/advertiser/campaigns/{campaign}/creatives
```

## Creative information

A creative may include:

- Creative name
- Media type
- Headline
- Body copy
- CTA label
- Destination URL
- Alternative text
- Placement
- Status
- Rejection reason

---

# 17. Upload an Image Creative

All image creative uploads must use the existing image editor.

## Steps

1. Select the placement.
2. Upload the source image.
3. The image editor opens using the placement dimensions and aspect ratio.
4. Adjust:
   - Crop
   - Zoom
   - Position
   - Rotation where available
5. Review the preview.
6. Choose the edited version.
7. Complete the creative text fields.
8. Add meaningful alternative text.
9. Save the creative.

## Storage behavior

The system retains:

```text
Original source image
Edited placement-ready image
```

This allows the image to be reopened and recropped later.

## Important

Do not stretch a creative into a placement with a different aspect ratio. Create a separate placement-ready version when necessary.

---

# 18. Upload a Video Creative

For a video creative:

1. Select a video-compatible placement.
2. Upload the video file.
3. Add the destination URL.
4. Add a useful accessible label or alternative description.
5. Review the preview.
6. Save the creative.

Video creatives do not use the still-image crop editor.

---

# 19. Submit the Creative for Approval

Creative statuses include:

- Draft
- Submitted
- Approved
- Rejected

## Steps

1. Review the creative preview.
2. Confirm placement compatibility.
3. Confirm destination URL.
4. Confirm alternative text.
5. Submit for approval.

## Approval review

The reviewer should verify:

- Image or video displays correctly
- Dimensions match the placement
- Text is accurate
- Destination URL is safe and valid
- CTA is appropriate
- Alternative text is meaningful
- Creative follows site standards
- Campaign and placement are correct

Rejected creatives should include a clear rejection reason.

Approved creatives have editing and deletion safeguards. Material changes should generally require another review.

---

# 20. Review the Advertising Invoice

Go to:

```text
Admin → Advertising Invoices
```

Or open:

```text
/admin/advertising-invoices
```

## Invoice statuses

- Draft
- Issued
- Partially Paid
- Paid
- Overdue
- Void
- Refunded

## Invoice fields

- Invoice number
- Advertiser
- Campaign
- Issue date
- Due date
- Line items
- Subtotal
- Discount
- Tax
- Total
- Paid amount
- Refunded amount
- Outstanding balance

## Before issuing

Confirm:

- Advertiser and campaign are correct
- Line items match the accepted proposal
- Dates are correct
- Tax and discount are correct
- Total matches the accepted proposal
- Payment terms are clear

---

# 21. Issue the Invoice

Open the draft invoice and issue it.

After issue:

- It becomes visible in the advertiser portal.
- The advertiser can review the balance.
- Eligible portal users can make payment.
- The invoice should no longer be casually edited.

Advertiser invoice list:

```text
/advertiser/invoices
```

Invoice detail:

```text
/advertiser/invoices/{invoice}
```

---

# 22. Record a Manual Payment

For check, bank transfer, or other offline payment:

1. Open the invoice.
2. Select **Record Payment**.
3. Enter the payment amount.
4. Enter the payment date.
5. Select or enter the payment method.
6. Add the reference number.
7. Add notes.
8. Save the payment.

The invoice status and balance update automatically.

Partial payments are supported.

---

# 23. Accept a Stripe Payment

From the advertiser portal, an authorized user can pay the outstanding invoice balance through Stripe Checkout.

## Flow

1. Advertiser opens the invoice.
2. Selects **Pay Invoice**.
3. Stripe Checkout opens.
4. Advertiser completes payment.
5. Stripe webhook confirms the payment.
6. Advertising payment record is created or updated.
7. Financial transaction is created for reconciliation.
8. Invoice balance and status update.

Webhook processing is designed to be idempotent so the same Stripe event should not create duplicate payments.

---

# 24. Record a Refund

Open the paid or partially paid invoice.

## Steps

1. Select the payment.
2. Select **Refund**.
3. Enter the refund amount.
4. Enter the refund reason.
5. Confirm the refund.
6. Save.

## Rules

- Refunds cannot exceed total payments received.
- Invoice balances and statuses update after the refund.
- Financial reconciliation records the refund.
- A full refund may move the invoice to `refunded`.

---

# 25. Activate and Schedule the Campaign

Before public delivery, confirm:

- Campaign is approved
- Campaign is active
- Current date is within the campaign schedule
- Placement is active
- Inventory reservation is valid
- Creative is approved
- Creative matches placement dimensions
- Media file exists
- Destination URL is valid

Only campaigns and creatives meeting all eligibility rules are delivered publicly.

---

# 26. Public Ad Delivery

Approved ads may display in configured placements such as:

```text
homepage-below-hero
asset-gallery-inline
blog-index-inline
blog-article-after-content
```

The delivery system:

- Selects eligible campaigns
- Enforces schedules
- Enforces placement capacity
- Enforces approved creative status
- Checks media compatibility
- Uses campaign priority for weighted rotation
- Records impressions
- Records clicks
- Tracks anonymous sessions
- Suppresses duplicate impressions through analytics safeguards
- Displays nothing when no eligible creative exists

Ads are labeled as sponsored content.

---

# 27. Review Campaign Performance

Administrators can review advertising analytics through the campaign reporting area.

Advertisers can review their reports at:

```text
/advertiser/reports
```

## Core metrics

- Impressions
- Unique viewers
- Clicks
- Click-through rate
- Campaign schedule
- Placement activity
- Influenced buyers
- Influenced orders
- Influenced revenue
- Revenue per viewer

## Important interpretation

Influenced revenue is an influence signal. It connects later marketplace activity to registered users who interacted with the campaign during the reporting period. It does not prove the ad directly caused the purchase.

---

# 28. Monitor Inventory

Open:

```text
/admin/ad-inventory
```

Use inventory reporting to review:

- Current reservations
- Future reservations
- Placement capacity
- Available dates
- Conflicts
- Expiring holds
- Committed campaigns

## Recommended practice

Review inventory before:

- Sending a proposal
- Accepting a major date change
- Converting a proposal
- Extending a campaign
- Adding another campaign to a limited placement

---

# 29. Monitor the Sales Pipeline

Open:

```text
/admin/sponsorship-leads
```

Regularly review:

- Leads without follow-up dates
- Overdue follow-ups
- High-value opportunities
- Proposals nearing expiration
- Negotiations without recent activity
- Lost reasons
- Forecast value by stage and probability

## Recommended weekly process

1. Review new leads.
2. Review overdue follow-ups.
3. Review proposals awaiting advertiser response.
4. Review accepted proposals awaiting conversion.
5. Review campaigns awaiting creatives.
6. Review invoices awaiting payment.
7. Review campaigns nearing their start date.
8. Review active campaign performance.

---

# 30. End-to-End Checklist

Use this checklist for every sponsorship opportunity.

## Advertiser setup

- [ ] Advertiser record exists
- [ ] Primary contact is correct
- [ ] Billing contact is correct
- [ ] Portal users are assigned
- [ ] Portal roles are appropriate

## Sales process

- [ ] Lead created
- [ ] Sales owner assigned
- [ ] Stage is current
- [ ] Estimated value entered
- [ ] Follow-up date entered
- [ ] Activities recorded

## Package and inventory

- [ ] Package selected or custom offer defined
- [ ] Placements are compatible
- [ ] Dates are available
- [ ] Capacity is available
- [ ] Pricing is confirmed

## Proposal

- [ ] Proposal created
- [ ] Line items reviewed
- [ ] Discount and tax reviewed
- [ ] Terms included
- [ ] Expiration date entered
- [ ] Proposal sent
- [ ] Advertiser accepted
- [ ] Acceptance audit record exists

## Conversion

- [ ] Accepted proposal converted
- [ ] Campaign created
- [ ] Placement assignments created
- [ ] Inventory reservations created
- [ ] Invoice created
- [ ] Duplicate conversion prevented

## Creative

- [ ] Correct placement selected
- [ ] Image editor used for image creative
- [ ] Original image retained
- [ ] Edited image saved
- [ ] Destination URL verified
- [ ] Alternative text entered
- [ ] Creative submitted
- [ ] Creative approved

## Billing

- [ ] Invoice reviewed
- [ ] Invoice issued
- [ ] Payment recorded
- [ ] Balance verified
- [ ] Financial transaction reconciled
- [ ] Refunds recorded when applicable

## Delivery

- [ ] Campaign approved
- [ ] Campaign active
- [ ] Schedule is correct
- [ ] Placement active
- [ ] Creative approved
- [ ] Public placement tested
- [ ] Impression tracking tested
- [ ] Click tracking tested

## Reporting

- [ ] Campaign metrics reviewed
- [ ] Advertiser can access reports
- [ ] Billing history reviewed
- [ ] Inventory updated
- [ ] Sales opportunity closed as won

---

# 31. Troubleshooting

## Advertiser cannot access the portal

Check:

- User account exists
- Email is verified
- User is assigned to the advertiser
- Membership is active
- Portal role is assigned
- User is accessing the correct advertiser organization

## Advertiser cannot accept a proposal

Check:

- Proposal status is `sent`
- Proposal has not expired
- Proposal belongs to the advertiser
- User is Owner or Campaign Manager
- Proposal has not already been accepted, declined, or converted
- Signer fields are complete
- Terms acknowledgment is checked

## Proposal cannot be converted

Check:

- Proposal is accepted
- Proposal has not already been converted
- Placement inventory remains available
- Dates are valid
- Capacity is not exceeded
- Placement assignments are valid

## Creative cannot be approved

Check:

- Creative was submitted
- Placement is selected
- Image dimensions are compatible
- Rendered file exists
- Destination URL is valid
- Required alternative text is present
- Campaign is valid

## Ad is not appearing publicly

Check:

- Placement is active
- Campaign is active
- Campaign status is approved
- Current date is within the campaign schedule
- Campaign is assigned to the placement
- Creative is approved
- Creative dimensions match
- Media file exists
- Destination URL is valid
- Placement has not exceeded active-campaign capacity

## Invoice cannot accept payment

Check:

- Invoice is issued or partially paid
- Invoice is not void
- Outstanding balance is greater than zero
- Payment amount does not exceed the balance
- Stripe configuration is complete for online payment

## Analytics show no activity

Check:

- Public placement is rendering
- Impression endpoint is available
- Click endpoint is available
- Analytics events are being stored
- Bot filtering is not excluding the test request
- Reporting period includes the event dates
- Campaign and creative identifiers are present

---

# 32. Recommended Operating Rhythm

## Daily

- Review new leads
- Review overdue follow-ups
- Review proposals awaiting response
- Review creatives awaiting approval
- Review invoices awaiting payment
- Review campaigns beginning soon

## Weekly

- Review pipeline forecast
- Review inventory capacity
- Review accepted proposals awaiting conversion
- Review active campaign performance
- Review billing reconciliation
- Review campaigns nearing completion

## Monthly

- Review package pricing
- Review placement performance
- Review advertiser retention
- Review campaign renewal opportunities
- Review inventory utilization
- Review unpaid and overdue invoices
- Review revenue by advertiser and package

---

# 33. Final Notes

The advertising platform intentionally separates:

```text
Internal Marketing Campaigns
```

from:

```text
Paid Advertising Campaigns
```

Internal marketing campaigns remain under the existing site-promotion system. Paid advertising campaigns use the advertiser, proposal, inventory, creative, billing, delivery, portal, and reporting workflows described in this guide.

This separation protects financial reporting, advertiser access, campaign approval, and public ad delivery from becoming mixed with internal promotional content.
