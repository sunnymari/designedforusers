# Get Entry IDs Using Browser Console

## Step 1: Open Your Google Form
Go to: https://docs.google.com/forms/d/e/1FAIpQLSfUQW5J7CAUr4tTOm6zT0PKtPyc2Iy99NCdFiuDUO9iGQxvUw/viewform

## Step 2: Open Developer Tools
- **Press F12** (or right-click → Inspect)
- **Click on the "Console" tab**

## Step 3: Run This Code
Copy and paste this code into the console, then press Enter:

```javascript
document.querySelectorAll('input[name^="entry."]').forEach(input => console.log(input.name));
```

## Step 4: Get Your Entry IDs
You should see output like this:
```
entry.1234567890
entry.1234567891
entry.1234567892
entry.1234567893
entry.1234567894
```

## Alternative Code (if the above doesn't work)
Try this alternative code:

```javascript
Array.from(document.querySelectorAll('input')).filter(input => input.name.startsWith('entry.')).forEach(input => console.log(input.name));
```

## What You Need
You need 5 entry IDs for your form fields:
- **Name**: `entry.XXXXX`
- **Email**: `entry.XXXXX`
- **Company**: `entry.XXXXX`
- **Service**: `entry.XXXXX`
- **Message**: `entry.XXXXX`

## Once You Have the Entry IDs
Copy them down and I'll update the JavaScript file to complete the integration!

This method is much more reliable than trying to parse the source code or capture network traffic.
