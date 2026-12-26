# Golden Hour Emergency ID

Golden Hour is a responsive web prototype for emergency medical identification and coordinated care. It demonstrates a unified workflow for bystanders, responders, hospital staff, and families.

## Features

### 1. Login and Role Selection
- Mobile OTP and ABHA login interfaces
- Bystander / Good Samaritan role
- Verified Hospital Staff role

### 2. Capture and Offline Scan
- Camera viewfinder with a facial detection frame
- QR code fallback
- Offline queue status for low or no network conditions
- 512-D match preview

### 3. Hospital Match Verification
- 512-D match confidence display
- Human-confirmed identity verification
- Golden-Hour medical card with blood group, allergies, critical conditions, hospital, and preferred language

### 4. Family Alert and Live Route
- WhatsApp, SMS, and automated voice-call alert states
- Live hospital route visualization
- Emergency triage status

## Files

- `prototype.html` - Main prototype interface and application logic
- `profiles.js` - Synthetic emergency profile dataset

## Run Locally

1. Open `prototype.html` in a modern browser.
2. Use the profile selector to choose a synthetic emergency record.
3. Select **Sign in** to choose a role and enter the login flow.
4. Use the Capture, Hospital, and Family options in the sidebar to explore the workflow.

For the mobile OTP demo, enter a mobile number, select **Send OTP**, then enter any six-digit number as the OTP.

## Data Notice

All patient records, names, locations, and medical information in this prototype are synthetic demonstration data. This project is a UI concept and does not provide real clinical decisions or verified emergency identity services.
