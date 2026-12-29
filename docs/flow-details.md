# Flow details

## Purpose

Send a brief confirmation email through Gmail after a visitor submits a HubSpot form. Zapier passes the submitter's email address and first name from the HubSpot trigger to the Gmail action.

## Requirements

- Access to the HubSpot account and form
- A Zapier account with access to the required HubSpot trigger and Gmail action
- A Google account authorized to send the email
- Fresh test email addresses that you own or are authorized to use

Zapier plan availability, polling intervals, and app permissions may vary. Check the current plan and connection prompts shown in the accounts being used.

## Current evidence status

The provided screenshots show a successful Zapier **test** run with the HubSpot trigger and Gmail action, plus a welcome email received in Gmail. The Zap is marked **Draft** in the screenshots. They do not establish that it was published or that a second form submission triggered a live, post-publication run.

The received email screenshot shows the greeting as “Hi,” without a first name. Confirm that the Gmail body uses the HubSpot **First Name** field and that the value is present before publishing if a personalized greeting is expected.

## Configure the trigger

1. In Zapier, select **Create** → **Zap**.
2. Select **HubSpot** as the trigger app.
3. Select **New Form Submission** if that event is offered and the intended form is available in its configuration. This most directly ties the workflow to the form.
4. If the form-submission event is unavailable, use **New Contact**. This may also fire for contacts created outside the form, so confirm that behavior is acceptable.
5. Connect the HubSpot account that has access to the form.
6. Submit the form with a fresh email address you control. Wait for HubSpot to record the submission/contact.
7. Test the trigger in Zapier and select the record containing that test email address.

## Configure the Gmail action

1. Add **Gmail** as the action app and select **Send Email**.
2. Connect the Google account that should send the email. Grant the permissions required for this action; avoid granting unrelated permissions.
3. Set **To** to the HubSpot trigger's **Email** field.
4. Set **From Name** to the sender's preferred name.
5. Set the subject to **Thanks for reaching out**.
6. Use a short message such as:

   ```text
   Hi [HubSpot First Name], thanks for filling out the form.
   I received your details and will get back to you within 24 hours.

   [Your Name]
   ```

   Replace the bracketed first name with the **First Name** field from HubSpot using Zapier's field picker. Replace the signature with the sender's name.
7. Continue and test the action. Check the test recipient's inbox and Spam folder.

## Publish and verify the full flow

1. Name the Zap **HubSpot Form Lead to Welcome Email**.
2. Publish the Zap.
3. Submit the HubSpot form again using a different fresh email address you control.
4. Wait for Zapier to detect the event. The polling interval depends on the current Zapier plan and may be shown in the account.
5. Open Zap runs and confirm that the HubSpot trigger and Gmail action both show success.
6. Confirm the second test email arrived at the address used for the submission, including checking Spam.

Keep the trigger and action test separate from this post-publication test: the latter verifies the full live flow.

## Evidence to capture

Evidence supplied is saved in the repository's `screenshots/` folder:

1. [HubSpot form example](../screenshots/hubspot-form-example-redacted.png)
2. [HubSpot form performance](../screenshots/hubspot-form-performance.png) and [submissions list](../screenshots/hubspot-submissions-list.png)
3. [Gmail action test](../screenshots/zap-gmail-action-test.png)
4. [Successful Zap test run](../screenshots/zap-test-run-success-redacted.png)
5. [Received welcome email](../screenshots/welcome-email-inbox.jpeg)

The provided evidence does not include a published Zap overview or a post-publication live run. Direct identifiers were redacted in the saved screenshots where visible. Redact personal or sensitive data from any additional screenshots; never include passwords, access tokens, or credentials.

## Troubleshooting and honest reporting

- If Zapier does not offer **New Form Submission** or does not list the form, check the connected HubSpot account and available trigger configuration. Use **New Contact** only if its broader trigger behavior is acceptable.
- If Zapier requests an upgrade for either app or event, record the exact message and verify the account's current plan requirements. Do not represent an inaccessible or unpublished Zap as working.
- If the required Zapier path is unavailable, evaluate Make as an alternative. If automation cannot be tested, retain this as a documented email template and clearly state that it is not automatically sent.
- If the trigger or action test fails, resolve the connection, field mapping, or permission issue before publishing and claiming success.
