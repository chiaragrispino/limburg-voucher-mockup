# Limburg Tourism Voucher Project — Mockup

This n8n workflow generates a PDF from a form submission.  
It copies a Google Docs template, replaces placeholders with the submitted data, and saves the final PDF to Google Drive.

## What it does
- Collects data from an n8n Form Trigger.
- Copies a Google Docs template.
- Replaces placeholders with form responses.
- Converts the document to PDF.
- Uploads the PDF to a Google Drive folder.

## Fields used
- Company name
- Chamber of Commerce number
- Salutation
- First name
- Last name
- E-mail
- Phone number

## How to use
1. Import the `voucher-mockup-workflow.json` into n8n.
2. Update the Google Docs template ID in the “Make Copy of Template” node.
3. Save the workflow and test it with the sample form.
4. The generated PDF will appear in your Google Drive.
