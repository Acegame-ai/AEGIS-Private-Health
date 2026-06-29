# AEGIS Private Health - Setup Guide

## 🎯 Site Structure

Your website now has two pages properly linked:

1. **index.html** (Landing Page)
   - This is your main sales page
   - Uses AIDA framework to convert visitors
   - All CTA buttons link to the diagnostic

2. **diagnostic.html** (Interactive Tool)
   - 90-second performance quiz
   - Captures leads via email gate
   - Sends data to GoHighLevel
   - Shows personalized results

## 🔗 How The Pages Link

```
Visitor arrives at:
  └─> index.html (Landing Page)
        ├─> "Run my diagnostic" button → diagnostic.html
        ├─> Nav pill button → diagnostic.html
        ├─> Multiple CTAs throughout → diagnostic.html
        └─> Footer link → diagnostic.html

Diagnostic completes:
  └─> diagnostic.html
        ├─> Email captured
        ├─> Data sent to GoHighLevel
        ├─> Results displayed
        └─> CTA to book strategy session (Calendly)
```

---

## 🚀 GoHighLevel Integration Setup

### Option 1: Webhook (RECOMMENDED - Easiest)

This is the simplest way to connect. GoHighLevel receives the data via webhook.

#### Steps:
1. **Log into GoHighLevel**
2. **Go to: Settings → Integrations → Webhooks**
3. **Create a new Incoming Webhook**:
   - Name: "Performance Diagnostic Leads"
   - Webhook Type: "Opportunity" or "Contact"
   - Copy the webhook URL (looks like: `https://hooks.gohighlevel.com/hooks/abc123...`)

4. **Open `diagnostic.html` in a code editor**
5. **Find line ~752** where it says:
   ```javascript
   const GOHIGHLEVEL_CONFIG = {
     WEBHOOK_URL: '',  // ← PASTE YOUR WEBHOOK URL HERE
   ```

6. **Replace it with:**
   ```javascript
   const GOHIGHLEVEL_CONFIG = {
     WEBHOOK_URL: 'https://hooks.gohighlevel.com/hooks/YOUR_ACTUAL_WEBHOOK_URL',
   ```

7. **Save the file** ✅

**That's it!** The webhook will now receive:
- Name
- Email
- Overall score
- Weakest pillar
- All 5 pillar scores
- Timestamp

---

### Option 2: API Integration (Advanced - More Control)

This gives you full control to create contacts, add tags, create notes, etc.

#### Steps:

1. **Get Your API Key:**
   - GoHighLevel → Settings → API Keys
   - Click "Create API Key"
   - Name it: "Performance Diagnostic"
   - Copy the API key (starts with `sk_...`)

2. **Get Your Location ID:**
   - GoHighLevel → Settings → Business Profile
   - Copy your "Location ID" (or look in URL: `.../location/YOUR_LOCATION_ID/...`)

3. **Update `diagnostic.html`** (line ~752):
   ```javascript
   const GOHIGHLEVEL_CONFIG = {
     API_KEY: 'sk_YOUR_ACTUAL_API_KEY_HERE',
     LOCATION_ID: 'YOUR_LOCATION_ID_HERE',
     WEBHOOK_URL: '',  // Leave empty if using API
     TAGS: ['performance-diagnostic', 'lead-magnet', 'founder-health'],
     DEBUG: true  // Set to false once working
   };
   ```

4. **Custom Fields Setup (Optional but recommended):**
   - GoHighLevel → Settings → Custom Fields
   - Create these custom fields for the "Contact" object:
     - `performance_score` (Number)
     - `weakest_pillar` (Text)
     - `energy_score` (Number)
     - `sleep_score` (Number)
     - `stress_score` (Number)
     - `decision_score` (Number)
     - `body_score` (Number)
     - `diagnostic_date` (Date/Time)

5. **Save and test!**

---

## 📊 What Data Gets Sent to GoHighLevel

When someone completes the diagnostic, GoHighLevel receives:

