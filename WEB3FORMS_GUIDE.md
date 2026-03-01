# Web3Forms Integration Guide

## What is Web3Forms?

Web3Forms is a contact form backend service that works without requiring your own server. Perfect for static websites hosted on GitHub Pages.

## Features
✅ No backend code needed
✅ Email notifications
✅ Spam protection (reCAPTCHA & honeypot)
✅ Custom success/error messages
✅ File uploads support
✅ Free tier: 250 submissions/month

---

## Setup Steps

### 1. Get Your Access Key
1. Visit: https://web3forms.com
2. Sign up with your email
3. Create a new form
4. Copy your Access Key

### 2. Basic Form HTML

```html
<form action="https://api.web3forms.com/submit" method="POST" id="enquiryForm">
  
  <!-- Access Key (Replace with your actual key) -->
  <input type="hidden" name="access_key" value="YOUR_ACCESS_KEY_HERE">
  
  <!-- Honeypot Spam Protection -->
  <input type="checkbox" name="botcheck" class="hidden" style="display: none;">
  
  <!-- Redirect URL after submission (optional) -->
  <input type="hidden" name="redirect" value="https://yourdomain.com/thank-you.html">
  
  <!-- Form Fields -->
  <div>
    <label for="name">Full Name *</label>
    <input type="text" name="name" id="name" required>
  </div>
  
  <div>
    <label for="phone">Phone Number *</label>
    <input type="tel" name="phone" id="phone" required>
  </div>
  
  <div>
    <label for="email">Email *</label>
    <input type="email" name="email" id="email" required>
  </div>
  
  <div>
    <label for="project">Project Interested In</label>
    <select name="project" id="project">
      <option value="">Select Project</option>
      <option value="Project 1">Project 1 - Location Name</option>
      <option value="Project 2">Project 2 - Location Name</option>
      <option value="Project 3">Project 3 - Location Name</option>
    </select>
  </div>
  
  <div>
    <label for="message">Message</label>
    <textarea name="message" id="message" rows="4"></textarea>
  </div>
  
  <button type="submit">Submit Enquiry</button>
  
</form>
```

---

## JavaScript Handling (form.js)

```javascript
const form = document.getElementById('enquiryForm');
const submitBtn = form.querySelector('button[type="submit"]');

form.addEventListener('submit', async (e) => {
  e.preventDefault();
  
  // Change button text
  const originalText = submitBtn.textContent;
  submitBtn.textContent = 'Sending...';
  submitBtn.disabled = true;
  
  // Get form data
  const formData = new FormData(form);
  
  try {
    const response = await fetch('https://api.web3forms.com/submit', {
      method: 'POST',
      body: formData
    });
    
    const data = await response.json();
    
    if (data.success) {
      // Success message
      alert('Thank you! We will contact you soon.');
      form.reset();
    } else {
      // Error message
      alert('Something went wrong. Please try again.');
    }
  } catch (error) {
    alert('Network error. Please check your connection.');
  } finally {
    // Reset button
    submitBtn.textContent = originalText;
    submitBtn.disabled = false;
  }
});
```

---

## Advanced Features

### Custom Email Subject
```html
<input type="hidden" name="subject" value="New Enquiry from Sarvadhnya Layouts Website">
```

### Send Copy to User
```html
<input type="hidden" name="replyto" value="user@email.com">
```

### Custom From Name
```html
<input type="hidden" name="from_name" value="Sarvadhnya Layouts Website">
```

### Redirect After Success
```html
<input type="hidden" name="redirect" value="https://yourdomain.com/thank-you.html">
```

---

## Spam Protection

### 1. Honeypot (Included by default)
```html
<input type="checkbox" name="botcheck" class="hidden" style="display: none;">
```

### 2. Google reCAPTCHA (Optional)
Add to your form:
```html
<div class="g-recaptcha" data-sitekey="YOUR_RECAPTCHA_SITE_KEY"></div>
<script src="https://www.google.com/recaptcha/api.js" async defer></script>
```

---

## Email Notification Template

Web3Forms will send you emails in this format:

**Subject:** New Enquiry from Sarvadhnya Layouts Website

**From:** name@email.com

**Message:**
- Name: John Doe
- Phone: +91 9876543210
- Email: john@example.com
- Project: Project 1 - Location Name
- Message: I'm interested in knowing more about the plot sizes...

---

## Testing

1. Fill out the form with test data
2. Submit
3. Check your email (including spam folder)
4. Verify all fields are captured correctly

---

## Troubleshooting

**Form not submitting?**
- Check if Access Key is correct
- Verify form action URL
- Check browser console for errors

**Not receiving emails?**
- Check spam folder
- Verify email in Web3Forms dashboard
- Ensure form fields have `name` attributes

**Spam submissions?**
- Enable reCAPTCHA
- Use honeypot field
- Add custom validation

---

## Free Tier Limits

- 250 submissions per month
- If exceeded, upgrade to paid plan or use multiple access keys for different forms

---

## Alternative: WhatsApp Direct Link

For instant contact, add WhatsApp button:

```html
<a href="https://wa.me/919876543210?text=Hi, I'm interested in Sarvadhnya Layouts" 
   target="_blank"
   class="whatsapp-btn">
  Contact on WhatsApp
</a>
```

Replace `919876543210` with your actual WhatsApp number (country code + number, no spaces or special characters).
