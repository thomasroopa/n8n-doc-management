# Setup Guide: Email Attachment → Google Drive Images

Complete installation and configuration guide for deploying the workflow.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Google Cloud Platform Setup](#google-cloud-platform-setup)
3. [n8n Installation](#n8n-installation)
4. [Workflow Import](#workflow-import)
5. [Gmail Configuration](#gmail-configuration)
6. [Google Drive Configuration](#google-drive-configuration)
7. [Testing & Validation](#testing--validation)
8. [Troubleshooting](#troubleshooting)
9. [Maintenance](#maintenance)

---

## Prerequisites

### Required Software

| Tool | Version | Purpose |
|------|---------|---------|
| n8n | ≥1.0.0 | Workflow automation platform |
| Node.js | ≥18.x | Runtime environment |
| Docker | ≥20.x (optional) | Containerized deployment |
| Google Account | N/A | Gmail & Drive access |

### Required Accounts
- Google Workspace or Gmail account
- Google Cloud Platform account (free tier works)
- n8n instance (self-hosted or cloud)

### Required Skills
- Basic JavaScript knowledge
- Understanding of OAuth 2.0
- Familiarity with n8n interface
- Google API Console navigation

---

## Google Cloud Platform Setup

### Step 1: Create GCP Project

1. Navigate to [Google Cloud Console](https://console.cloud.google.com)
2. Click "Select a Project" → "New Project"
3. Enter project name: `n8n-email-automation`
4. Click "Create"

### Step 2: Enable Required APIs

```bash
# Navigate to APIs & Services → Library
# Search and enable:
```

1. **Gmail API**
   - Search: "Gmail API"
   - Click "Enable"
   - Wait for activation (~30 seconds)

2. **Google Drive API**
   - Search: "Google Drive API"
   - Click "Enable"
   - Wait for activation (~30 seconds)

### Step 3: Create OAuth 2.0 Credentials

#### Configure OAuth Consent Screen

1. Navigate to: **APIs & Services → OAuth consent screen**
2. Select: **External** (for personal Gmail) or **Internal** (for Workspace)
3. Click "Create"

4. Fill Application Information:
   ```
   App name: n8n Email to Drive
   User support email: your@email.com
   Developer contact: your@email.com
   ```

5. Click "Save and Continue"

6. Add Scopes:
   ```
   https://www.googleapis.com/auth/gmail.readonly
   https://www.googleapis.com/auth/drive.file
   ```

7. Add Test Users (if External):
   - Add your email address
   - Click "Save and Continue"

8. Click "Back to Dashboard"

#### Create OAuth Client

1. Navigate to: **APIs & Services → Credentials**
2. Click "Create Credentials" → "OAuth client ID"
3. Select: **Web application**
4. Configure:
   ```
   Name: n8n OAuth Client
   
   Authorized JavaScript origins:
   - https://your-n8n-instance.com
   
   Authorized redirect URIs:
   - https://your-n8n-instance.com/rest/oauth2-credential/callback
   ```

5. Click "Create"
6. **Save the Client ID and Client Secret** (you'll need these)

---

## n8n Installation

### Option 1: Docker (Recommended)

```bash
# Create directory
mkdir -p ~/n8n-data

# Run n8n container
docker run -d \
  --name n8n \
  -p 5678:5678 \
  -v ~/n8n-data:/home/node/.n8n \
  -e N8N_BASIC_AUTH_ACTIVE=true \
  -e N8N_BASIC_AUTH_USER=admin \
  -e N8N_BASIC_AUTH_PASSWORD=your_secure_password \
  n8nio/n8n

# Access n8n at http://localhost:5678
```

### Option 2: NPM Global Install

```bash
# Install n8n globally
npm install n8n -g

# Start n8n
n8n start

# Access n8n at http://localhost:5678
```

### Option 3: n8n Cloud

1. Visit [n8n.cloud](https://n8n.cloud)
2. Create account
3. Launch workspace
4. Skip to [Workflow Import](#workflow-import)

---

## Workflow Import

### Step 1: Download Workflow

```bash
# Clone repository or download workflow.json
git clone https://github.com/yourorg/n8n-workflows.git
cd n8n-workflows/Automated\ Document\ Management\ Ecosystem/exports
```

### Step 2: Import to n8n

1. Open n8n interface
2. Click **"Add Workflow"** or **"+"** button
3. Click **"Import from File"**
4. Select `workflow.json`
5. Click "Import"

### Step 3: Verify Import

Check that all nodes are present:
- Gmail Trigger
- Extract Date from Subject (Code)
- Create folder (Google Drive)
- Filter Images from Email (Code)
- Download Image (HTTP Request)
- Normalize Image MIME Type (Code)
- Upload to Drive (Google Drive)

---

## Gmail Configuration

### Step 1: Create Gmail Credential

1. In n8n, navigate to: **Credentials** → **Add Credential**
2. Search for: **Gmail OAuth2 API**
3. Click to configure

4. Fill in OAuth details:
   ```
   Name: Gmail Production
   Client ID: [from GCP OAuth client]
   Client Secret: [from GCP OAuth client]
   ```

5. Click **"Sign in with Google"**
6. Select your Google account
7. Grant permissions:
   - Read email messages
   - View email labels
8. Click "Allow"
9. Click "Create" in n8n

### Step 2: Configure Gmail Trigger Node

1. Open workflow in n8n
2. Click **"Gmail Trigger"** node
3. Select credential: **Gmail Production**

4. Configure Trigger:
   ```
   Trigger On: Message Received
   Poll Times: Every 1 minute
   Simple: No (advanced mode)
   ```

5. Set Filters:
   ```json
   {
     "q": "from:sender@example.com OR subject:\"Daily Report\""
   }
   ```
   
   **Examples:**
   ```
   from:reports@company.com
   subject:"Daily Dashboard"
   from:noreply@monitoring.com subject:"System Status"
   has:attachment
   ```

6. Enable Options:
   - Download Attachments: `true`
   - Attachment Prefix: `attachment_`

7. Click "Save"

### Step 3: Test Gmail Trigger

1. Send a test email matching your filter
2. In n8n, click **"Execute Workflow"**
3. Verify the Gmail Trigger node shows "1 item"
4. Check output contains:
   - `subject`
   - `html` (email body)
   - `date`

---

## Google Drive Configuration

### Step 1: Create Drive Credential

1. Navigate to: **Credentials** → **Add Credential**
2. Search: **Google Drive OAuth2 API**
3. Click to configure

4. Fill in OAuth details:
   ```
   Name: Drive Production
   Client ID: [same as Gmail]
   Client Secret: [same as Gmail]
   ```

5. Click **"Sign in with Google"**
6. Grant permissions:
   - View and manage Google Drive files
   - Create folders
7. Click "Allow"
8. Click "Create"

### Step 2: Configure "Create Folder" Node

1. Click **"Create folder"** node
2. Select credential: **Drive Production**

3. Configure:
   ```
   Resource: Folder
   Operation: Create
   
   Name: ={{ new Date().toISOString().split('T')[0] }}
   
   Drive:
   - Select: My Drive
   
   Parent Folder:
   - Select: / (Root folder)
   ```

4. **Important:** If you want a custom parent folder:
   - Create folder in Google Drive first
   - In n8n, refresh folder list
   - Select your target folder

5. Click "Save"

### Step 3: Configure "Upload to Drive" Node

1. Click **"Upload to Drive"** node
2. Select credential: **Drive Production**

3. Configure:
   ```
   Resource: File
   Operation: Upload
   
   Drive: My Drive
   
   Folder:
   - Mode: By ID
   - Folder ID: ={{ $json.folderId }}
   
   Binary Property: file
   
   File Name: ={{ $json.fileName }}
   ```

4. Advanced Options:
   ```json
   {
     "googleFileConvert": false,
     "ocr": false
   }
   ```

5. Click "Save"

---

## Testing & Validation

### Pre-Flight Checklist

Before activating, verify:
- [ ] Gmail credential connected successfully
- [ ] Drive credential connected successfully
- [ ] Gmail filter query matches your use case
- [ ] Drive parent folder is correct
- [ ] All code nodes have no syntax errors

### Test Execution

#### Step 1: Manual Test

1. In n8n workflow editor
2. Click **"Execute Workflow"** button
3. Send a test email matching your filter
4. Wait 60 seconds (poll interval)
5. Check execution results

**Expected Results:**
```
Gmail Trigger: 1 item (email data)
Extract Date: 1 item (with folderDateName)
Create folder: 1 item (folder created)
Filter Images: 6 items (extracted images)
Download Image: 6 items (binary data)
Normalize MIME: 6 items (processed)
Upload to Drive: 6 items (uploaded)
```

#### Step 2: Verify in Google Drive

1. Open [Google Drive](https://drive.google.com)
2. Look for folder: `2026-03-24` (today's date)
3. Open folder
4. Check images are present
5. Verify filenames

#### Step 3: Test Edge Cases

Send test emails with:
- No images (should create empty folder)
- Only logo images (should filter them out)
- Mixed image types (PNG, JPG, WebP)
- Date in subject: "Report 2026-03-15"
- No date in subject (should use email date)

### Activate Workflow

1. Click workflow name at top
2. Toggle **"Active"** switch to ON
3. Workflow now runs automatically every minute

---

## Troubleshooting

### Issue 1: Gmail Trigger Not Firing

**Symptoms:** Workflow doesn't execute when email arrives

**Diagnostics:**
```bash
# Check n8n logs
docker logs n8n -f --tail 100

# Look for Gmail API errors
```

**Solutions:**

1. **Check Gmail filter syntax:**
   ```
   ✅ from:sender@example.com
   ❌ from = sender@example.com
   
   ✅ subject:"Report"
   ❌ subject:Report (use quotes for phrases)
   ```

2. **Verify API quota:**
   - Go to GCP Console → APIs & Services → Dashboard
   - Check Gmail API requests
   - Free tier: 1 billion requests/day (usually sufficient)

3. **Re-authenticate:**
   - Credentials → Gmail Production → Edit
   - Click "Sign in with Google" again
   - Grant permissions

4. **Check poll interval:**
   - Minimum: 1 minute
   - If testing, use "Execute Workflow" button

---

### Issue 2: Images Not Uploading

**Symptoms:** Images extracted but not in Drive

**Diagnostics:**
```javascript
// Add this to "Normalize MIME Type" node for debugging:
console.log('MIME Type:', item.binary.file.mimeType);
console.log('File size:', item.binary.file.data.length);
```

**Solutions:**

1. **Check Drive credentials:**
   - Credentials → Drive Production
   - Test connection
   - Re-authenticate if needed

2. **Verify folder ID:**
   - Add a debug node after "Create folder"
   - Check `folderId` is present
   - Should be a long string: `1AbCdEfGhIjKlMnOpQrStUvWxYz`

3. **Check MIME type:**
   - Should be: `image/jpeg`, `image/png`, `image/webp`
   - Not: `application/octet-stream`

4. **File size limits:**
   - Google Drive free: 15 GB total
   - Individual file: 5 TB (not an issue for images)

---

### Issue 3: Wrong Date in Folder Name

**Symptoms:** Folder created with incorrect date

**Diagnostics:**

Add debug output to "Extract Date from Subject" node:
```javascript
console.log('Subject:', subject);
console.log('Date Match:', dateMatch);
console.log('Final Date:', dateString);
```

**Solutions:**

1. **Update date regex for your format:**
   ```javascript
   // Current: YYYY-MM-DD
   const dateMatch = subject.match(/(\d{4}-\d{2}-\d{2})/);
   
   // For MM/DD/YYYY:
   const dateMatch = subject.match(/(\d{2}\/\d{2}\/\d{4})/);
   // Then convert to YYYY-MM-DD
   
   // For DD-MMM-YYYY (e.g., 24-Mar-2026):
   const dateMatch = subject.match(/(\d{2}-[A-Za-z]{3}-\d{4})/);
   ```

2. **Check email date format:**
   ```javascript
   // If email date is wrong timezone:
   dateString = DateTime.fromISO(gmailItem.date)
     .setZone('America/New_York')
     .toFormat('yyyy-MM-dd');
   ```

---

### Issue 4: Too Many Images Extracted

**Symptoms:** Logos, icons, tracking pixels included

**Solution:** Update exclusion list

```javascript
// In "Filter Images from Email" node:
const exclusions = [
  'logo',
  'icon',
  'appstore',
  'playstore',
  'timeline',
  'generic',
  // Add your own:
  'tracking',
  'pixel',
  'badge',
  'button',
  'signature',
  'footer',
  'header'
];
```

You can also add size-based filtering:
```javascript
// After downloading, add to "Normalize MIME Type":
const fileSize = item.binary.file.data.length;
if (fileSize < 5000) { // Skip files < 5KB
  return null;
}
```

---

### Issue 5: Rate Limiting

**Symptoms:** 429 errors in logs, intermittent failures

**Solution:** Add rate limiting

1. **Reduce poll frequency:**
   ```
   Poll Times: Every 5 minutes
   ```

2. **Add delay between downloads:**
   
   In "Download Image" node:
   ```
   Settings → Batch → Wait: 1000ms between batches
   ```

3. **Implement exponential backoff:**
   
   Add a "Wait" node after "Download Image":
   ```javascript
   // On error, wait before retry
   const retryCount = $input.item.json.retryCount || 0;
   const delay = Math.pow(2, retryCount) * 1000; // 1s, 2s, 4s, 8s...
   return [{ json: { waitTime: delay } }];
   ```

---

## Maintenance

### Weekly Tasks

- [ ] Check workflow execution history
- [ ] Review Google Drive storage usage
- [ ] Verify Gmail quota (GCP Console)
- [ ] Check for failed executions

### Monthly Tasks

- [ ] Archive old dated folders
- [ ] Review exclusion list effectiveness
- [ ] Update credentials if expired
- [ ] Check n8n version updates

### Quarterly Tasks

- [ ] Review and optimize code nodes
- [ ] Update dependencies
- [ ] Review API quotas and costs
- [ ] Export workflow backup

---

## Monitoring

### Key Metrics to Track

```javascript
// Add to workflow end (after Upload):
const metrics = {
  emailsProcessed: 1,
  imagesExtracted: $('Filter Images from Email').itemMatches.length,
  imagesUploaded: $('Upload to Drive').itemMatches.length,
  successRate: ($('Upload to Drive').itemMatches.length / 
                $('Filter Images from Email').itemMatches.length * 100),
  executionTime: Date.now() - $input.first().json.executionStartTime
};

// Log or send to monitoring system
console.log('Workflow Metrics:', metrics);
```

### Set Up Alerts

1. **In n8n:** Settings → Workflow Settings
2. Enable: **On Workflow Error**
3. Configure: Send email or Slack message
4. Test alert by breaking a node

---

## Security Best Practices

### Credential Management

1. **Never commit credentials to Git:**
   ```bash
   # Add to .gitignore:
   **/credentials.json
   **/oauth-tokens.json
   ```

2. **Rotate OAuth tokens periodically:**
   - Every 90 days
   - After team member leaves
   - If suspicious activity

3. **Use least-privilege scopes:**
   ```
   gmail.readonly (not gmail.modify)
   drive.file (not drive.full)
   ```

### Network Security

1. **Enable HTTPS for n8n:**
   ```bash
   # If using Docker:
   -e N8N_PROTOCOL=https \
   -e N8N_SSL_CERT=/path/to/cert.pem \
   -e N8N_SSL_KEY=/path/to/key.pem
   ```

2. **Restrict IP access:**
   - Use firewall rules
   - VPN for remote access
   - n8n Cloud: use IP allowlists

### Data Protection

1. **Encrypt sensitive fields:**
   ```javascript
   // In code nodes, encrypt before logging:
   const crypto = require('crypto');
   const encrypted = crypto.createHash('sha256')
     .update(sensitiveData)
     .digest('hex');
   ```

2. **Set data retention:**
   - n8n Settings → Executions
   - Delete after: 7 days
   - Save only on error

---

## Environment Variables

For production deployments:

```bash
# .env file for Docker
N8N_BASIC_AUTH_ACTIVE=true
N8N_BASIC_AUTH_USER=admin
N8N_BASIC_AUTH_PASSWORD=secure_password_here

N8N_PROTOCOL=https
N8N_HOST=n8n.yourdomain.com
N8N_PORT=443

# Database (for persistence)
DB_TYPE=postgresdb
DB_POSTGRESDB_HOST=postgres
DB_POSTGRESDB_PORT=5432
DB_POSTGRESDB_DATABASE=n8n
DB_POSTGRESDB_USER=n8n
DB_POSTGRESDB_PASSWORD=n8n_db_password

# Execution
EXECUTIONS_TIMEOUT=300
EXECUTIONS_TIMEOUT_MAX=600
```

---

## Getting Help

### Resources

- **n8n Documentation:** https://docs.n8n.io
- **Community Forum:** https://community.n8n.io


### Providing Debug Info

When requesting help, include:
1. n8n version: `Settings → About`
2. Workflow execution JSON: `Download → Execution Data`
3. Error messages from console
4. Steps to reproduce

---

**Setup Guide Version:** 1.0  
**Last Updated:** April 05, 2026
