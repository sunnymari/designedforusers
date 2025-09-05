# Simple Method to Get Entry IDs

## Step 1: Open Your Google Form
Go to: https://docs.google.com/forms/d/e/1FAIpQLSfUQW5J7CAUr4tTOm6zT0PKtPyc2Iy99NCdFiuDUO9iGQxvUw/viewform

## Step 2: View Page Source
- **Right-click** anywhere on the form
- Select **"View Page Source"** (or press Ctrl+U / Cmd+U)

## Step 3: Search for Entry IDs
- Press **Ctrl+F** (or Cmd+F) to open search
- Type **"entry."** (with the dot)
- Look for entries like:
  ```html
  <input name="entry.1234567890" ...>
  <input name="entry.1234567891" ...>
  ```

## Step 4: Find Your Entry IDs
You should find 5 entry IDs for your form fields:
- **Name**: `entry.XXXXX`
- **Email**: `entry.XXXXX`
- **Company**: `entry.XXXXX`
- **Service**: `entry.XXXXX`
- **Message**: `entry.XXXXX`

## Alternative: Use Browser Console
If the above doesn't work, try this:

1. **Open your Google Form**
2. **Press F12** to open Developer Tools
3. **Go to Console tab**
4. **Paste this code** and press Enter:
   ```javascript
   document.querySelectorAll('input[name^="entry."]').forEach(input => console.log(input.name));
   ```

This will show you all the entry IDs in the console.

## What You're Looking For
Entry IDs look like this:
- `entry.1234567890`
- `entry.1234567891`
- `entry.1234567892`
- etc.

Once you have these, I can update the JavaScript file to complete the integration!
