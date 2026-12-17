# New Product Launch Feedback Tracking

**Salesforce Lightning project for Freshcrest Consumer Brands**, a fictional consumer goods company.

Launch staff capture retailer and consumer feedback, review open issues, and record resolutions. This is a declarative Salesforce app.

## What the app does

- The **Product Feedback** form captures product, feedback source, category, and comments. Each record gets an ID such as `FB-0004` and starts in **New**.
- **Open Feedback** shows records in **New** or **In Review**. **All Feedback** includes closed records and supports filtering by product and category.
- A validation rule requires a resolution note when a reviewer sets the status to **Closed**.

## Review the project

- [Problem statement and user stories](Problem%20Statement.md)
- [Implementation log, screenshots, and acceptance tests](https://docs.google.com/document/d/1fKPrey33JsvMuTT3TVN9fU9hNImRK5FspKobOx-6nXQ/edit)
- [39-second demo](https://drive.google.com/file/d/1JVez9umOSHteBEpWkKsy2hWZtVlpWBXu/view)

The [Salesforce metadata](metadata) was reconstructed from the tested Developer Edition configuration. It includes the Lightning app, object tab, page layout, fields, list views, and validation rule. The live app passed six acceptance checks. A fresh-org deployment of these files has not been run.

## Validate and deploy in a development org

With Salesforce CLI installed, run these commands from the repo root. Use an org where you have permission to deploy metadata. Replace `feedback-dev` if you already use that alias.

```sh
sf org login web --alias feedback-dev
sf project deploy start --metadata-dir metadata --single-package --target-org feedback-dev --dry-run
sf project deploy start --metadata-dir metadata --single-package --target-org feedback-dev
```

In the target org, use **Setup → App Manager → Launch Feedback → Edit → User Profiles** to make the app available to your test profile. Confirm that the profile can access Product Feedback and its fields and that **Product Feedback Layout** is assigned. Open **Launch Feedback** from the App Launcher and select **Product Feedback Records**.

Create a feedback record with fictional details, confirm that it defaults to **New**, and move it to **In Review**. Try to save **Closed** with an empty resolution note and verify the validation error. Enter a note, then confirm the closed record appears in **All Feedback** and drops out of **Open Feedback**.

[Salesforce CLI deployment reference](https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_project_deploy_start.html)
