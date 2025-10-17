# Setup Instructions

## 1. Google Docs Template
- Open the example Google Docs template or create your own with the placeholders:
  ```
  {{company_name}}
  {{kvk_number}}
  {{salutation}}
  {{first_name}}
  {{last_name}}
  {{email}}
  {{phone}}
  ```

## 2. Copy and Set the Template ID
- Copy the Google Docs template into your Drive.
- Get the file ID from the URL:  
  Example: `https://docs.google.com/document/d/FILE_ID/edit`
- In n8n, open the **“Make Copy of Template”** node.
- Replace the template ID with your own.

## 3. Test the Workflow
- Submit the form with sample data.
- Check your Drive folder for the generated PDF.

## 4. Optional
- Change the folder ID in the last node to store PDFs in a specific folder.
- Share the folder with your team if needed.
