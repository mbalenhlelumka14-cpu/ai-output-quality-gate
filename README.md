# AI Output Quality Gate — Portfolio Demo

A self-directed prototype built by Mbalenhle Seeco using mock business data.

## What it demonstrates
- A business-first workflow: review an AI-drafted customer follow-up before it is sent.
- Required-field checks and a comparison against a sample approved price.
- A HOLD route when the draft contains a mismatch or missing information.
- Human approval remains mandatory; the demo does not send email.

## Run it
Open `index.html` in any modern web browser. No installation or account is required.

## Try it
The sample draft quotes $449 while the mock approved price for Growth Audit is $499. Click **Run quality checks** to see the mismatch flagged. Change the draft price to $499 and run the check again to see a pass. Remove a required field to test a hold.

## Honest scope and limitations
This is a front-end demonstration using fixed mock reference data and simple validation rules. It does not call an AI model, connect to a CRM, store customer information, or send messages. It is not represented as a production automation or client deployment. A production implementation would need secure integrations, authentication, access controls, audit logs, robust tests, and client-approved business rules.
