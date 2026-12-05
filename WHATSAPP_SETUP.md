# Automatic WhatsApp order messages

Without this, the site still works: after an order, WhatsApp opens with the message ready and the customer taps **Send**, and you message customers from the dashboard in one tap.

With it, `server.py` sends WhatsApp messages by itself:

- the customer gets an **order confirmation** the moment they order,
- the customer gets a **status update** whenever you change the order status (confirmed, packed, shipped, delivered, cancelled), including your tracking note,
- you get a **new order alert** on your own phone.

This uses Meta's official **WhatsApp Cloud API**. You need a Meta Business account, so allow some time for Meta's checks.

## Setup

1. Create a Meta developer app at developers.facebook.com and add the **WhatsApp** product.
2. Add a phone number for the API. This number **cannot also be used in the normal WhatsApp or WhatsApp Business app at the same time**, so use a separate number.
3. Copy the **Phone number ID** and create a permanent **access token** (System User token).
4. Create these three message templates (category **Utility**, language **English**) and wait for approval:

   `hn_order_received`
   > Hi {{1}}, thank you for your order {{2}} at The Hidden Note. Items: {{3}}. Total: {{4}}. We will confirm it shortly.

   `hn_order_update`
   > Hi {{1}}, update on your order {{2}}: it {{3}}. {{4}}

   `hn_new_order_alert`
   > New order {{1}} from {{2}} ({{3}}). Items: {{4}}. Total {{5}}. Payment: {{6}}.

5. Set these on the server:

   | Name | Value |
   | --- | --- |
   | `WA_TOKEN` | your access token |
   | `WA_PHONE_ID` | your phone number ID |
   | `OWNER_ALERT_NUMBER` | your own 10-digit number for new order alerts (not the API number) |
   | `WA_TPL_RECEIVED`, `WA_TPL_UPDATE`, `WA_TPL_OWNER` | only if you named the templates differently |

6. Restart the server. The dashboard **System** tab shows whether it is on and lists the last messages sent, with any error from WhatsApp.

Notes: if a message fails, the order is still saved (the failure is logged in the System tab). Message wording must match the approved template, so change the text in Meta, not in the code. Meta charges per conversation after the free allowance.
