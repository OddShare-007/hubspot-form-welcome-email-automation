# HubSpot Form Lead to Welcome Email

This project documents a no-code workflow that sends a welcome email when someone submits a HubSpot form. Zapier connects the form/contact event in HubSpot to Gmail, which sends the email to the submitter.

> **Status:** Screenshots show a successful Zapier test run and a welcome email received in Gmail. The Zap is still marked **Draft** in the supplied evidence; publication and a separate end-to-end test after publication are not yet confirmed.

## Project files

```text
hubspot-form-welcome-email-automation/
├── docs/
│   └── flow-details.md
├── screenshots/
│   ├── hubspot-form-example-redacted.png
│   ├── hubspot-form-performance.png
│   ├── hubspot-submissions-list.png
│   ├── welcome-email-inbox.jpeg
│   ├── zap-gmail-action-test.png
│   └── zap-test-run-success-redacted.png
└── README.md
```

See [docs/flow-details.md](docs/flow-details.md) for the detailed setup and test procedure.

## Workflow at a glance

1. A visitor submits the HubSpot form.
2. Zapier receives the corresponding HubSpot event. Choose **New Form Submission** if it is available for the form; otherwise, use **New Contact**.
3. Zapier maps the contact's email address and first name into a Gmail **Send Email** action.
4. Gmail sends a short acknowledgment to the submitter.
5. A second submission with a different email is used to verify the published Zap end to end.

```text
HubSpot form submission
        ↓
HubSpot event in Zapier
        ↓
Gmail: Send Email to the HubSpot email address
```

## Email example

**Subject:** Thanks for reaching out

```text
Hi {{First Name}}, thanks for filling out the form.
I received your details and will get back to you within 24 hours.

{{Your Name}}
```

In Zapier, insert **First Name** using the HubSpot field picker rather than typing the placeholder literally. Set **From Name** to the sender name you want recipients to see.

## Build and test the Zap

1. In Zapier, create a Zap and select HubSpot as the trigger app.
2. Choose **New Form Submission** if the desired form is available. If not, choose **New Contact** and be aware it may also trigger for contacts created by other means.
3. Connect the HubSpot account that has access to the form. Submit the form once using a fresh email address you control, wait for the submission/contact to appear in HubSpot, then test the trigger and select that record.
4. Add Gmail as the action app and choose **Send Email**. Connect the intended Google account and grant the permissions required for this action.
5. Set **To** to the HubSpot **Email** field, set **From Name**, add the subject, and write the email body using the HubSpot **First Name** field.
6. Continue and test the Gmail action. Check the recipient inbox and Spam folder.
7. Name the Zap **HubSpot Form Lead to Welcome Email** and publish it.
8. Submit the form again with a different fresh email address you control. Allow for the polling interval shown by Zapier for your plan, then inspect Zap runs and confirm both steps succeeded and the email arrived.

Plan limits and polling intervals can change. If HubSpot or Gmail prompts for an upgrade, note the exact message and check the current plan requirements before proceeding. If the required HubSpot trigger is unavailable, an alternative such as Make can be evaluated; otherwise, document the email as a template and do not claim automatic delivery.

## Evidence provided

The supplied screenshots, with visible email addresses redacted where needed, are saved in [`screenshots/`](screenshots/):

- [HubSpot form example](screenshots/hubspot-form-example-redacted.png)
- [HubSpot form performance](screenshots/hubspot-form-performance.png) and [submissions list](screenshots/hubspot-submissions-list.png)
- [Gmail action test](screenshots/zap-gmail-action-test.png)
- [Successful Zap test run](screenshots/zap-test-run-success-redacted.png), showing both steps succeeded in a test run
- [Welcome email received in Gmail](screenshots/welcome-email-inbox.jpeg)

The evidence does **not** show a published Zap or a separate run triggered after publication. The inbox example also shows “Hi,” without a first name, so verify the First Name mapping and email body before publishing if personalization is required. Do not add screenshots containing unredacted personal or sensitive information, passwords, access tokens, or credentials.

## Important notes

- **New Contact** is broader than a form-submission trigger. Use **New Form Submission** when available and appropriate to ensure the Zap is tied to the intended form.
- Use test addresses you own or are authorized to use.
- A successful action test confirms the test email was sent; the separate post-publication submission verifies the complete live workflow.
- Do not describe the workflow as active until it has been published and the end-to-end test has succeeded.