```json
{
  "firstName": "John",
  "email": "john@example.com",
  "score": 67,
  "weakPillar": "Sleep",
  "pillars": {
    "Energy": 72,
    "Sleep": 45,
    "Stress": 68,
    "Decisions": 80,
    "Body": 70
  },
  "timestamp": "2026-04-16T10:30:00.000Z",
  "source": "Performance Diagnostic",
  "tags": ["performance-diagnostic", "lead-magnet", "founder-health"]
}
```

**Plus a formatted note** with the breakdown for easy reading in GoHighLevel.

---

## 🔧 Additional Setup Needed

### 1. **Calendly Link**
Replace the placeholder in both files:

**In `index.html`** (line ~920):
```html
<a href="https://calendly.com/YOUR-ACTUAL-LINK">Book a strategy session</a>
```

**In `diagnostic.html`** (line ~747):
```html
<button onclick="window.open('https://calendly.com/YOUR-ACTUAL-LINK','_blank')">
```

### 2. **Fill in Your Credentials** (index.html)

Search for these placeholders and replace:
- `[Your Name]` → Your actual name
- `[X] years` → Years of experience
- `[Your Medical Degree]` → Your qualifications
- `[Institution]` → Where you studied
- `[Publication or event]` → Media mentions

### 3. **Email Address**
Update contact email in footer:
```html
<a href="mailto:hello@aegisprivatehealth.com">Contact</a>
```

---

## 🧪 Testing Your Setup

1. **Open `index.html` in a browser**
2. **Click "Run my diagnostic"** → Should load diagnostic.html
3. **Complete all 10 questions**
4. **Enter test email** (use your own)
5. **Open browser console** (F12) → Check for:
   - ✅ `📊 Sending lead to GoHighLevel:` (if DEBUG: true)
   - ✅ `✔️ Webhook response: 200 Success` OR
   - ✅ `✔️ GoHighLevel API response:` with contact data

6. **Check GoHighLevel** → New contact should appear with all scores

---

## 🎨 Customization Options

### Change Color Scheme
Edit the CSS variables in both files (around line 6-20):
```css
:root {
  --gold: #B7A06A;  /* Primary color */
  --teal: #1D9E75;  /* Success/positive */
  --coral: #D85A30; /* Warning/negative */
}
```

### Modify Questions
Edit the `Qs` array in `diagnostic.html` (line ~770)

### Add More Pillars
Extend the `PILLARS` object (line ~783) and add questions

### Customize Fix Protocols
Edit the `FIXES` object (line ~788) with your own protocols

---

## 📁 File Structure

```
AEGIS-Private-Health/
├── index.html           ← Landing page (open this first)
├── diagnostic.html      ← Interactive quiz
└── SETUP_GUIDE.md      ← This file
```

---

## 🚨 Troubleshooting

### "Nothing happens when I click the button"
- Check browser console (F12) for errors
- Make sure both files are in the same folder

### "GoHighLevel not receiving data"
- Set `DEBUG: true` in the config
- Check browser console for error messages
- Verify webhook URL or API key is correct
- Test webhook URL with a tool like Postman

### "CORS errors in console"
- This is normal for API calls from browser
- Use webhook method instead (recommended)
- Or set up a simple backend proxy

### "Data not showing in custom fields"
- Make sure custom fields are created in GHL first
- Field names must match exactly (case-sensitive)

---

## 📧 Support

If you need help with:
- GoHighLevel API: [GHL Documentation](https://highlevel.stoplight.io/)
- This setup: Check browser console first, then review this guide
- Custom modifications: Edit the JavaScript in `diagnostic.html`

---

## ✅ Quick Checklist

- [ ] Files renamed and linked ✅ (Done automatically)
- [ ] GoHighLevel webhook OR API key added
- [ ] Test diagnostic from start to finish
- [ ] Verify data appears in GoHighLevel
- [ ] Update Calendly link
- [ ] Replace placeholder credentials
- [ ] Update contact email
- [ ] Test on mobile
- [ ] Set DEBUG to false when live

---

**You're all set!** 🎉

Open `index.html` in a browser to see your live site.
