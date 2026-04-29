# Payment Gateway Setup Guide

This checkout page now integrates three payment gateways: **Flutterwave**, **Paystack**, and **PayPal**. Follow the steps below to configure them.

## 1. Flutterwave Integration

### Steps:
1. Go to [Flutterwave Dashboard](https://dashboard.flutterwave.com)
2. Sign up or log in to your account
3. Navigate to **Settings > API Keys**
4. Copy your **Public Key**
5. In `checkout.html`, find line with `FLW_PUBLIC_KEY_HERE` and replace with your public key

### Code Location:
```javascript
public_key: "FLW_PUBLIC_KEY_HERE", // Replace with your Flutterwave public key
```

---

## 2. Paystack Integration

### Steps:
1. Go to [Paystack Dashboard](https://dashboard.paystack.com)
2. Sign up or log in to your account
3. Navigate to **Settings > API Keys & Webhooks**
4. Copy your **Live Public Key** (or Test Public Key for testing)
5. In `checkout.html`, find line with `pk_live_YOUR_PAYSTACK_PUBLIC_KEY` and replace with your key

### Code Location:
```javascript
key: 'pk_live_YOUR_PAYSTACK_PUBLIC_KEY', // Replace with your Paystack public key
```

---

## 3. PayPal Integration

### Steps:
1. Go to [PayPal Developer Dashboard](https://developer.paypal.com)
2. Sign up or log in to your account
3. Create a new app in **Apps & Credentials**
4. Copy your **Client ID**
5. In `checkout.html`, find the PayPal script tag and replace `YOUR_PAYPAL_CLIENT_ID`

### Code Location:
```html
<script src="https://www.paypal.com/sdk/js?client-id=YOUR_PAYPAL_CLIENT_ID"></script>
```

**Note:** PayPal amounts are converted from NGN to USD (1 USD ≈ 1600 NGN). You may need to adjust this rate based on current exchange rates.

---

## Features

✅ **Flutterwave** - Supports card, mobile money, and USSD payments
✅ **Paystack** - Supports all payment methods available in Paystack
✅ **PayPal** - Supports PayPal wallet and card payments

## Testing

- Use **test keys** from your payment gateway dashboards for testing
- Once tested and working, replace with **live keys** for production

## Important Notes

1. All three payment gateways are optional - customers can choose which one to use
2. After successful payment, order confirmation is automatically sent to WhatsApp
3. Currency used: **Nigerian Naira (₦)**
4. Payment details include customer information and delivery address

## Support

For issues with specific payment gateways:
- **Flutterwave Support**: support@flutterwave.com
- **Paystack Support**: support@paystack.com
- **PayPal Support**: developer.paypal.com/support

---

Created: 2026-04-29
OLAWALE LUXURY INTERIOR
