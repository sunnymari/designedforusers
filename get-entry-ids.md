# Getting Entry IDs from Your Google Form

## Your Form URL:
https://docs.google.com/forms/d/e/1FAIpQLSfUQW5J7CAUr4tTOm6zT0PKtPyc2Iy99NCdFiuDUO9iGQxvUw/viewform?usp=dialog

## Step 1: Get the Form Response URL

Your form response URL will be:
```
https://docs.google.com/forms/d/e/1FAIpQLSfUQW5J7CAUr4tTOm6zT0PKtPyc2Iy99NCdFiuDUO9iGQxvUw/formResponse
```

## Step 2: Get Entry IDs

1. Open your Google Form in a browser
2. Right-click and select "View page source" (or press Ctrl+U / Cmd+U)
3. Press Ctrl+F (or Cmd+F) and search for "entry."
4. Look for entries like `entry.1234567890` for each field

## Step 3: Find Your Specific Entry IDs

Based on your form fields, you need to find these entry IDs:
- Name field: `entry.XXXXX`
- Email field: `entry.XXXXX`
- Company field: `entry.XXXXX`
- Service field: `entry.XXXXX`
- Message field: `entry.XXXXX`

## Step 4: Update script.js

Once you have the entry IDs, update the `submitToGoogleForms` function in `script.js`:

```javascript
const formUrl = 'https://docs.google.com/forms/d/e/1FAIpQLSfUQW5J7CAUr4tTOm6zT0PKtPyc2Iy99NCdFiuDUO9iGQxvUw/formResponse';

const entryIds = {
    name: 'entry.YOUR_NAME_ENTRY_ID',
    email: 'entry.YOUR_EMAIL_ENTRY_ID',
    company: 'entry.YOUR_COMPANY_ENTRY_ID',
    service: 'entry.YOUR_SERVICE_ENTRY_ID',
    message: 'entry.YOUR_MESSAGE_ENTRY_ID'
};
```

## Alternative Method: Use Browser Developer Tools

1. Open your Google Form
2. Right-click and select "Inspect" (or press F12)
3. Go to the "Network" tab
4. Fill out and submit the form
5. Look for the network request to see the entry IDs being sent

## Your Form Fields:
- ✅ Name
- ✅ Email  
- ✅ Company
- ✅ Service (Multiple choice with 4 options)
- ✅ Message

The form looks perfect and matches exactly what we need for the landing page integration!
