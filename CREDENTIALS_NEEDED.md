# 📋 Complete Credentials Checklist

## Everything You Need to Provide to Finalize Your Site

---

## 🔴 CRITICAL - Required for Site to Function

### 1. GoHighLevel Webhook URL or API Credentials

**File:** `diagnostic.html`  
**Line:** ~752  

**You need ONE of these options:**

#### **OPTION A: Webhook (Recommended - Easiest)**
```javascript
WEBHOOK_URL: 'https://hooks.gohighlevel.com/hooks/YOUR_ACTUAL_WEBHOOK_HERE',
```

**Where to get it:**
1. Log into GoHighLevel
2. Navigate to: **Settings → Integrations → Webhooks** 
   (or **Automations → Workflows → Webhooks**)
3. Click **"Create Webhook"** or **"Add Incoming Webhook"**
4. Give it a name: "Performance Diagnostic Leads"
5. Select webhook type: **"Contact"** or **"Opportunity"**
6. Copy the generated URL (looks like: `https://hooks.gohighlevel.com/hooks/abc123xyz...`)
7. Paste it in the WEBHOOK_URL field

**✅ DONE! This is all you need for basic integration**

---

#### **OPTION B: API Method (Advanced)**

If you prefer more control (custom fields, notes, etc.):

```javascript
API_KEY: 'sk_live_YOUR_ACTUAL_API_KEY_HERE',
LOCATION_ID: 'YOUR_ACTUAL_LOCATION_ID_HERE',
```

**Where to get API Key:**
1. GoHighLevel → **Settings → API**
2. Click **"Create API Key"**
3. Name it: "Performance Diagnostic"
4. Copy the key (starts with `sk_live_` or `sk_test_`)

**Where to get Location ID:**
1. GoHighLevel → **Settings → Business Profile**
2. Look for "Location ID" field
3. OR check your browser URL: `.../location/YOUR_LOCATION_ID/...`

---

### 2. Calendly Booking Link

**Files:** `diagnostic.html` (line ~747) AND `index.html` (line ~920)

**Current placeholder:**
```
https://calendly.com/your-booking-link
```

**What you need:**
1. Log into Calendly
2. Go to your event type (e.g., "30 Minute Strategy Session")
3. Copy the booking link (looks like: `https://calendly.com/dr-yourname/strategy-session`)
4. Replace in BOTH files

**Example:**
```javascript
// diagnostic.html line 747:
onclick="window.open('https://calendly.com/dr-smith/health-strategy','_blank')"

// index.html line 920:
<a href="https://calendly.com/dr-smith/health-strategy">Book a strategy session</a>
```

---

## 🟡 IMPORTANT - Professional Polish

### 3. Your Personal Information

**File:** `index.html`  
**Search for these and replace:**

| Placeholder | What to Replace With | Line Range |
|-------------|---------------------|------------|
| `[Your Name]` | Your actual name (e.g., "Dr. Sarah Johnson") | ~355 |
| `[X] years` | Years of experience (e.g., "12 years") | ~361 |
| `[Your Medical Degree]` | Your qualification (e.g., "MBBS, MRCP") | ~539 |
| `[Institution]` | University/College (e.g., "Imperial College London") | ~539 |
| `[Your specialisms]` | Your specialties (e.g., "performance medicine, endocrinology") | ~540 |

**Example Section (around line 355-365):**
```html
<!-- FIND THIS: -->
<div class="story-name">Dr. [Your Name]</div>
<div class="story-title">Physician · Founder Health Strategist<br>AEGIS Private Health</div>
<div class="credentials">
  <div class="cred-item">Qualified physician, [X] years clinical practice</div>

<!-- CHANGE TO: -->
<div class="story-name">Dr. Sarah Johnson</div>
<div class="story-title">Physician · Founder Health Strategist<br>AEGIS Private Health</div>
<div class="credentials">
  <div class="cred-item">Qualified physician, 12 years clinical practice</div>
```

---

### 4. Medical Credentials Section

**File:** `index.html`  
**Line:** ~538-550

**Find and replace:**

```html
<!-- CURRENT: -->
<div class="cred-card-val">[Your Medical Degree] — [Institution]</div>
<div class="cred-card-sub">[X] years of clinical practice across [specialisms]</div>

<!-- CHANGE TO YOUR INFO: -->
<div class="cred-card-val">MBBS, MRCP — Imperial College London</div>
<div class="cred-card-sub">12 years of clinical practice across performance medicine, metabolic health</div>
```

---

### 5. Media Mentions / Publications

**File:** `index.html`  
**Line:** ~558-565

