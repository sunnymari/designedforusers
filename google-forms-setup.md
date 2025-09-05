# Google Forms Integration Setup

## Step 1: Create Google Form

1. Go to [Google Forms](https://forms.google.com)
2. Create a new form with these fields:
   - **Name** (Short answer, required)
   - **Email** (Short answer, required)
   - **Company** (Short answer)
   - **Service** (Multiple choice, required)
     - Engineering User Research
     - Applied AI Implementations
     - AI Consulting
     - Social Media Management
   - **Message** (Paragraph, required)

## Step 2: Get Form URL and Entry IDs

### Get Form URL:
1. Click "Send" in your Google Form
2. Copy the form URL (it will look like: `https://docs.google.com/forms/d/e/YOUR_FORM_ID/formResponse`)

### Get Entry IDs:
1. Right-click on your Google Form and select "View page source"
2. Press Ctrl+F (or Cmd+F) and search for "entry."
3. You'll find entries like `entry.1234567890` for each field
4. Note down the entry ID for each field:
   - Name field entry ID
   - Email field entry ID
   - Company field entry ID
   - Service field entry ID
   - Message field entry ID

## Step 3: Update the JavaScript File

1. Open `script.js`
2. Find the `submitToGoogleForms` function
3. Replace `YOUR_FORM_ID` with your actual form ID from the URL
4. Replace the entry IDs with your actual entry IDs:

```javascript
const formUrl = 'https://docs.google.com/forms/d/e/YOUR_ACTUAL_FORM_ID/formResponse';

const entryIds = {
    name: 'entry.YOUR_NAME_ENTRY_ID',
    email: 'entry.YOUR_EMAIL_ENTRY_ID',
    company: 'entry.YOUR_COMPANY_ENTRY_ID',
    service: 'entry.YOUR_SERVICE_ENTRY_ID',
    message: 'entry.YOUR_MESSAGE_ENTRY_ID'
};
```

## Step 4: Test the Integration

1. Fill out the contact form on your landing page
2. Submit the form
3. Check your Google Sheets to see the new entry
4. You should receive email notifications for new submissions

## How It Works

- ✅ **Form Submission**: When users submit the contact form, data is sent to Google Forms
- ✅ **Data Storage**: All submissions are stored in a Google Sheets spreadsheet
- ✅ **Email Notifications**: You can set up email notifications for new submissions
- ✅ **No Backend Required**: Everything works client-side with Google's infrastructure

## Benefits

- ✅ **Free** - No cost for basic usage
- ✅ **Easy Setup** - No backend required
- ✅ **Spreadsheet Storage** - All submissions go to Google Sheets
- ✅ **Email Notifications** - Get notified of new submissions
- ✅ **Export Data** - Easy to export to CSV or other formats
- ✅ **Mobile Friendly** - Works on all devices
- ✅ **Reliable** - Google's infrastructure handles the data

## Form Fields Mapping

| Landing Page Field | Google Form Field | Entry ID Example |
|-------------------|-------------------|------------------|
| Name              | Name              | entry.1234567890 |
| Email             | Email             | entry.1234567891 |
| Company           | Company           | entry.1234567892 |
| Service           | Service           | entry.1234567893 |
| Message           | Message           | entry.1234567894 |

## Troubleshooting

### Form not submitting?
- Check that your form URL is correct
- Verify all entry IDs match your Google Form
- Make sure all required fields are filled

### CORS Error in Console?
- This is expected and normal for Google Forms
- The form submission still works despite the CORS error

### Not receiving data in Google Sheets?
- Check that your Google Form is connected to a Google Sheets
- Verify the form URL includes `/formResponse` at the end
- Test the form directly in Google Forms first

## Security Note

This integration sends form data directly to Google Forms. The data is stored in Google's secure infrastructure and follows Google's privacy policies. No data is stored on your website server.
