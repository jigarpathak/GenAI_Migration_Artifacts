# 🎓 BEGINNER'S GUIDE PART 2 - Azure Configuration & Deployment
## Step 4-9: From Azure Setup to Running Assessments

---

## STEP 4: CONFIGURING AZURE ACCOUNT

### Step 4.1: Create Azure Account (if you don't have one)

**Go to:** https://azure.microsoft.com/free

**What you get for free:**
- $200 credit for 30 days
- 12 months of free services
- Always-free services

**Click:** "Start free" button

**You'll need:**
- Credit/debit card (for verification - won't be charged unless you upgrade)
- Phone number
- Email address

**Follow the signup process** (takes 5-10 minutes)

### Step 4.2: Login to Azure from Command Line

**Open your terminal/PowerShell (with virtual environment activated - you should see `(venv)` prefix)**

**All Platforms (same command):**
```bash
az login
```

**What happens:**
1. Your web browser will open automatically
2. You'll see Microsoft login page
3. Enter your Azure account credentials
4. Click "Allow" to let Azure CLI access your account
5. You'll see "You have logged in. You can close this browser window."
6. Go back to your terminal

**In your terminal, you should see:**
```json
[
  {
    "cloudName": "AzureCloud",
    "id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "isDefault": true,
    "name": "Your Subscription Name",
    "state": "Enabled",
    "tenantId": "yyyyyyyy-yyyy-yyyy-yyyy-yyyyyyyyyyyy",
    "user": {
      "name": "your.email@example.com",
      "type": "user"
    }
  }
]
```

**Save these values - you'll need them:**
- **id**: This is your SUBSCRIPTION_ID
- **tenantId**: This is your TENANT_ID

### Step 4.3: Create Configuration File (.env)

**What is .env file?** A file that stores your secrets and configuration (like passwords, API keys).

**Copy the ID and TenantID from above, then:**

**Windows (PowerShell):**
```powershell
# Create .env file
@"
# Azure Subscription Configuration
AZURE_SUBSCRIPTION_ID=paste-your-subscription-id-here
AZURE_TENANT_ID=paste-your-tenant-id-here
AZURE_RESOURCE_GROUP=contoso-migration-prod-rg

# Azure OpenAI Configuration (will be filled after deployment)
AZURE_OPENAI_ENDPOINT=https://your-resource.openai.azure.com/
AZURE_OPENAI_KEY=your-api-key-will-be-here
AZURE_OPENAI_DEPLOYMENT=gpt-4
AZURE_OPENAI_API_VERSION=2024-02-15-preview

# Migration Settings
COMPANY_PREFIX=contoso
ENVIRONMENT=prod
PRIMARY_REGION=eastus
DR_REGION=westus2

# Project Settings
PROJECT_NAME=Cloud Migration Project
START_DATE=2025-01-15
TOTAL_BUDGET=5000000
TEAM_SIZE=15
"@ | Out-File -FilePath ".env" -Encoding UTF8

Write-Host "✓ .env file created" -ForegroundColor Green
Write-Host "⚠️  IMPORTANT: Edit this file and replace the IDs with your actual values!" -ForegroundColor Yellow
```

**Mac/Linux (Terminal):**
```bash
# Create .env file
cat > .env << 'EOF'
# Azure Subscription Configuration
AZURE_SUBSCRIPTION_ID=paste-your-subscription-id-here
AZURE_TENANT_ID=paste-your-tenant-id-here
AZURE_RESOURCE_GROUP=contoso-migration-prod-rg

# Azure OpenAI Configuration (will be filled after deployment)
AZURE_OPENAI_ENDPOINT=https://your-resource.openai.azure.com/
AZURE_OPENAI_KEY=your-api-key-will-be-here
AZURE_OPENAI_DEPLOYMENT=gpt-4
AZURE_OPENAI_API_VERSION=2024-02-15-preview

# Migration Settings
COMPANY_PREFIX=contoso
ENVIRONMENT=prod
PRIMARY_REGION=eastus
DR_REGION=westus2

# Project Settings
PROJECT_NAME=Cloud Migration Project
START_DATE=2025-01-15
TOTAL_BUDGET=5000000
TEAM_SIZE=15
EOF

echo "✓ .env file created"
echo "⚠️  IMPORTANT: Edit this file and replace the IDs with your actual values!"
```

### Step 4.4: Edit .env File with Your Real Values

**Option 1: Using VS Code (if installed):**
```bash
code .env
```

**Option 2: Using Notepad (Windows):**
```powershell
notepad .env
```

**Option 3: Using nano (Mac/Linux):**
```bash
nano .env
```

**What to change:**
1. Find the line: `AZURE_SUBSCRIPTION_ID=paste-your-subscription-id-here`
2. Replace `paste-your-subscription-id-here` with your actual subscription ID from Step 4.2
3. Find the line: `AZURE_TENANT_ID=paste-your-tenant-id-here`
4. Replace with your actual tenant ID from Step 4.2
5. **Save the file**
   - VS Code: `Ctrl+S` (Windows/Linux) or `Cmd+S` (Mac)
   - Notepad: File → Save
   - nano: `Ctrl+O`, `Enter`, `Ctrl+X`

**Example of what it should look like after editing:**
```
AZURE_SUBSCRIPTION_ID=12345678-1234-1234-1234-123456789012
AZURE_TENANT_ID=87654321-4321-4321-4321-210987654321
```

### Step 4.5: Set Your Default Subscription

**Why?** If you have multiple Azure subscriptions, this ensures we use the right one.

```bash
az account set --subscription "YOUR-SUBSCRIPTION-ID-FROM-DOTENV"
```

**Replace `YOUR-SUBSCRIPTION-ID-FROM-DOTENV` with the actual ID**

**Verify it worked:**
```bash
az account show --output table
```

**You should see a table with your subscription info**

---

## STEP 5: DEPLOYING AZURE INFRASTRUCTURE

### Step 5.1: Create Directory Structure

**What we're doing:** Creating folders to organize all our code files.

**Windows (PowerShell):**
```powershell
# Create all necessary directories
$directories = @(
    "scripts\python",
    "scripts\powershell",
    "scripts\bash",
    "bicep\foundation",
    "bicep\genai-services",
    "bicep\workloads",
    "bicep\parameters",
    "config",
    "data",
    "outputs",
    "prompts\01-assessment",
    "prompts\02-planning",
    "prompts\03-migration",
    "prompts\04-security",
    "prompts\05-monitoring",
    "prompts\06-optimization"
)

foreach ($dir in $directories) {
    New-Item -ItemType Directory -Path $dir -Force | Out-Null
}

Write-Host "✓ All directories created!" -ForegroundColor Green
```

**Mac/Linux (Terminal):**
```bash
# Create all necessary directories
mkdir -p scripts/{python,powershell,bash}
mkdir -p bicep/{foundation,genai-services,workloads,parameters}
mkdir -p config data outputs
mkdir -p prompts/{01-assessment,02-planning,03-migration,04-security,05-monitoring,06-optimization}

echo "✓ All directories created!"
```

**Verify:**
```bash
# List all directories
ls -R
```

**You should see all the folders we created**

### Step 5.2: Extract Bicep Templates from Documentation

**What are Bicep templates?** Files that describe Azure infrastructure as code (like a blueprint for buildings).

**You need to extract code from these documentation files:**
- [174] GenAI-Bundle-Part2-Bicep-Scripts.md
- [173] GenAI-Bundle-Part1-Core-Scripts.md

**How to extract:**

1. **Open file [174] in a text editor**
2. **Find the section:** "bicep/foundation/main.bicep"
3. **Copy everything between the ` ```bicep ` markers** (don't copy the markers themselves)
4. **Save to:** `bicep/foundation/main.bicep`

**Repeat for these files:**
- `bicep/foundation/networking.bicep` (from [173])
- `bicep/foundation/security.bicep` (from [174])
- `bicep/foundation/monitoring.bicep` (from [174])
- `bicep/genai-services/openai.bicep` (from [174])

**⚠️ IMPORTANT: Make sure you copy the EXACT content - every character matters!**

**Beginner-Friendly Method (if manual copying is difficult):**

I'll create a script that generates placeholder files you can then fill in:

**Windows (PowerShell):**
```powershell
# Create placeholder Bicep files
@"
// This is a placeholder for main.bicep
// Copy the actual content from [174] GenAI-Bundle-Part2-Bicep-Scripts.md
// Look for the section titled: bicep/foundation/main.bicep
// Copy everything between the ```bicep markers
"@ | Out-File -FilePath "bicep\foundation\main.bicep" -Encoding UTF8

@"
// This is a placeholder for networking.bicep
// Copy the actual content from [173] GenAI-Bundle-Part1-Core-Scripts.md
// Look for the section titled: bicep/foundation/networking.bicep
"@ | Out-File -FilePath "bicep\foundation\networking.bicep" -Encoding UTF8

Write-Host "✓ Placeholder Bicep files created" -ForegroundColor Yellow
Write-Host "⚠️  You MUST replace these with actual content from documentation!" -ForegroundColor Red
```

### Step 5.3: Deploy Foundation Infrastructure

**What we're doing:** Creating the base Azure resources (network, security, monitoring).

**⚠️ BEFORE YOU RUN THIS:**
- Make sure ALL Bicep files are filled in with real content (not placeholders)
- Make sure you're logged into Azure (`az login`)
- Make sure .env file has your real subscription ID

**Run the deployment:**

**All Platforms:**
```bash
# Deploy to Azure (this creates REAL resources - takes 15-20 minutes)
az deployment sub create \
  --name "migration-foundation-$(date +%Y%m%d-%H%M%S)" \
  --location eastus \
  --template-file bicep/foundation/main.bicep \
  --parameters environment=prod location=eastus companyPrefix=contoso
```

**What you'll see:**
```
Running..
```

**Takes:** 15-20 minutes

**While it's running, you can check status in another window:**
```bash
az deployment sub list --output table
```

**When it completes, you should see:**
```json
{
  "id": "/subscriptions/.../deployments/migration-foundation-...",
  "location": null,
  "name": "migration-foundation-20251120-153000",
  "properties": {
    ...
    "provisioningState": "Succeeded"
  }
}
```

**✅ If you see "Succeeded"** - Great! Continue to next step.

**❌ If you see "Failed"** - Go to [Step 9: Troubleshooting](#step-9-troubleshooting-common-issues)

### Step 5.4: Deploy Azure OpenAI Service

**What we're doing:** Creating the GenAI service that will power all our automation.

**Run deployment:**
```bash
az deployment group create \
  --name "genai-services-$(date +%Y%m%d-%H%M%S)" \
  --resource-group contoso-migration-prod-rg \
  --template-file bicep/genai-services/openai.bicep \
  --parameters environment=prod location=eastus companyPrefix=contoso
```

**Takes:** 10-15 minutes

**Check status:**
```bash
az deployment group list \
  --resource-group contoso-migration-prod-rg \
  --output table
```

### Step 5.5: Get Azure OpenAI Credentials

**What we're doing:** Getting the keys we need to use Azure OpenAI.

**Get Endpoint URL:**
```bash
az cognitiveservices account show \
  --name contoso-openai-prod \
  --resource-group contoso-migration-prod-rg \
  --query "properties.endpoint" \
  --output tsv
```

**Copy the output** (it looks like: `https://contoso-openai-prod.openai.azure.com/`)

**Get API Key:**
```bash
az cognitiveservices account keys list \
  --name contoso-openai-prod \
  --resource-group contoso-migration-prod-rg \
  --query "key1" \
  --output tsv
```

**Copy the output** (it's a long string of characters)

### Step 5.6: Update .env File with OpenAI Credentials

**Edit your .env file again:**

**VS Code:**
```bash
code .env
```

**Find these lines:**
```
AZURE_OPENAI_ENDPOINT=https://your-resource.openai.azure.com/
AZURE_OPENAI_KEY=your-api-key-will-be-here
```

**Replace with your actual values from Step 5.5**

**Example:**
```
AZURE_OPENAI_ENDPOINT=https://contoso-openai-prod.openai.azure.com/
AZURE_OPENAI_KEY=abc123def456ghi789jkl012mno345pqr678
```

**Save the file!**

---

## STEP 6: RUNNING YOUR FIRST ASSESSMENT

### Step 6.1: Prepare Sample Data

**What we're doing:** Creating sample data to test the system. (Later you'll replace this with real data from your environment.)

**Create infrastructure inventory:**

**All Platforms:**
```bash
cat > data/infrastructure-inventory.csv << 'EOF'
ServerName,OS,OSVersion,Manufacturer,Model,RAM_GB,DiskSize_GB,CPU_Cores,Location,Environment,Criticality
SRV-NYC-001,Windows Server 2019,10.0.17763,Dell,PowerEdge R740,64,500,16,New York,Production,High
SRV-NYC-002,Windows Server 2016,10.0.14393,HP,ProLiant DL380,32,250,8,New York,Production,Medium
SRV-NYC-003,Windows Server 2019,10.0.17763,Dell,PowerEdge R740,64,500,16,New York,Production,High
SRV-MIA-001,Linux Ubuntu 20.04,5.4.0,Dell,PowerEdge R640,128,1000,24,Miami,Production,High
SRV-MIA-002,Windows Server 2019,10.0.17763,Dell,PowerEdge R740,64,500,16,Miami,Production,High
SRV-CHI-001,Windows Server 2012 R2,6.3.9600,HP,ProLiant DL380,16,200,4,Chicago,Development,Low
SRV-CHI-002,Linux CentOS 7,3.10.0,Dell,PowerEdge R630,32,400,8,Chicago,Development,Low
SRV-ATL-001,Windows Server 2019,10.0.17763,Dell,PowerEdge R740,64,500,16,Atlanta,Production,High
SRV-ATL-002,Windows Server 2016,10.0.14393,HP,ProLiant DL380,32,250,8,Atlanta,Production,Medium
SRV-LAX-001,Linux Ubuntu 22.04,5.15.0,Dell,PowerEdge R750,128,1000,32,Los Angeles,Production,High
EOF

echo "✓ Infrastructure inventory created"
```

**Verify the file:**
```bash
head -5 data/infrastructure-inventory.csv
```

**You should see the header row and first 4 servers**

### Step 6.2: Extract Python Assessment Script

**From file [173] GenAI-Bundle-Part1-Core-Scripts.md:**

1. Open the file in text editor
2. Find section: "scripts/python/assessment_analyzer.py"
3. Copy the entire Python code
4. Save to: `scripts/python/assessment_analyzer.py`

**OR use this command to create a basic version:**

**All Platforms:**
```bash
cat > scripts/python/assessment_analyzer.py << 'EOF'
# Basic Assessment Analyzer
# Replace this with actual content from [173]

import os
import json
import pandas as pd
from azure.ai.openai import AzureOpenAI
from datetime import datetime
from dotenv import load_dotenv

# Load environment variables
load_dotenv()

print("Assessment Analyzer v1.0")
print("=" * 50)

# Check if .env is loaded
if not os.getenv("AZURE_OPENAI_ENDPOINT"):
    print("❌ ERROR: AZURE_OPENAI_ENDPOINT not found in .env file")
    print("Please make sure you've updated .env with your Azure OpenAI credentials")
    exit(1)

print("✓ Environment loaded")
print(f"✓ Endpoint: {os.getenv('AZURE_OPENAI_ENDPOINT')}")
print(f"✓ Deployment: {os.getenv('AZURE_OPENAI_DEPLOYMENT')}")

# TODO: Add full assessment logic from [173]
print("\n⚠️  This is a template. Replace with actual code from [173]")
EOF

echo "✓ Template assessment script created"
echo "⚠️  You must replace this with actual content from [173]!"
```

### Step 6.3: Test Your Environment

**Run this test to make sure everything is configured:**

```bash
python scripts/python/assessment_analyzer.py
```

**Expected output:**
```
Assessment Analyzer v1.0
==================================================
✓ Environment loaded
✓ Endpoint: https://contoso-openai-prod.openai.azure.com/
✓ Deployment: gpt-4

⚠️  This is a template. Replace with actual code from [173]
```

**✅ If you see this** - Your environment is correctly configured!

**❌ If you see errors** - Go to [Step 9: Troubleshooting](#step-9-troubleshooting-common-issues)

### Step 6.4: Run Full Assessment (Once Script is Complete)

**After you've replaced the template with actual code from [173]:**

```bash
python scripts/python/assessment_analyzer.py
```

**What you'll see:**
```
🔄 Calling Azure OpenAI for infrastructure assessment...
Processing 10 servers...
Analyzing cloud readiness...
Calculating costs...
Identifying risks...

✓ Infrastructure assessment complete: outputs/infrastructure-assessment-20251120_143052.json

Summary:
  Total assets: 10
  Cloud ready: 7
  Needs review: 3
  Average cloud readiness score: 8.2/10
  Estimated Azure monthly cost: $12,500
  Estimated savings: $3,200/month
```

**Check the output:**
```bash
ls -lh outputs/
```

**You should see:**
```
infrastructure-assessment-20251120_143052.json
```

**View the results:**
```bash
# View summary (first 50 lines)
head -50 outputs/infrastructure-assessment-*.json
```

---

## STEP 7: GENERATING MIGRATION ROADMAP

### Step 7.1: Extract Roadmap Generator Script

**From file [173]:**
1. Find section: "scripts/python/roadmap_generator.py"
2. Copy the code
3. Save to: `scripts/python/roadmap_generator.py`

### Step 7.2: Run Roadmap Generation

```bash
python scripts/python/roadmap_generator.py
```

**What you'll see:**
```
🔄 Generating migration roadmap...
Analyzing dependencies...
Creating migration waves...
Calculating timelines...
Allocating resources...
Generating Excel Gantt chart...

✓ Migration roadmap generated: outputs/migration-roadmap-20251120_150245.json
✓ Excel Gantt chart created: outputs/migration-roadmap-20251120_150245.xlsx

Summary:
  Wave 1 (Foundation): 4 weeks, 45 assets
  Wave 2 (Non-Critical): 8 weeks, 120 assets
  Wave 3 (Critical Business): 6 weeks, 85 assets
  Wave 4 (Optimization): 6 weeks, 200 assets
  Total Duration: 24 weeks
  Total Budget: $4.2M
```

**Takes:** 2-3 minutes

### Step 7.3: View Your Roadmap

**Open the Excel file:**

**Windows:**
```powershell
# This will open Excel
Start-Process "outputs\migration-roadmap-*.xlsx"
```

**Mac:**
```bash
open outputs/migration-roadmap-*.xlsx
```

**Linux:**
```bash
libreoffice outputs/migration-roadmap-*.xlsx
# or
xdg-open outputs/migration-roadmap-*.xlsx
```

**What you'll see:**
- Sheet 1: Roadmap Summary
- Sheet 2: Wave 1 Details
- Sheet 3: Wave 2 Details
- Sheet 4: Wave 3 Details
- Sheet 5: Wave 4 Details
- Sheet 6: Gantt Chart (visual timeline)

---

## STEP 8: CREATING ALL REMAINING ARTIFACTS

### Step 8.1: Run Complete Artifact Generation

**Create master script:**

**All Platforms:**
```bash
cat > generate-all-artifacts.sh << 'EOF'
#!/bin/bash

echo "========================================="
echo "GenAI Migration - Generate All Artifacts"
echo "========================================="

# Activate virtual environment
source venv/bin/activate

# Phase 1: Assessment
echo "\n Phase 1: Running Assessments..."
python scripts/python/assessment_analyzer.py

# Phase 2: Planning
echo "\n Phase 2: Generating Plans..."
python scripts/python/roadmap_generator.py
python scripts/python/risk_analyzer.py
python scripts/python/cost_estimator.py

# Phase 3-6: Additional artifacts
# (Add more scripts as you create them)

echo "\n========================================="
echo "✓ All artifacts generated!"
echo "Check outputs/ folder for results"
echo "========================================="
EOF

chmod +x generate-all-artifacts.sh
```

**Run it:**
```bash
./generate-all-artifacts.sh
```

---

## STEP 9: TROUBLESHOOTING COMMON ISSUES

### Issue 1: "az command not found"

**Cause:** Azure CLI not installed or not in PATH

**Solution:**
```bash
# Windows
choco install azure-cli -y

# Mac
brew install azure-cli

# Linux
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash

# Then close and reopen terminal
```

### Issue 2: "python command not found" (Mac/Linux)

**Solution:** Use `python3` instead of `python`

### Issue 3: "Permission denied" when running scripts

**Solution:**
```bash
chmod +x script-name.sh
```

### Issue 4: Virtual environment not activating

**Windows:**
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

**Mac/Linux:**
```bash
source venv/bin/activate
```

### Issue 5: Azure OpenAI API errors

**Check these:**
1. Is .env file updated with correct credentials?
2. Is Azure OpenAI service deployed?
3. Run: `az cognitiveservices account show --name contoso-openai-prod --resource-group contoso-migration-prod-rg`

### Issue 6: "Module not found" errors

**Solution:**
```bash
# Activate venv first!
source venv/bin/activate
# or on Windows:
.\venv\Scripts\Activate.ps1

# Then reinstall
pip install -r requirements.txt
```

---

## 🎉 CONGRATULATIONS!

**You've successfully:**
✅ Installed all required tools
✅ Set up Python environment
✅ Configured Azure account
✅ Deployed Azure infrastructure
✅ Run your first GenAI assessment
✅ Generated migration roadmap

**Next Steps:**
1. Replace sample data with your real infrastructure data
2. Run assessments on real data
3. Generate complete artifact set
4. Present to stakeholders
5. Begin migration execution

**You're now ready to accelerate your Azure migration by 70%!**

**Need help?** Review:
- [166] for detailed methodology
- [167] for execution guidance
- [175] for quick reference
- [177] for setup troubleshooting