**Current:**
```html
<span class="media-item">[Publication or event]</span>
<div class="media-sep"></div>
<span class="media-item">[Publication or event]</span>
```

**Replace with your actual media mentions:**
```html
<span class="media-item">Forbes Health</span>
<div class="media-sep"></div>
<span class="media-item">TEDx Speaker</span>
<div class="media-sep"></div>
<span class="media-item">The Entrepreneur Podcast</span>
<div class="media-sep"></div>
<span class="media-item">British Medical Journal</span>
```

*If you don't have media mentions yet, you can remove this entire section*

---

### 6. Contact Email Address

**File:** `index.html`  
**Line:** ~922

**Current:**
```html
<a href="mailto:hello@aegisprivatehealth.com">Contact</a>
```

**Change to your actual email:**
```html
<a href="mailto:contact@yourdomain.com">Contact</a>
```
OR
```html
<a href="mailto:dr.yourname@aegisprivatehealth.com">Contact</a>
```

---

## 🟢 OPTIONAL - Enhanced Experience

### 7. Custom Field Setup in GoHighLevel (If Using API Method)

If you chose the API method (not webhook), these custom fields will store detailed diagnostic data:

**In GoHighLevel:**
1. Go to **Settings → Custom Fields**
2. Select object type: **"Contact"**
3. Create these fields:

| Field Name | Type | Description |
|------------|------|-------------|
| `performance_score` | Number | Overall score out of 100 |
| `weakest_pillar` | Text | Their biggest gap (Energy/Sleep/Stress/etc) |
| `energy_score` | Number | Energy pillar score |
| `sleep_score` | Number | Sleep pillar score |
| `stress_score` | Number | Stress pillar score |
| `decision_score` | Number | Decision clarity score |
| `body_score` | Number | Physical vitality score |
| `diagnostic_date` | Date/Time | When they took the diagnostic |

**Note:** This is ONLY needed if using API method. Webhook method doesn't require this.

---

### 8. Tags Customization (Optional)

**File:** `diagnostic.html`  
**Line:** ~759

**Current tags:**
```javascript
TAGS: ['performance-diagnostic', 'lead-magnet', 'founder-health'],
```

**You can customize these to match your workflow:**
```javascript
TAGS: ['diagnostic-completed', 'hot-lead', 'needs-follow-up', 'founder'],
```

These tags help you segment and follow up with leads in GoHighLevel.

---

### 9. Company/Practice Details (Optional Polish)

**File:** `index.html`  
**Line:** ~549-556

Update these if you want to add more credibility:

```html
<div class="cred-card">
  <div class="cred-card-label">Also Founder Of</div>
  <div class="cred-card-val">SimplyHealth and Wealth</div>
  <div class="cred-card-sub">Bridging clinical medicine with entrepreneurial performance</div>
</div>
```

Change to your other ventures/qualifications or remove if not applicable.

---

## 📝 Quick Summary Checklist

Copy this and check off as you complete:

```
🔴 CRITICAL (Site won't work without these):
[ ] GoHighLevel Webhook URL OR API Key + Location ID
[ ] Calendly booking link (2 places)

🟡 IMPORTANT (Makes it look professional):
[ ] Your name (replace [Your Name])
[ ] Years of experience (replace [X] years)
[ ] Medical qualifications (replace [Your Medical Degree])
[ ] Institution (replace [Institution])
[ ] Specialisms (replace [specialisms])
[ ] Contact email address

🟢 OPTIONAL (Nice to have):
[ ] Media mentions/publications (or remove section)
[ ] Custom fields in GoHighLevel (if using API)
[ ] Customize tags for lead segmentation
[ ] Additional credentials/ventures
```

---

## 🚀 After You Provide Everything

**I recommend this order:**

1. **Add GoHighLevel webhook** (5 minutes)
2. **Add Calendly link** (2 minutes)
3. **Test the diagnostic** - Use your own email and verify data arrives in GHL
4. **Update personal info** (10 minutes)
5. **Polish with media mentions** (if applicable)
6. **Final test** - Run through entire flow

---

## 📧 What to Send Me

Just reply with:

```
GoHighLevel Webhook: https://hooks.gohighlevel.com/hooks/xyz...
Calendly Link: https://calendly.com/your-link
Your Name: Dr. [Your Name]
Years Experience: X years
Medical Degree: Your qualifications
Institution: Where you studied
Specialisms: Your specialties
Email: your@email.com
Media Mentions: [List them or say "none yet"]
```

**I'll update everything for you in one go!** ✅

Or if you prefer, I can show you exactly where to edit each file yourself.
