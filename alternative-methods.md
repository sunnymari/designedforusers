# Alternative Methods to Get Entry IDs

## Method 1: Wait for Form to Load
The form might not be fully loaded. Try this:

1. **Refresh the page**
2. **Wait 5-10 seconds** for the form to fully load
3. **Then run the console code again**

## Method 2: Try Different Console Code
Try this alternative code:

```javascript
// Method A: Look for all form elements
document.querySelectorAll('form input').forEach(input => console.log(input.name));

// Method B: Look for any input with "entry" in the name
document.querySelectorAll('input').forEach(input => {
    if (input.name && input.name.includes('entry')) {
        console.log(input.name);
    }
});

// Method C: Look for all form fields
document.querySelectorAll('[name*="entry"]').forEach(input => console.log(input.name));
```

## Method 3: Manual Inspection
1. **Right-click on the Name field** in your form
2. **Select "Inspect Element"**
3. **Look for the input tag** - it should show something like:
   ```html
   <input name="entry.1234567890" ...>
   ```

## Method 4: Submit Form and Check Network
1. **Open Developer Tools** → Network tab
2. **Fill out the form** with test data
3. **Submit the form**
4. **Look for the formResponse request** in the Network tab
5. **Click on it** and check the "Payload" or "Form Data" section

## Method 5: Use a Different Browser
Sometimes browser extensions can interfere. Try:
- **Chrome in incognito mode**
- **Firefox**
- **Safari**

## Method 6: Check if Form is in Preview Mode
Make sure you're viewing the actual form, not the preview/edit mode.

## What to Look For
Entry IDs typically look like:
- `entry.1234567890`
- `entry.1234567891`
- `entry.1234567892`
- etc.

Let me know which method works for you!
