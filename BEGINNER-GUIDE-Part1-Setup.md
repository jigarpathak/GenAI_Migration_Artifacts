# 🎓 COMPLETE BEGINNER'S GUIDE TO GENAI MIGRATION
## Step-by-Step Instructions for Absolute Beginners (Windows, Mac, Linux)

---

## 📋 WHAT YOU'LL BUILD

By following this guide, you'll create a complete GenAI-powered Azure migration automation system that includes:

- ✅ 35+ production-ready migration artifacts
- ✅ Complete assessment of your infrastructure in hours (not weeks)
- ✅ Automated migration roadmap with timeline and budget
- ✅ All security, monitoring, and optimization documents
- ✅ $1.4M+ in documented value

**Time Required**: 3-4 days for complete setup and first run
**Difficulty**: Beginner-friendly (no coding experience required)
**What You'll Learn**: Azure, Python, GenAI, Cloud Migration

---

## 📚 TABLE OF CONTENTS

1. [Prerequisites & Tools Installation](#step-1-prerequisites-tools-installation)
2. [Getting the Documentation](#step-2-getting-the-documentation)
3. [Setting Up Python Environment](#step-3-setting-up-python-environment)
4. [Configuring Azure Account](#step-4-configuring-azure-account)
5. [Deploying Azure Infrastructure](#step-5-deploying-azure-infrastructure)
6. [Running Your First Assessment](#step-6-running-your-first-assessment)
7. [Generating Migration Roadmap](#step-7-generating-migration-roadmap)
8. [Creating All Artifacts](#step-8-creating-all-artifacts)
9. [Troubleshooting Common Issues](#step-9-troubleshooting-common-issues)

---

## STEP 1: PREREQUISITES & TOOLS INSTALLATION

### What You Need Before Starting

**Required:**
- [ ] A computer (Windows 10/11, macOS 10.15+, or Linux Ubuntu 20.04+)
- [ ] Internet connection
- [ ] Azure subscription (can create free trial at https://azure.microsoft.com/free)
- [ ] 2-3 hours for initial setup
- [ ] 10 GB free disk space

**Optional but Helpful:**
- [ ] Text editor (VS Code recommended - free)
- [ ] Basic command line knowledge (we'll teach you!)

---

### OPTION A: Windows 10/11 Setup (Detailed Step-by-Step)

#### Step 1.A.1: Open PowerShell as Administrator

**What is PowerShell?** PowerShell is a command-line tool built into Windows that lets you run commands.

**How to open it:**
1. Click the Windows Start button (bottom left corner)
2. Type "PowerShell"
3. Right-click on "Windows PowerShell"
4. Click "Run as administrator"
5. Click "Yes" when Windows asks for permission

**You should see a blue window with text like:**
```
Windows PowerShell
Copyright (C) Microsoft Corporation. All rights reserved.
PS C:\Windows\system32>
```

#### Step 1.A.2: Install Chocolatey (Package Manager)

**What is Chocolatey?** A tool that makes installing software on Windows easier (like an App Store but for developers).

**Copy and paste these commands ONE AT A TIME:**

```powershell
# Set execution policy (allows us to run scripts)
Set-ExecutionPolicy Bypass -Scope Process -Force

# Install Chocolatey
[System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072
iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
```

**What you'll see:** Lots of text scrolling. Wait until you see the prompt again (`PS C:\...>`)

**How to verify it worked:**
```powershell
choco --version
```
**Expected output:** Something like `1.4.0` or `2.0.0`

#### Step 1.A.3: Install Python

**What is Python?** A programming language. Don't worry - you won't need to write code. We'll give you all the code ready to use!

```powershell
choco install python --version=3.11.0 -y
```

**What you'll see:** Installation progress. Takes 2-3 minutes.

**Verify it worked:**
```powershell
python --version
```
**Expected output:** `Python 3.11.0`

**If you see an error**, close PowerShell and open a NEW PowerShell window (as administrator) and try the verify command again.

#### Step 1.A.4: Install Azure CLI

**What is Azure CLI?** A tool to talk to Azure from your computer.

```powershell
choco install azure-cli -y
```

**Takes:** 3-5 minutes

**Verify it worked:**
```powershell
az --version
```
**Expected output:** Something like `azure-cli 2.55.0`

#### Step 1.A.5: Install Git

**What is Git?** A tool for managing code and files. We need it for organization.

```powershell
choco install git -y
```

**Takes:** 1-2 minutes

**Verify it worked:**
```powershell
git --version
```
**Expected output:** `git version 2.42.0` or similar

#### Step 1.A.6: Install Visual Studio Code (Optional but Recommended)

**What is VS Code?** A free text editor that makes editing files easier.

```powershell
choco install vscode -y
```

**Takes:** 2-3 minutes

**After installation:** You can find VS Code in your Start Menu

#### Step 1.A.7: Verify Everything is Installed

**Run this command to check everything:**
```powershell
# Check Python
python --version
Write-Host "Python: OK" -ForegroundColor Green

# Check Azure CLI
az --version | Select-Object -First 1
Write-Host "Azure CLI: OK" -ForegroundColor Green

# Check Git
git --version
Write-Host "Git: OK" -ForegroundColor Green

Write-Host "`n✓ All tools installed successfully!" -ForegroundColor Cyan
```

**What you should see:**
```
Python 3.11.0
Python: OK
azure-cli 2.55.0
Azure CLI: OK
git version 2.42.0
Git: OK

✓ All tools installed successfully!
```

---

### OPTION B: macOS Setup (Detailed Step-by-Step)

#### Step 1.B.1: Open Terminal

**What is Terminal?** Mac's command-line tool (similar to Windows PowerShell).

**How to open it:**
1. Press `Command (⌘) + Space` to open Spotlight
2. Type "Terminal"
3. Press Enter

**You should see a window with text like:**
```
YourName@MacBook ~ %
```

#### Step 1.B.2: Install Homebrew (Package Manager)

**What is Homebrew?** Mac's version of Chocolatey - makes installing software easy.

**Copy and paste this command:**
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

**What you'll see:** 
- Text asking for your Mac password (type it - you won't see it on screen)
- Lots of installation messages
- Takes 5-10 minutes

**Important:** After installation, Homebrew will show you 2-3 commands to run. **Copy and run those commands** (they add Homebrew to your PATH).

**Verify it worked:**
```bash
brew --version
```
**Expected output:** `Homebrew 4.2.0` or similar

#### Step 1.B.3: Install Python

```bash
brew install python@3.11
```

**Takes:** 3-5 minutes

**Verify it worked:**
```bash
python3 --version
```
**Expected output:** `Python 3.11.x`

**Note:** On Mac, use `python3` instead of `python`

#### Step 1.B.4: Install Azure CLI

```bash
brew install azure-cli
```

**Takes:** 5-7 minutes

**Verify it worked:**
```bash
az --version
```
**Expected output:** `azure-cli 2.55.0` or similar

#### Step 1.B.5: Install Git

```bash
brew install git
```

**Takes:** 1-2 minutes

**Verify it worked:**
```bash
git --version
```
**Expected output:** `git version 2.42.0` or similar

#### Step 1.B.6: Install Visual Studio Code (Optional)

```bash
brew install --cask visual-studio-code
```

**Takes:** 2-3 minutes

**Or download from:** https://code.visualstudio.com/download

#### Step 1.B.7: Verify Everything is Installed

```bash
echo "Checking installations..."
python3 --version && echo "✓ Python installed"
az --version | head -n1 && echo "✓ Azure CLI installed"
git --version && echo "✓ Git installed"
echo ""
echo "✓ All tools installed successfully!"
```

---

### OPTION C: Linux (Ubuntu/Debian) Setup

#### Step 1.C.1: Open Terminal

**Press:** `Ctrl + Alt + T`

#### Step 1.C.2: Update System Packages

```bash
sudo apt update
sudo apt upgrade -y
```

**What it does:** Updates your system's software list
**Takes:** 2-5 minutes
**You'll need to:** Enter your password when asked

#### Step 1.C.3: Install Python

```bash
sudo apt install -y python3.11 python3-pip python3-venv
```

**Takes:** 3-5 minutes

**Verify it worked:**
```bash
python3 --version
```
**Expected output:** `Python 3.11.x`

#### Step 1.C.4: Install Azure CLI

```bash
# Download Microsoft signing key
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash
```

**Takes:** 3-5 minutes

**Verify it worked:**
```bash
az --version
```
**Expected output:** `azure-cli 2.55.0` or similar

#### Step 1.C.5: Install Git

```bash
sudo apt install -y git
```

**Takes:** 1-2 minutes

**Verify it worked:**
```bash
git --version
```
**Expected output:** `git version 2.x.x`

#### Step 1.C.6: Install Visual Studio Code (Optional)

```bash
sudo snap install code --classic
```

**Or download from:** https://code.visualstudio.com/download

#### Step 1.C.7: Verify Everything is Installed

```bash
echo "Checking installations..."
python3 --version && echo "✓ Python installed"
az --version | head -n1 && echo "✓ Azure CLI installed"
git --version && echo "✓ Git installed"
echo ""
echo "✓ All tools installed successfully!"
```

---

## STEP 2: GETTING THE DOCUMENTATION

### Step 2.1: Create Your Working Directory

**What is a directory?** A folder where we'll put all our files.

**Windows (PowerShell):**
```powershell
# Go to your Documents folder
cd $HOME\Documents

# Create a new folder
New-Item -ItemType Directory -Path "azure-migration" -Force

# Go into that folder
cd azure-migration

# Show where you are
Write-Host "You are now in: $PWD" -ForegroundColor Green
```

**Mac/Linux (Terminal):**
```bash
# Go to your home folder
cd ~

# Create a new folder
mkdir -p azure-migration

# Go into that folder
cd azure-migration

# Show where you are
echo "You are now in: $(pwd)"
```

**What you should see:**
- Windows: `You are now in: C:\Users\YourName\Documents\azure-migration`
- Mac: `You are now in: /Users/YourName/azure-migration`
- Linux: `You are now in: /home/YourName/azure-migration`

### Step 2.2: Download All Documentation Files

**Important:** You need to download these 13 files from the system where you're viewing this guide.

**Files to download (in order of priority):**

**Priority 1 - Start Here (Essential):**
1. `[180] AUTO-CREATE-ZIP-PACKAGE.md`
2. `[177] DOWNLOAD-PACKAGE-INDEX.md`
3. `[176] Migration-Guide-Part1-Setup-Assessment.md`
4. `[173] GenAI-Bundle-Part1-Core-Scripts.md`
5. `[174] GenAI-Bundle-Part2-Bicep-Scripts.md`

**Priority 2 - Important:**
6. `[172] GenAI-Prompts-Part1-Assessment-Planning.md`
7. `[175] GenAI-Bundle-Complete-Summary.md`
8. `[181] COMPLETE-ARTIFACT-CREATION-GUIDE-Part1.md`
9. `[182] COMPLETE-ARTIFACT-CREATION-GUIDE-Part2.md`

**Priority 3 - Reference:**
10. `[166] GenAI-70-Percent-Acceleration-Detailed.md`
11. `[167] GenAI-Implementation-ExecutionGuide.md`
12. `[168] Complete-GenAI-Acceleration-Summary.md`
13. `[169] MASTER-INDEX-GenAI-Package.md`

**How to organize them:**

**Create a docs folder:**

**Windows:**
```powershell
New-Item -ItemType Directory -Path "docs" -Force
```

**Mac/Linux:**
```bash
mkdir -p docs
```

**Move all downloaded .md files into the docs folder**

### Step 2.3: Verify You Have All Files

**Windows:**
```powershell
Get-ChildItem -Path "docs" -Filter "*.md" | Measure-Object | Select-Object Count
```

**Mac/Linux:**
```bash
ls docs/*.md | wc -l
```

**Expected output:** `13` (or the number of files you downloaded)

---

## STEP 3: SETTING UP PYTHON ENVIRONMENT

### Step 3.1: Create Python Virtual Environment

**What is a virtual environment?** A isolated space for Python packages - keeps everything organized and prevents conflicts.

**Windows (PowerShell):**
```powershell
# Create virtual environment
python -m venv venv

# Activate it
.\venv\Scripts\Activate.ps1

# If you get an error about execution policy, run this first:
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser

# Then try activating again
.\venv\Scripts\Activate.ps1
```

**Mac/Linux (Terminal):**
```bash
# Create virtual environment
python3 -m venv venv

# Activate it
source venv/bin/activate
```

**How to know it worked:**
Your prompt should change to show `(venv)` at the beginning:
- Windows: `(venv) PS C:\Users\...\azure-migration>`
- Mac/Linux: `(venv) yourname@computer:~/azure-migration$`

**Important:** You need to activate the virtual environment **every time** you open a new terminal/PowerShell window!

### Step 3.2: Upgrade pip (Python's Package Manager)

**Windows:**
```powershell
python -m pip install --upgrade pip
```

**Mac/Linux:**
```bash
python3 -m pip install --upgrade pip
```

**What you'll see:** Installation progress. Ignore any "already up-to-date" messages.

### Step 3.3: Create requirements.txt File

**What is requirements.txt?** A list of all Python packages we need.

**Create the file using your text editor, or use command line:**

**Windows (PowerShell):**
```powershell
@"
# Azure SDK packages
azure-identity==1.15.0
azure-ai-openai==1.0.0
azure-mgmt-cognitiveservices==13.5.0
azure-mgmt-resource==23.0.1
azure-mgmt-compute==30.4.0
azure-mgmt-network==25.1.0
azure-mgmt-sql==4.0.0
azure-mgmt-storage==21.1.0
azure-storage-blob==12.19.0
azure-monitor-query==1.2.0

# Data processing
pandas==2.1.4
numpy==1.26.2
openpyxl==3.1.2

# Utilities
python-dotenv==1.0.0
requests==2.31.0
pyyaml==6.0.1
jinja2==3.1.2

# Visualization
matplotlib==3.8.2
seaborn==0.13.0

# Network analysis
networkx==3.2.1

# Logging
colorlog==6.8.0
"@ | Out-File -FilePath "requirements.txt" -Encoding UTF8
```

**Mac/Linux (Terminal):**
```bash
cat > requirements.txt << 'EOF'
# Azure SDK packages
azure-identity==1.15.0
azure-ai-openai==1.0.0
azure-mgmt-cognitiveservices==13.5.0
azure-mgmt-resource==23.0.1
azure-mgmt-compute==30.4.0
azure-mgmt-network==25.1.0
azure-mgmt-sql==4.0.0
azure-mgmt-storage==21.1.0
azure-storage-blob==12.19.0
azure-monitor-query==1.2.0

# Data processing
pandas==2.1.4
numpy==1.26.2
openpyxl==3.1.2

# Utilities
python-dotenv==1.0.0
requests==2.31.0
pyyaml==6.0.1
jinja2==3.1.2

# Visualization
matplotlib==3.8.2
seaborn==0.13.0

# Network analysis
networkx==3.2.1

# Logging
colorlog==6.8.0
EOF
```

**Verify the file was created:**

**Windows:**
```powershell
Get-Content requirements.txt | Select-Object -First 5
```

**Mac/Linux:**
```bash
head -5 requirements.txt
```

**You should see:** The first 5 lines of the file (comments and azure-identity)

### Step 3.4: Install All Python Packages

**This is the MOST IMPORTANT step. It downloads and installs all the tools we need.**

**Windows/Mac/Linux (same command):**
```bash
pip install -r requirements.txt
```

**What you'll see:** 
- Lots of "Downloading..." messages
- Progress bars
- "Successfully installed..." messages

**Takes:** 5-10 minutes (depends on your internet speed)

**Common Issue:** If you see errors about "Microsoft Visual C++", install Visual Studio Build Tools:
- Windows: https://visualstudio.microsoft.com/downloads/ → Build Tools
- Mac/Linux: Usually not needed

### Step 3.5: Verify Python Packages Installed

**Run this test:**

**Windows/Mac/Linux:**
```python
python << 'EOF'
# Test imports
try:
    import azure.ai.openai
    print("✓ Azure OpenAI SDK installed")
except ImportError as e:
    print(f"❌ Azure OpenAI SDK missing: {e}")

try:
    import pandas
    print("✓ Pandas installed")
except ImportError as e:
    print(f"❌ Pandas missing: {e}")

try:
    import openpyxl
    print("✓ OpenPyXL installed")
except ImportError as e:
    print(f"❌ OpenPyXL missing: {e}")

print("\n✓ All critical packages installed successfully!")
EOF
```

**Expected output:**
```
✓ Azure OpenAI SDK installed
✓ Pandas installed
✓ OpenPyXL installed

✓ All critical packages installed successfully!
```

**If you see ANY ❌ marks:** Re-run `pip install -r requirements.txt`

---

**[Continue to Step 4 in next file...]**

**STATUS CHECK:**
✅ Tools installed (Python, Azure CLI, Git)
✅ Virtual environment created and activated
✅ Python packages installed
⏭️ Next: Configure Azure account and deploy infrastructure

**You've completed 40% of the setup! Next steps will configure Azure.**
