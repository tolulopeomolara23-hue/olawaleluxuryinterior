# Email Integration Setup Guide

Your checkout page is now configured to send automated thank you emails to customers after successful payment! Follow the steps below to set it up.

## Step 1: Create EmailJS Account (FREE)

1. Go to [EmailJS](https://www.emailjs.com/)
2. Click **Sign Up** and create a free account
3. Verify your email address

## Step 2: Connect Email Service

### Option A: Using Gmail (Recommended for Beginners)

1. Login to your EmailJS dashboard
2. Go to **Email Services** → Click **Add Service**
3. Select **Gmail**
4. Click **Link Gmail Account**
5. Follow the authentication steps
6. Copy your **Service ID** (format: `service_xxxxxx`)

### Option B: Using Your Own SMTP Server

1. Go to **Email Services** → Click **Add Service**
2. Select **SMTP**
3. Enter your SMTP details:
   - SMTP Server: smtp.example.com
   - Port: 587 or 465
   - Username: your@email.com
   - Password: your_password

## Step 3: Create Email Template

1. In EmailJS Dashboard, go to **Email Templates**
2. Click **Create New Template**
3. Fill in the template:

**Template Name:** Order Confirmation Email

**Subject:**
```
Thank You for Your Order - Order #{{order_id}} - OLAWALE LUXURY INTERIOR
```

**Email Body (HTML):**
```html
<div style="font-family: Arial, sans-serif; max-width: 600px; margin: 0 auto; background: #f5f5f5; padding: 20px;">
    <div style="background: white; border-radius: 8px; overflow: hidden;">
        <!-- Header -->
        <div style="background: linear-gradient(135deg, #2c3e50 0%, #34495e 100%); color: white; padding: 40px 20px; text-align: center;">
            <h1 style="margin: 0; font-size: 28px;">✓ THANK YOU FOR YOUR PURCHASE!</h1>
            <p style="margin: 10px 0 0 0; opacity: 0.9;">Order Confirmation & Invoice</p>
        </div>

        <!-- Content -->
        <div style="padding: 40px 20px;">
            <h2 style="color: #2c3e50;">Hello {{customer_name}},</h2>
            
            <p style="color: #555; line-height: 1.6;">
                Thank you for choosing OLAWALE LUXURY INTERIOR! Your order has been successfully processed and confirmed. 
                We're excited to deliver your luxury furniture and décor to you.
            </p>

            <!-- Order Summary -->
            <div style="background: #f9f9f9; padding: 20px; border-radius: 8px; margin: 20px 0;">
                <h3 style="color: #2c3e50; margin-top: 0; border-bottom: 2px solid #e74c3c; padding-bottom: 10px;">Order Summary</h3>
                
                <div style="padding: 10px 0; border-bottom: 1px solid #ecf0f1; display: flex; justify-content: space-between;">
                    <span style="font-weight: bold; color: #2c3e50;">Order Number:</span>
                    <span style="font-weight: bold; color: #e74c3c;">#{{order_id}}</span>
                </div>
                
                <div style="padding: 10px 0; border-bottom: 1px solid #ecf0f1; display: flex; justify-content: space-between;">
                    <span style="font-weight: bold; color: #2c3e50;">Order Date:</span>
                    <span>{{order_date}}</span>
                </div>
                
                <div style="padding: 10px 0; border-bottom: 1px solid #ecf0f1; display: flex; justify-content: space-between;">
                    <span style="font-weight: bold; color: #2c3e50;">Status:</span>
                    <span style="color: #27ae60; font-weight: bold;">Processing</span>
                </div>
            </div>

            <!-- Product Details -->
            <div style="background: #f9f9f9; padding: 20px; border-radius: 8px; margin: 20px 0;">
                <h3 style="color: #2c3e50; margin-top: 0; border-bottom: 2px solid #e74c3c; padding-bottom: 10px;">Product Details</h3>
                
                <div style="padding: 15px 0; display: flex; justify-content: space-between; align-items: center; font-size: 16px;">
                    <span style="font-weight: bold; color: #2c3e50;">{{product_name}}</span>
                    <span style="color: #e74c3c; font-weight: bold; font-size: 18px;">{{product_price}}</span>
                </div>

                <div style="padding: 15px; background: #2c3e50; color: white; font-weight: bold; display: flex; justify-content: space-between; border-radius: 4px; margin-top: 15px; font-size: 18px;">
                    <span>TOTAL AMOUNT:</span>
                    <span>{{total_price}}</span>
                </div>

                <div style="text-align: center; margin-top: 15px;">
                    <span style="background: #27ae60; color: white; padding: 8px 15px; border-radius: 20px; font-weight: bold; font-size: 14px;">
                        ✓ {{payment_method}} - Payment Successful
                    </span>
                </div>
            </div>

            <!-- Delivery Information -->
            <div style="background: #f9f9f9; padding: 20px; border-radius: 8px; margin: 20px 0;">
                <h3 style="color: #2c3e50; margin-top: 0; border-bottom: 2px solid #e74c3c; padding-bottom: 10px;">Delivery Information</h3>
                
                <div style="padding: 10px 0; margin-bottom: 15px;">
                    <div style="font-weight: bold; color: #2c3e50; font-size: 12px; text-transform: uppercase; margin-bottom: 5px;">📍 Delivery Address</div>
                    <div style="color: #555;">
                        {{customer_name}}<br>
                        {{street_address}}<br>
                        {{city}}, {{state}} {{zipcode}}<br>
                        {{country}}
                    </div>
                </div>

                <div style="padding: 10px 0; margin-bottom: 15px;">
                    <div style="font-weight: bold; color: #2c3e50; font-size: 12px; text-transform: uppercase; margin-bottom: 5px;">📞 Contact Number</div>
                    <div style="color: #555;">{{phone_number}}</div>
                </div>

                <div style="padding: 10px 0;">
                    <div style="font-weight: bold; color: #2c3e50; font-size: 12px; text-transform: uppercase; margin-bottom: 5px;">📧 Email Address</div>
                    <div style="color: #555;">{{email_address}}</div>
                </div>
            </div>

            <!-- Next Steps -->
            <div style="background: #e8f8f5; border: 1px solid #a3e4d7; border-radius: 4px; padding: 20px; margin: 20px 0;">
                <h3 style="color: #16a085; margin-top: 0; margin-bottom: 15px;">🚚 What Happens Next?</h3>
                <ul style="margin: 0; padding-left: 20px; color: #2c3e50;">
                    <li style="margin-bottom: 8px;"><strong>Processing:</strong> We're preparing your order for shipment (1-2 days)</li>
                    <li style="margin-bottom: 8px;"><strong>Confirmation:</strong> You'll receive a tracking number via WhatsApp</li>
                    <li style="margin-bottom: 8px;"><strong>Delivery:</strong> Your items will arrive within 5-7 business days</li>
                    <li><strong>Support:</strong> We're here to help if you need anything</li>
                </ul>
            </div>

            <!-- Contact Section -->
            <div style="background: #f0f0f0; padding: 20px; border-radius: 8px; margin: 20px 0; text-align: center;">
                <h3 style="color: #2c3e50; margin-top: 0;">Have Questions?</h3>
                <p style="color: #555; margin-bottom: 15px;">We're here to help! Contact us via WhatsApp for instant support.</p>
                <a href="https://wa.me/2348107134770" style="background: #25D366; color: white; padding: 12px 30px; text-decoration: none; border-radius: 4px; font-weight: bold; display: inline-block;">💬 Chat on WhatsApp</a>
            </div>

            <p style="color: #555; line-height: 1.6; margin-top: 30px;">
                <strong>Phone:</strong> 234 810 713 4770<br>
                <strong>Email:</strong> info@olawale-luxury.com
            </p>
        </div>

        <!-- Footer -->
        <div style="background: #2c3e50; color: white; padding: 30px 20px; text-align: center; font-size: 14px;">
            <div style="font-size: 18px; font-weight: bold; letter-spacing: 1px; margin-bottom: 10px;">OLAWALE LUXURY INTERIOR</div>
            <p style="margin: 8px 0;">Premium Furniture & Décor Solutions</p>
            <p style="margin: 8px 0; padding-top: 15px; border-top: 1px solid #34495e;">
                &copy; 2026 OLAWALE LUXURY INTERIOR. All Rights Reserved.<br>
                This is an automated email. Please do not reply to this message.
            </p>
        </div>
    </div>
</div>
```

4. Replace the default template with the above HTML
5. Click **Save**
6. Copy your **Template ID** (format: `template_xxxxxx`)

## Step 4: Get Your API Credentials

1. Go to **Account** → **API** (or Dashboard tab)
2. You'll see your **Public Key** (format: `YOUR_PUBLIC_KEY`)
3. Copy this key

## Step 5: Update checkout.html

Find these lines in your `checkout.html` and replace them:

Line 542 (approximately):
```javascript
emailjs.init('YOUR_PUBLIC_KEY'); // Replace with your Public Key from EmailJS
```

Replace with your actual Public Key:
```javascript
emailjs.init('pk_..........'); // Your EmailJS public key
```

Then find these template parameter lines and update the Service ID and Template ID:
```javascript
emailjs.send('YOUR_SERVICE_ID', 'YOUR_TEMPLATE_ID', templateParams)
```

Replace with:
```javascript
emailjs.send('service_xxxxxx', 'template_xxxxxx', templateParams)
```

## Example Configuration

If your credentials are:
- **Public Key:** pk_example123456
- **Service ID:** service_abc123xyz
- **Template ID:** template_def456uvw

Your code should look like:
```javascript
emailjs.init('pk_example123456');

// Later in the code:
emailjs.send('service_abc123xyz', 'template_def456uvw', templateParams)
```

## What Happens After Payment

✅ Customer enters all their information on checkout form
✅ Customer completes payment with Flutterwave, Paystack, or PayPal
✅ Automated email is sent to their email address with:
   - Order confirmation
   - All customer details
   - Product information and price
   - Delivery address
   - Order tracking information
✅ WhatsApp message also sent with order details
✅ Customer can track their order and contact you if needed

## Testing

Before going live, test with a free EmailJS account:
1. Use the test email address you set up
2. Complete a test checkout
3. Verify the email arrives in your inbox
4. Check that all customer information and product details are correct

## Need Help?

- EmailJS Documentation: https://www.emailjs.com/docs/
- EmailJS Support: support@emailjs.com
- YouTube Tutorial: Search "EmailJS setup guide"

---

Created: 2026-04-29
OLAWALE LUXURY INTERIOR
