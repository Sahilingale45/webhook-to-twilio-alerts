# webhook-to-twilio-alerts
A real-time Make.com automation blueprint that accepts data via a custom webhook and instantly dispatches SMS or WhatsApp notifications using Twilio.
# Webhook to Twilio Message Alert Automation

This repository houses a Make.com (formerly Integromat) scenario blueprint that creates an instant notification and alerting pipeline bridging an incoming HTTP webhook request directly to Twilio.

## 🚀 How It Works
1. **Trigger (Webhooks - Custom Webhook):** Generates a unique listener URL. The moment an external app, platform, or service shoots data to this endpoint, the workflow fires instantly.
2. **Action (Twilio - Create a Message):** Extracts raw text variables or parameters from the webhook payload and pipes them forward to send a customized SMS text or WhatsApp message to a specified recipient.

## 📦 What's Included
* `/blueprints/webhook-to-twilio-alerts.json`: The complete exported Make.com scenario blueprint configuration file.

## 🔧 Setup Instructions
1. Open your **Make.com** dashboard.
2. Create a new scenario, click the three dots (`...`) located on the bottom navigation control bar, and choose **Import Blueprint**.
3. Upload the `.json` blueprint file from this repository.
4. Establish your account credentials and parameters:
   * **Webhooks Module:** Add a new webhook to generate your custom URL. Copy this URL and configure your external app to send its POST data payloads to it.
   * **Twilio Module:** Connect using your Twilio Account SID and Auth Token. Provide your Twilio "From" sender number (or WhatsApp sender profile) along with your primary destination "To" mobile phone number.
5. Map your parsed webhook attributes (e.g., `alert_message`, `status`, `event_details`) dynamically into your Twilio message body configuration text field.
6. Save the configuration and flip the main scheduling toggle switch to **ON**.
