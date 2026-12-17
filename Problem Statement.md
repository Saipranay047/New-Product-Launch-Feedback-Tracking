# New Product Launch Feedback Tracking

**Client** Freshcrest Consumer Brands (fictional)  
**Industry** Consumer goods  
**Platform** Salesforce Lightning

## Project overview

Freshcrest Consumer Brands needs a shared place to capture feedback from retailers and consumers during new product launches. The Salesforce app will let launch staff log feedback, review new and outstanding items, and record the outcome of each review. Each entry will include the product, feedback source, category, comments, and status.

## Problem statement

During a launch, feedback can arrive in retailer calls, store visits, and consumer support messages. When these comments are tracked separately, the launch team has to reconstruct what was reported and which issues still need attention. For example, two retailers might report damaged packaging at different stores while a consumer reports difficulty opening the same package. Freshcrest needs one queue where staff can find related reports, see what is under review, and find the outcome of closed items.

## Objectives

- Capture retailer and consumer feedback in a consistent format.
- Give launch reviewers a queue for new and in-progress feedback.
- Make it easy to find feedback by product, source, and category.
- Preserve review outcomes in the original record for later reference.

## Epics and user stories

### Epic 1 — Capture launch feedback

**US-01 — Log retailer feedback.** As a retail account representative, I want to record a store’s report of damaged packaging so the launch team can review the issue with the correct product and context.

**Acceptance criteria.** I can select Retailer as the source and Packaging as the category. Product, source, category, and comments are required. A new entry starts in New status.

**US-02 — Log consumer feedback.** As a consumer support agent, I want to log a caller’s comment about a newly launched product so the review team can distinguish consumer feedback from retailer feedback.

**Acceptance criteria.** I can select Consumer as the source, enter the product and comment, and see those values on the saved record.

### Epic 2 — Review and resolve feedback

**US-03 — Find open issues.** As a launch reviewer, I want a queue of New and In Review feedback so I can see which items need action and start reviewing an item.

**Acceptance criteria.** The Open Feedback view shows New and In Review records and displays each item’s product, source, category, and status. I can update a New record to In Review.

**US-04 — Document a resolution.** As a launch reviewer, I want to record what the team did about a packaging complaint so a colleague can answer a follow-up from the retailer.

**Acceptance criteria.** Closing an item requires a resolution note. A Closed item drops out of Open Feedback and remains accessible in All Feedback with its resolution note.

**US-05 — Review feedback for one product.** As a product manager, I want to narrow the list by product and category so I can review related complaints before the next launch meeting.

**Acceptance criteria.** I can filter feedback to a selected product and category and see the matching records and their current statuses.

[Source project brief, row 166](https://docs.google.com/spreadsheets/d/1MP8Bep7H--_Oa6U8_wEbZNOd_lfFhw6KSd6yKTDOWcM/edit?gid=1249925717#gid=1249925717&range=A166:D166)
