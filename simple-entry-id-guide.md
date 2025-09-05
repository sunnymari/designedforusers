# Simple Way to Get Entry IDs from Your Google Form

## Method 1: Use Browser Developer Tools (Recommended)

1. **Open your Google Form** in a browser:
   https://docs.google.com/forms/d/e/1FAIpQLSfUQW5J7CAUr4tTOm6zT0PKtPyc2Iy99NCdFiuDUO9iGQxvUw/viewform

2. **Open Developer Tools**:
   - Right-click anywhere on the form
   - Select "Inspect" (or press F12)

3. **Go to Network Tab**:
   - Click on the "Network" tab in developer tools
   - Make sure it's recording (red dot should be active)

4. **Fill out and submit the form**:
   - Fill in all the fields with test data
   - Click "Submit"

5. **Find the form submission**:
   - Look for a request that contains "formResponse" in the URL
   - Click on that request

6. **Check the request payload**:
   - Look at the "Payload" or "Form Data" section
   - You'll see entries like:
     - `entry.1234567890=Test Name`
     - `entry.1234567891=test@email.com`
     - etc.

## Method 2: View Page Source (Alternative)

1. **Open your Google Form** in a browser
2. **View page source**:
   - Right-click and select "View page source" (or press Ctrl+U)
3. **Search for entry IDs**:
   - Press Ctrl+F and search for "entry."
   - Look for patterns like `entry.1234567890`

## Method 3: Use a Form Testing Tool

You can also use online tools that automatically extract entry IDs from Google Forms.

## What You're Looking For

Based on your form fields, you need to find these entry IDs:
- **Name**: `entry.XXXXX`
- **Email**: `entry.XXXXX` 
- **Company**: `entry.XXXXX`
- **Service**: `entry.XXXXX`
- **Message**: `entry.XXXXX`

## Once You Have the Entry IDs

Update the `script.js` file with your actual entry IDs:

```javascript
const entryIds = {
    name: 'entry.YOUR_ACTUAL_NAME_ID',
    email: 'entry.YOUR_ACTUAL_EMAIL_ID',
    company: 'entry.YOUR_ACTUAL_COMPANY_ID',
    service: 'entry.YOUR_ACTUAL_SERVICE_ID',
    message: 'entry.YOUR_ACTUAL_MESSAGE_ID'
};
```

The form URL is already updated with your actual form ID!
