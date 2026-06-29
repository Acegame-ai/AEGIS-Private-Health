# 🔑 Quick Setup - GoHighLevel Credentials

## Where to Add Your GoHighLevel Info

### Method 1: Webhook (Easiest) ⭐ RECOMMENDED

**1. Get Your Webhook URL from GoHighLevel:**
   - Go to: Settings → Integrations → Webhooks
   - Create new webhook
   - Copy the webhook URL

**2. Open: `diagnostic.html`**

**3. Find this section (around line 752):**

```javascript
const GOHIGHLEVEL_CONFIG = {
  API_KEY: 'YOUR_GHL_API_KEY_HERE',
  LOCATION_ID: 'YOUR_GHL_LOCATION_ID_HERE',
  
  WEBHOOK_URL: '',  // ← ADD YOUR WEBHOOK HERE
  
  TAGS: ['performance-diagnostic', 'lead-magnet', 'founder-health'],
  DEBUG: true
};
```

**4. Change to:**

```javascript
const GOHIGHLEVEL_CONFIG = {
  API_KEY: 'YOUR_GHL_API_KEY_HERE',
  LOCATION_ID: 'YOUR_GHL_LOCATION_ID_HERE',
  
  WEBHOOK_URL: 'https://hooks.gohighlevel.com/hooks/abc123xyz...',  // ← YOUR ACTUAL URL
  
  TAGS: ['performance-diagnostic', 'lead-magnet', 'founder-health'],
  DEBUG: true
};
```

✅ **Done!** That's all you need for webhook method.

---

### Method 2: API (Advanced)

**1. Get from GoHighLevel:**
   - API Key: Settings → API Keys → Create API Key
   - Location ID: Settings → Business Profile (or check URL)

**2. Replace in `diagnostic.html` (line ~752):**

```javascript
const GOHIGHLEVEL_CONFIG = {
  API_KEY: 'sk_live_abc123...',           // ← YOUR ACTUAL API KEY
  LOCATION_ID: 'xyz789location',          // ← YOUR ACTUAL LOCATION ID
  
  WEBHOOK_URL: '',  // Leave empty when using API
  
  TAGS: ['performance-diagnostic', 'lead-magnet', 'founder-health'],
  DEBUG: true
};
```

---

## Other Quick Updates Needed

### Calendly Link
**File: `diagnostic.html` (line ~747)**
```javascript
// Find:
onclick="window.open('https://calendly.com/your-booking-link','_blank')"

// Change to your actual Calendly:
onclick="window.open('https://calendly.com/dr-yourname/strategy-session','_blank')"
```

**File: `index.html` (line ~920)**
```html
<!-- Find: -->
<a href="https://calendly.com/your-link">Book a strategy session</a>

<!-- Change to: -->
<a href="https://calendly.com/dr-yourname/strategy-session">Book a strategy session</a>
```

---

## Test It!

1. Open `index.html` in browser
2. Click "Run my diagnostic"
3. Complete quiz with your own email
4. Check GoHighLevel for new contact
5. Check browser console (F12) for success message

---

## Need Help?

- **Can't find webhook settings?** → Try: Automations → Workflows → Webhooks
- **API not working?** → Use webhook method instead (easier)
- **Nothing in GoHighLevel?** → Set `DEBUG: true` and check browser console
- **CORS errors?** → Use webhook method (avoids CORS issues)

---

**That's it!** Just add your webhook URL or API credentials and you're live. 🚀
