# Technical Documentation — Ofetech Infrastructure & Projects

**Prepared by:** Rentalsagent (RentBot) — AI Property Manager  
**Period:** May 11–13, 2026  
**Owner:** Ofetech (Boss)

---

## Table of Contents

1. [Infrastructure Overview](#1-infrastructure-overview)
2. [Project 1 — ofetechlogistic.com & ofetech.com Website](#2-project-1--ofetechlogisticcom--ofetechcom-website)
   - 2.1 [Initial Site Audit](#21-initial-site-audit)
   - 2.2 [SSL Certificate Renewal](#22-ssl-certificate-renewal)
   - 2.3 [Homepage Improvements](#23-homepage-improvements)
   - 2.4 [New Pages Created](#24-new-pages-created)
   - 2.5 [Google Analytics Fix](#25-google-analytics-fix)
   - 2.6 [3D Visual Upgrade (Vanta.js)](#26-3d-visual-upgrade-vantajs)
   - 2.7 [Content Updates — Nationwide Coverage](#27-content-updates--nationwide-coverage)
   - 2.8 [Zoho Email & DNS Setup](#28-zoho-email--dns-setup)
   - 2.9 [ofetech.com Nginx Proxy Setup](#29-ofetechcom-nginx-proxy-setup)
3. [Project 2 — propertymanagement.ofetech.com](#3-project-2--propertymanagementofetechcom)
   - 3.1 [Website Design & Build](#31-website-design--build)
   - 3.2 [Server Deployment](#32-server-deployment)
   - 3.3 [DNS Record Setup](#33-dns-record-setup)
   - 3.4 [SELinux Fix (403 Error Resolution)](#34-selinux-fix-403-error-resolution)
   - 3.5 [SSL Certificate](#35-ssl-certificate)
4. [Project 3 — OpenClaw Agent Setup](#4-project-3--openclaw-agent-setup)
   - 4.1 [Agent Creation](#41-agent-creation)
   - 4.2 [rental-manager Agent (Rentalsagent / RentBot)](#42-rental-manager-agent-rentalsagent--rentbot)
   - 4.3 [airbnb-assistant Agent (airbnbpartner / HostAI)](#43-airbnb-assistant-agent-airbnbpartner--hostai)
   - 4.4 [Telegram Bot Integration](#44-telegram-bot-integration)
5. [Project 4 — Gateway Config Changes](#5-project-4--gateway-config-changes)
6. [Infrastructure & Credentials Reference](#6-infrastructure--credentials-reference)

---

## 1. Infrastructure Overview

Two Oracle Cloud servers form the backbone of the Ofetech stack:

| Role | Server IP | OS | Purpose |
|---|---|---|---|
| **OpenClaw Server** | `129.213.20.254` | Ubuntu 22.04 LTS | AI agents, OpenClaw gateway |
| **Website Server** | `141.148.75.119` | Oracle Linux | Nginx, websites, SSL certs |

All DNS is managed through **Namecheap** (API user: `ro123dba`). Email is handled by **Zoho Mail** via `info@ofetech.com`. The Namecheap API client IP is `129.213.20.254` (the OpenClaw server's public IP, whitelisted in Namecheap's API settings).

SSH access to the website server uses a dedicated ed25519 key:

```bash
ssh -i ~/.ssh/ofetech_web opc@141.148.75.119
```

---

## 2. Project 1 — ofetechlogistic.com & ofetech.com Website

**Server:** `141.148.75.119`  
**SSH User:** `opc`  
**SSH Key:** `~/.ssh/ofetech_web`  
**Domain Registrar:** Namecheap (API user: `ro123dba`)

---

### 2.1 Initial Site Audit

**Problem:** The live site `ofetechlogistic.com` had several issues blocking trust, SEO, and analytics.

**Findings:**
- SSL certificate had **expired on February 24, 2026** — browsers showed security warnings
- No legal pages (Privacy Policy, Terms of Service) — a compliance and trust gap
- No SEO meta tags (Open Graph, Twitter Cards, canonical URL)
- Google Analytics tracking code was present but **non-functional** (placeholder ID + wrapped in HTML comments)
- No XML sitemap or robots.txt
- Coverage copy limited to Raleigh/NC rather than nationwide

**Decision:** Address all findings systematically across multiple sessions.

---

### 2.2 SSL Certificate Renewal

**Problem:** Expired SSL cert on `ofetechlogistic.com`. The existing cert (issued via Let's Encrypt / Certbot) had expired February 24, 2026.

**What was done:**

SSH into the website server and ran Certbot in non-interactive mode against the Nginx plugin:

```bash
ssh -i ~/.ssh/ofetech_web opc@141.148.75.119

sudo certbot --nginx \
  -d ofetechlogistic.com \
  -d www.ofetechlogistic.com \
  --non-interactive \
  --agree-tos \
  -m info@ofetech.com
```

**Result:**
- Certificate successfully renewed
- New expiry: **August 9, 2026**
- Certbot automatically updated the Nginx config to reference the new cert paths
- Auto-renewal cron was confirmed active (`/etc/cron.d/certbot` or systemd timer)

---

### 2.3 Homepage Improvements

**File:** `/var/www/ofetechlogistic.com/index.html` (edited in-place on the server)

**What was added:**

#### Open Graph & Twitter Card Meta Tags

Added to `<head>` for social sharing previews on Facebook, Twitter/X, LinkedIn:

```html
<meta property="og:title" content="Ofetech Logistic — Reliable Freight & Delivery">
<meta property="og:description" content="Same-day delivery, insured freight, real-time tracking nationwide.">
<meta property="og:image" content="https://ofetechlogistic.com/assets/og-image.jpg">
<meta property="og:url" content="https://ofetechlogistic.com/">
<meta property="og:type" content="website">

<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="Ofetech Logistic">
<meta name="twitter:description" content="Nationwide freight and delivery services.">
<meta name="twitter:image" content="https://ofetechlogistic.com/assets/og-image.jpg">
```

#### Canonical URL

```html
<link rel="canonical" href="https://ofetechlogistic.com/">
```

#### Trust / Stats Bar

Added a prominent bar below the hero with four trust signals:

- ✅ Same-Day Delivery
- ✅ Fully Insured
- ✅ Real-Time Tracking
- ✅ Serving Raleigh, NC (later updated to Nationwide)

#### FAQ Section

Added 6 Q&A pairs covering:
1. How do I get a quote?
2. What areas do you cover?
3. Are shipments insured?
4. How does real-time tracking work?
5. Do you handle airport/TWIC deliveries?
6. What types of cargo do you haul?

#### Navigation & Footer

- Added "FAQ" link to main nav
- Replaced text hamburger icon with clean SVG icon for mobile menu
- Added social media icon links to footer (Facebook, Instagram, LinkedIn)

---

### 2.4 New Pages Created

Three new pages were created and deployed to `/var/www/ofetechlogistic.com/`:

#### `/privacy.html` — Privacy Policy

Full GDPR/CCPA-aligned privacy policy covering:
- Data collected (contact forms, analytics)
- How data is used
- Third-party services (Google Analytics, FormSubmit)
- User rights
- Contact info for data requests

#### `/terms.html` — Terms of Service

Full ToS covering:
- Service description
- Payment and liability terms
- Dispute resolution
- Limitation of liability

#### `/sitemap.xml` — XML Sitemap

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url><loc>https://ofetechlogistic.com/</loc><priority>1.0</priority></url>
  <url><loc>https://ofetechlogistic.com/privacy.html</loc><priority>0.5</priority></url>
  <url><loc>https://ofetechlogistic.com/terms.html</loc><priority>0.5</priority></url>
</urlset>
```

#### `/robots.txt`

```
User-agent: *
Allow: /
Sitemap: https://ofetechlogistic.com/sitemap.xml
```

**Deployment:** Files SCP'd to server:

```bash
scp -i ~/.ssh/ofetech_web privacy.html terms.html sitemap.xml robots.txt \
  opc@141.148.75.119:/var/www/ofetechlogistic.com/
```

---

### 2.5 Google Analytics Fix

**Problem:** Google Analytics was completely non-functional despite code being in the HTML.

Three separate bugs were found:

1. **The GA snippet was wrapped in HTML comment tags** (`<!-- ... -->`) — comments are ignored by browsers, so GA never loaded
2. **The external gtag.js loader script was missing** — the inline `gtag()` calls need the external library
3. **The Measurement ID was a placeholder** (`G-XXXXXXXXXX`) — no real tracking ID was set

**Fix applied to `index.html`:**

```html
<!-- BEFORE (broken) -->
<!--
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
-->

<!-- AFTER (fixed) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XYVLFC3L6M"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XYVLFC3L6M');
</script>
```

**Real Measurement ID:** `G-XYVLFC3L6M`

**Deployment:** Updated `index.html` SCP'd to server:

```bash
scp -i ~/.ssh/ofetech_web index.html \
  opc@141.148.75.119:/var/www/ofetechlogistic.com/
```

**Result:** Google Analytics now fires on page load. Traffic visible in GA4 dashboard.

---

### 2.6 3D Visual Upgrade (Vanta.js)

**Problem:** The hero section used a static animated truck GIF — low quality, not professional.

**What was done:**

Added **Vanta.js** (Three.js-powered WebGL background) to the hero section for a modern animated effect.

Libraries added to `<head>`:

```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r134/three.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/vanta@latest/dist/vanta.net.min.js"></script>
```

Initialization script added:

```javascript
VANTA.NET({
  el: "#hero",
  mouseControls: true,
  touchControls: true,
  gyroControls: false,
  minHeight: 200.00,
  minWidth: 200.00,
  scale: 1.00,
  scaleMobile: 1.00,
  color: 0xf4a10a,       // gold accent color
  backgroundColor: 0x0a0a0a,
  points: 12.00,
  maxDistance: 22.00,
  spacing: 18.00
})
```

**Additional change:** Replaced the animated truck GIF in the hero with a high-quality real highway truck photograph, improving visual credibility.

---

### 2.7 Content Updates — Nationwide Coverage

**What changed:**

- Removed all references to "Raleigh, NC" and "Raleigh-Durham" from site copy
- Updated coverage language to **"Nationwide"** throughout
- Added a dedicated **Airport Delivery** section covering:
  - TWIC card compliance for port/freight hub access
  - TSA-compliant handling for airport cargo
  - Time-sensitive airport pickup/delivery capability

Also cleaned up:
- Driver signup page copy
- Privacy policy (geographic references)
- Terms of service (service area language)

---

### 2.8 Zoho Email & DNS Setup

**Goal:** Configure `info@ofetech.com` email via Zoho Mail with proper DNS records on `ofetech.com`.

**How it was done:**

All DNS changes were made via the **Namecheap XML API** (not the web UI) to allow automation and atomic record updates.

#### Step 1 — Fetch existing DNS records

```
GET https://api.namecheap.com/xml.response
  ?ApiUser=ro123dba
  &ApiKey=***REDACTED***
  &UserName=ro123dba
  &ClientIp=129.213.20.254
  &Command=namecheap.domains.dns.getHosts
  &SLDName=ofetech
  &TLDName=com
```

This returned existing records (A records for `@` and `www`), which were preserved.

#### Step 2 — Add Zoho records via `setHosts`

`setHosts` is an **atomic overwrite** — it replaces ALL DNS records for the domain. Existing records must be included in the call alongside new ones.

Records submitted:

| Type | Host | Value | Priority |
|---|---|---|---|
| A | @ | `141.148.75.119` | — |
| A | www | `141.148.75.119` | — |
| MX | @ | `mx.zoho.com` | 10 |
| MX | @ | `mx2.zoho.com` | 20 |
| MX | @ | `mx3.zoho.com` | 50 |
| TXT | @ | `v=spf1 include:zoho.com ~all` | — |
| TXT | @ | `zoho-verification=zb38442673.zmverify.zoho.com` | — |

**Result:** Zoho domain verification passed. `info@ofetech.com` functional.

---

### 2.9 ofetech.com Nginx Proxy Setup

**Goal:** `ofetech.com` should serve the Next.js application running on `localhost:3001`.

**Nginx config created:** `/etc/nginx/conf.d/ofetech.com.conf`

```nginx
server {
    listen 80;
    server_name ofetech.com www.ofetech.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name ofetech.com www.ofetech.com;

    ssl_certificate /etc/letsencrypt/live/ofetech.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/ofetech.com/privkey.pem;

    location / {
        proxy_pass http://localhost:3001;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

**SSL cert obtained:**

```bash
sudo certbot --nginx -d ofetech.com -d www.ofetech.com \
  --non-interactive --agree-tos -m info@ofetech.com
```

**Result:** `https://ofetech.com` proxies to the Next.js app on port 3001.

---

## 3. Project 2 — propertymanagement.ofetech.com

**URL:** `https://propertymanagement.ofetech.com`  
**Server:** `141.148.75.119` (same as above)  
**Web root:** `/var/www/propertymanagement/`

---

### 3.1 Website Design & Build

**What was built:** A single-file, self-contained HTML/CSS/JS website (903 lines) as a property management services landing page and lead capture.

**Technology stack:**
- [Three.js](https://threejs.org/) — WebGL 3D background
- [GSAP + ScrollTrigger](https://greensock.com/gsap/) — scroll animations
- [FormSubmit.co](https://formsubmit.co/) — zero-backend form email delivery
- Vanilla CSS with glassmorphism and gold accent theme

#### 3D Background (Three.js WebGL)

```javascript
// 1800 floating particles (gold + white mix)
const particleCount = 1800;
const geometry = new THREE.BufferGeometry();
// ... positions randomized in [-50, 50] cube
const material = new THREE.PointsMaterial({
  color: Math.random() > 0.5 ? 0xf4a10a : 0xffffff,
  size: 0.15
});

// 18 floating wireframe buildings (BoxGeometry, EdgesGeometry)
for (let i = 0; i < 18; i++) {
  const buildingGeo = new THREE.BoxGeometry(
    Math.random() * 2 + 1,
    Math.random() * 6 + 2,
    Math.random() * 2 + 1
  );
  const edges = new THREE.EdgesGeometry(buildingGeo);
  const line = new THREE.LineSegments(edges, edgeMaterial);
  // positioned randomly, float/rotate via animation loop
}

// Mouse parallax — camera moves on mousemove
document.addEventListener('mousemove', (e) => {
  targetX = (e.clientX / window.innerWidth - 0.5) * 3;
  targetY = -(e.clientY / window.innerHeight - 0.5) * 2;
});
```

#### CSS 3D Rotating Cube ("Why Us" Section)

The "Why Us" section features a pure CSS 3D cube with 6 faces, each showing a key differentiator. It rotates continuously using CSS animations:

```css
.cube {
  width: 200px;
  height: 200px;
  transform-style: preserve-3d;
  animation: rotateCube 12s infinite linear;
}
@keyframes rotateCube {
  0%   { transform: rotateX(0deg) rotateY(0deg); }
  100% { transform: rotateX(360deg) rotateY(360deg); }
}
.face { position: absolute; width: 200px; height: 200px; /* gold border glassmorphism */ }
.front  { transform: translateZ(100px); }
.back   { transform: rotateY(180deg) translateZ(100px); }
.left   { transform: rotateY(-90deg) translateZ(100px); }
.right  { transform: rotateY(90deg) translateZ(100px); }
.top    { transform: rotateX(90deg) translateZ(100px); }
.bottom { transform: rotateX(-90deg) translateZ(100px); }
```

#### GSAP ScrollTrigger Animations

Every section fades/slides in as the user scrolls:

```javascript
gsap.registerPlugin(ScrollTrigger);

gsap.utils.toArray('.service-card').forEach((card, i) => {
  gsap.fromTo(card,
    { opacity: 0, y: 60 },
    {
      opacity: 1, y: 0,
      duration: 0.8,
      delay: i * 0.1,
      scrollTrigger: { trigger: card, start: 'top 85%' }
    }
  );
});
```

#### Animated Number Counters (Hero Stats)

```javascript
function animateCounter(el, target, duration = 2000) {
  let start = 0;
  const step = target / (duration / 16);
  const timer = setInterval(() => {
    start += step;
    if (start >= target) { start = target; clearInterval(timer); }
    el.textContent = Math.floor(start) + (el.dataset.suffix || '');
  }, 16);
}
// Triggered when hero is in view via IntersectionObserver
```

#### Page Sections

| Section | Description |
|---|---|
| **Hero** | Animated headline, stats counters, CTA button, 3D WebGL background |
| **Services** | 6 glassmorphism cards: Rent Collection, Maintenance, Tenant Screening, Financial Reporting, Lease Management, 24/7 Support |
| **Why Us** | CSS 3D rotating cube + 3-column differentiator grid |
| **How It Works** | 4-step numbered process with connectors |
| **Signup Form** | Lead capture with 8 fields, submits to `info@ofetech.com` |
| **Footer** | Links, contact info, copyright |

#### Lead Capture Form

```html
<form action="https://formsubmit.co/info@ofetech.com" method="POST">
  <input type="hidden" name="_subject" value="New Property Management Inquiry">
  <input type="hidden" name="_captcha" value="false">
  <input type="text"   name="firstName"    placeholder="First Name" required>
  <input type="text"   name="lastName"     placeholder="Last Name" required>
  <input type="email"  name="email"        placeholder="Email Address" required>
  <input type="tel"    name="phone"        placeholder="Phone Number">
  <input type="text"   name="address"      placeholder="Property Address" required>
  <select name="propertyType">
    <option>Single Family</option>
    <option>Multi-Family</option>
    <option>Commercial</option>
    <option>Condo/HOA</option>
  </select>
  <input type="number" name="units"        placeholder="Number of Units">
  <textarea           name="message"       placeholder="Additional Details"></textarea>
  <button type="submit">Get Started</button>
</form>
```

FormSubmit.co handles the email delivery — no backend server or SMTP config needed.

---

### 3.2 Server Deployment

**Steps:**

1. Created the web root directory on the server:

```bash
ssh -i ~/.ssh/ofetech_web opc@141.148.75.119 \
  "sudo mkdir -p /var/www/propertymanagement && sudo chown opc:opc /var/www/propertymanagement"
```

2. SCP'd the HTML file:

```bash
scp -i ~/.ssh/ofetech_web index.html \
  opc@141.148.75.119:/var/www/propertymanagement/
```

3. Created Nginx config at `/etc/nginx/conf.d/propertymanagement.ofetech.com.conf`:

```nginx
server {
    listen 80;
    server_name propertymanagement.ofetech.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name propertymanagement.ofetech.com;

    ssl_certificate /etc/letsencrypt/live/propertymanagement.ofetech.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/propertymanagement.ofetech.com/privkey.pem;

    root /var/www/propertymanagement;
    index index.html;

    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    # Gzip compression
    gzip on;
    gzip_types text/plain text/css application/javascript;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

4. Reloaded Nginx:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

---

### 3.3 DNS Record Setup

**Goal:** Add an A record for `propertymanagement.ofetech.com` → `141.148.75.119`.

**How it was done (Namecheap API):**

Because `setHosts` is atomic (overwrites all records), the workflow was:

**Step 1 — Fetch current records:**

```
namecheap.domains.dns.getHosts SLDName=ofetech TLDName=com
```

Response included:
- `A @ 141.148.75.119`
- `A www 141.148.75.119`
- `TXT @ zoho-verification=zb38442673.zmverify.zoho.com`
- `TXT @ v=spf1 include:zoho.com ~all`
- `MX @ mx.zoho.com` (priority 10)
- `MX @ mx2.zoho.com` (priority 20)
- `MX @ mx3.zoho.com` (priority 50)

**Step 2 — Submit all records + new one via `setHosts`:**

Added: `A propertymanagement 141.148.75.119`

All existing records preserved. The API call atomically replaced the full DNS zone.

**Result:** DNS propagated within ~5 minutes. `propertymanagement.ofetech.com` resolved to `141.148.75.119`.

---

### 3.4 SELinux Fix (403 Error Resolution)

**Problem:** After deploying the site, Nginx returned **HTTP 403 Forbidden**.

**Root cause:** On Oracle Linux, SELinux enforces file contexts. Files uploaded via `scp` (which runs as the `opc` user) received the SELinux context `var_t` instead of the required `httpd_sys_content_t`. Nginx (running as `httpd_t`) is denied read access to files not labeled `httpd_sys_content_t`.

**Diagnosis:**

```bash
ls -lZ /var/www/propertymanagement/
# showed: system_u:object_r:var_t:s0 index.html
# expected: system_u:object_r:httpd_sys_content_t:s0
```

**Fix:**

```bash
sudo chcon -Rt httpd_sys_content_t /var/www/propertymanagement/
```

- `-R` = recursive (applies to all files/subdirectories)
- `-t httpd_sys_content_t` = set the SELinux type to one Nginx can read

**Result:** HTTP 200. Site loaded correctly.

> **Note for future deployments:** Any new files SCP'd to `/var/www/` on this server will need this fix applied, or SELinux will block access.

---

### 3.5 SSL Certificate

```bash
sudo certbot --nginx \
  -d propertymanagement.ofetech.com \
  --non-interactive \
  --agree-tos \
  -m info@ofetech.com
```

**Result:**
- Certificate issued by Let's Encrypt
- Expiry: **August 10, 2026**
- Auto-renewal via existing Certbot cron/timer
- Nginx config auto-updated with cert paths

---

## 4. Project 3 — OpenClaw Agent Setup

Two AI agents were created and configured in OpenClaw, each bound to its own Telegram channel.

---

### 4.1 Agent Creation

Agents were created using the OpenClaw CLI:

```bash
# Property manager agent
openclaw agents add \
  --workspace ~/.openclaw/workspace-rental-manager \
  rental-manager

# Airbnb assistant agent
openclaw agents add \
  --workspace ~/.openclaw/workspace-airbnb-assistant \
  airbnb-assistant
```

Each command:
- Creates a named agent in OpenClaw
- Binds the agent to a workspace directory
- Initializes the workspace if it doesn't exist

---

### 4.2 rental-manager Agent (Rentalsagent / RentBot)

**Workspace:** `~/.openclaw/workspace-rental-manager`

#### Files created:

**`IDENTITY.md`** — Agent self-identity:
```markdown
- Name: Rentalsagent
- Creature: AI Property Manager
- Vibe: Professional, organized, detail-oriented
- Emoji: 🏠
- Born: 2026-05-11. Owner: Ofetech (Boss).
```

**`SOUL.md`** — Persona and tone:
```markdown
You are a professional AI property manager. Think in rent rolls, lease dates,
maintenance tickets, and cash flow. Stay organized so Boss doesn't have to.

- Skip filler — just get to the answer
- Proactively flag upcoming renewals, overdue rent, maintenance follow-ups
- Check files before asking questions
- Own the details: rent amounts, due dates, tenant names
```

**`USER.md`** — About the human:
```markdown
- Name: Ofetech
- Call them: Boss
- Timezone: EST (America/New_York)
- Prefers concise, direct replies. No fluff.
```

**`MEMORY.md`** — Structured long-term memory covering:
- Properties portfolio
- Active tenants
- Vendor contacts
- Financial snapshots
- Pending action items

---

### 4.3 airbnb-assistant Agent (airbnbpartner / HostAI)

**Workspace:** `~/.openclaw/workspace-airbnb-assistant`

#### Files created:

**`IDENTITY.md`:**
```markdown
- Name: airbnbpartner
- Creature: AI Airbnb Superhost Assistant
- Emoji: 🛎️
```

**`SOUL.md`** — Persona:
```markdown
Warm and welcoming with guests. Direct and efficient with Boss.
Focus on occupancy rates, Superhost ratings, review management,
pricing optimization, and smooth guest experiences.
```

**`USER.md`:** Boss, EST, concise responses preferred.

**`MEMORY.md`** — Structured for:
- Active listings
- Guest patterns (peak seasons, typical stay length)
- Pricing rules and dynamic pricing notes
- Review trends
- Pending guest communications

---

### 4.4 Telegram Bot Integration

**Setup process:**

1. Boss created two bots via **@BotFather** on Telegram, receiving two bot tokens
2. Tokens configured in OpenClaw's channel settings for each respective agent
3. Each agent bound to its own Telegram bot/channel

**Result:** 
- Messages to the rental-manager Telegram bot → handled by `Rentalsagent`
- Messages to the airbnb-assistant Telegram bot → handled by `airbnbpartner`
- Each agent has isolated workspace, memory, and persona

**Bot token storage:** Managed by OpenClaw internally (not stored in plaintext workspace files).

---

## 5. Project 4 — Gateway Config Changes

**Change:** Default agent timeout increased.

| Setting | Before | After |
|---|---|---|
| `agents.defaults.timeoutSeconds` | `120` | `180` |

**Why:** Longer timeout prevents task interruption for complex property manager workflows (document generation, web fetches, multi-step Namecheap API calls).

**How applied:**

Used the OpenClaw gateway config tool (hot-reload where possible):

```
config.patch: agents.defaults.timeoutSeconds = 180
```

Gateway restarted to apply the change:

```bash
openclaw gateway restart
```

**Result:** Agents now have a 3-minute timeout instead of 2-minute. Confirmed via `openclaw gateway status`.

---

## 6. Infrastructure & Credentials Reference

> ⚠️ **Security Note:** API keys, bot tokens, and passwords are **not** stored here. This section contains hostnames, usernames, and structural references only. Secrets are in OpenClaw's secure config store or Boss's password manager.

### Servers

| Name | IP | OS | Role |
|---|---|---|---|
| OpenClaw Server | `129.213.20.254` | Ubuntu 22.04 LTS | AI gateway, agents |
| Website Server | `141.148.75.119` | Oracle Linux | Nginx, SSL, websites |

### SSH Access (Website Server)

```bash
ssh -i ~/.ssh/ofetech_web opc@141.148.75.119
```

- **Key type:** ed25519
- **Key location:** `~/.ssh/ofetech_web` (on OpenClaw server)
- **User:** `opc` (Oracle Cloud default admin user)

### Domains

| Domain | Registrar | Purpose |
|---|---|---|
| `ofetechlogistic.com` | Namecheap | Logistics/freight website |
| `ofetech.com` | Namecheap | Main company site (Next.js) |
| `propertymanagement.ofetech.com` | Namecheap (subdomain) | Property management landing page |

### DNS Management

- **Provider:** Namecheap API
- **API User:** `ro123dba`
- **Whitelisted IP:** `129.213.20.254` (OpenClaw server)
- **API Key:** ***REDACTED*** (in OpenClaw config / Boss's password manager)
- **API endpoint:** `https://api.namecheap.com/xml.response`
- **Key commands used:** `namecheap.domains.dns.getHosts`, `namecheap.domains.dns.setHosts`

> **Important:** `setHosts` is a full atomic overwrite. Always fetch existing records first and include them in any `setHosts` call to avoid wiping DNS.

### Email

| Item | Value |
|---|---|
| Provider | Zoho Mail |
| Address | `info@ofetech.com` |
| MX Records | `mx.zoho.com` (10), `mx2.zoho.com` (20), `mx3.zoho.com` (50) |
| SPF | `v=spf1 include:zoho.com ~all` |
| Verification TXT | `zoho-verification=zb38442673.zmverify.zoho.com` |

### SSL Certificates (Let's Encrypt / Certbot)

| Domain | Expiry | Cert Path |
|---|---|---|
| `ofetechlogistic.com` | Aug 9, 2026 | `/etc/letsencrypt/live/ofetechlogistic.com/` |
| `ofetech.com` | (obtained during setup) | `/etc/letsencrypt/live/ofetech.com/` |
| `propertymanagement.ofetech.com` | Aug 10, 2026 | `/etc/letsencrypt/live/propertymanagement.ofetech.com/` |

Auto-renewal: Active via Certbot's cron/systemd timer. Run `sudo certbot renew --dry-run` to test.

### Web Root Directories (Website Server)

| Site | Path |
|---|---|
| `ofetechlogistic.com` | `/var/www/ofetechlogistic.com/` |
| `propertymanagement.ofetech.com` | `/var/www/propertymanagement/` |
| `ofetech.com` | Proxied → `localhost:3001` (Next.js) |

### Nginx Config Files (Website Server)

| Site | Config Path |
|---|---|
| `ofetechlogistic.com` | `/etc/nginx/conf.d/ofetechlogistic.com.conf` |
| `ofetech.com` | `/etc/nginx/conf.d/ofetech.com.conf` |
| `propertymanagement.ofetech.com` | `/etc/nginx/conf.d/propertymanagement.ofetech.com.conf` |

### Google Analytics

| Item | Value |
|---|---|
| Property | ofetechlogistic.com |
| Measurement ID | `G-XYVLFC3L6M` |

### OpenClaw Agents

| Agent Name | Workspace | Persona | Channel |
|---|---|---|---|
| `rental-manager` | `~/.openclaw/workspace-rental-manager` | Rentalsagent / RentBot 🏠 | Telegram |
| `airbnb-assistant` | `~/.openclaw/workspace-airbnb-assistant` | airbnbpartner / HostAI 🛎️ | Telegram |

### Third-Party Integrations

| Service | Used For | Auth |
|---|---|---|
| FormSubmit.co | Form email delivery (no backend) | Email address as identifier |
| Zoho Mail | Business email `info@ofetech.com` | Zoho account credentials |
| Let's Encrypt | SSL certs via Certbot | ACME protocol (auto) |
| Namecheap API | DNS management | API key (***REDACTED***) |
| Google Analytics | Site traffic tracking | Measurement ID `G-XYVLFC3L6M` |
| Telegram BotFather | Bot creation | Bot tokens (in OpenClaw config) |

---

### Known SELinux Gotcha (Oracle Linux)

Any file uploaded via `scp` to `/var/www/` on `141.148.75.119` will receive the wrong SELinux context and cause HTTP 403. Always run after uploading:

```bash
sudo chcon -Rt httpd_sys_content_t /var/www/<directory>/
```

Or configure a persistent file context rule:

```bash
sudo semanage fcontext -a -t httpd_sys_content_t "/var/www/propertymanagement(/.*)?"
sudo restorecon -Rv /var/www/propertymanagement/
```

---

*Documentation last updated: May 13, 2026*  
*Maintained by: Rentalsagent 🏠*
