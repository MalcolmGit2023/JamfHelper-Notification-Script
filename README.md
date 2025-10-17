# JamfHelper-Notification-Script
Jamfhelper can be used to display a custom notification window on Macbooks.

---

# macOS Jamf Helper Notification Script

## 🚀 Overview

This repository contains a **Jamf Helper script** designed to notify users about important updates. The script is ideal for IT admins managing fleets of Macs via Jamf Pro.

## ✨ Features

- Customizable notification window using Jamf Helper.
- Clear update message and user instructions.
- Uses a recognizable macOS icon.
- Easy to deploy via Jamf Pro policy.

## 📋 Example Notification

- **Title:** System Update
- **Heading:** Important Notice
- **Message:**  
  ```
  macOS Update Available

  A new macOS update is available. This update includes important security enhancements and performance improvements.

  To ensure your device stays secure and compatible with upcoming changes.

  Please ensure your work is saved prior to the update time. Your device must be connected to power and logged in to complete the update.

  Thank you.
  ```

## 🛠️ Usage

1. **Upload the script to Jamf Pro then deploy via a policy.
2. **Scope the policy** to your target group.
3. **Users will see a notification window** with your custom message and instructions.

## 💻 Script Example

```bash
#!/bin/bash

JAMF_HELPER="/Library/Application Support/JAMF/bin/jamfHelper.app/Contents/MacOS/jamfHelper"

"$JAMF_HELPER" \
-windowType hud \
-title "System Update" \
-heading "Important Notice" \
-description "macOS Update Available
A new macOS update is available. This update includes important security enhancements and performance improvements.
To ensure your device stays secure and compatible with upcoming changes.
Please ensure your work is saved prior to the update time. Your device must be connected to power and logged in to complete the update.
Thank you." \
-icon "/System/Library/CoreServices/CoreTypes.bundle/Contents/Resources/Actions.icns" \
-button1 "OK" \
-defaultButton 1
```

## 📦 Deployment Tips

- Customize the message, icon, and window type as needed.
- Test on a single device before wide deployment.
