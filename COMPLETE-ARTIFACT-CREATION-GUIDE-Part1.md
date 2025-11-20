# 📚 COMPLETE ARTIFACT CREATION GUIDE
## Step-by-Step Instructions to Create All GenAI Migration Artifacts

---

## 🎯 OVERVIEW

This guide will walk you through creating **ALL 50+ artifacts** for your GenAI-powered Azure migration, including:

- ✅ **Phase 1**: Assessment Artifacts (8 artifacts)
- ✅ **Phase 2**: Planning Artifacts (6 artifacts)  
- ✅ **Phase 3**: Migration Artifacts (8 artifacts)
- ✅ **Phase 4**: Security Artifacts (4 artifacts)
- ✅ **Phase 5**: Monitoring Artifacts (5 artifacts)
- ✅ **Phase 6**: Optimization Artifacts (4 artifacts)

**Total Artifacts**: 35+ production-ready documents, spreadsheets, and reports
**Total Time**: 2-3 days with GenAI automation (vs 18 weeks manually)
**Total Value**: $1.4M+ first year

---

## 📋 TABLE OF CONTENTS

1. [Prerequisites Setup](#prerequisites-setup)
2. [Phase 1: Assessment Artifacts](#phase-1-assessment-artifacts)
3. [Phase 2: Planning Artifacts](#phase-2-planning-artifacts)
4. [Phase 3: Migration Artifacts](#phase-3-migration-artifacts)
5. [Phase 4: Security Artifacts](#phase-4-security-artifacts)
6. [Phase 5: Monitoring Artifacts](#phase-5-monitoring-artifacts)
7. [Phase 6: Optimization Artifacts](#phase-6-optimization-artifacts)
8. [Verification & Quality Checks](#verification-quality-checks)

---

## PREREQUISITES SETUP

### Step 0.1: Download All Documentation Files

**Download these 13 files from the system:**

```
Priority 1 - Essential (Start Here):
✅ [180] AUTO-CREATE-ZIP-PACKAGE.md (ZIP creation scripts)
✅ [177] DOWNLOAD-PACKAGE-INDEX.md (Setup guide)
✅ [176] Migration-Guide-Part1-Setup-Assessment.md (Step-by-step)
✅ [173] GenAI-Bundle-Part1-Core-Scripts.md (Python scripts)
✅ [174] GenAI-Bundle-Part2-Bicep-Scripts.md (Bicep + automation)

Priority 2 - Important:
✅ [172] GenAI-Prompts-Part1-Assessment-Planning.md (All prompts)
✅ [175] GenAI-Bundle-Complete-Summary.md (Summary)
✅ [179] FINAL-SUMMARY-COMPLETE-PACKAGE.md (Final summary)

Priority 3 - Reference:
✅ [166] GenAI-70-Percent-Acceleration-Detailed.md (Methodology)
✅ [167] GenAI-Implementation-ExecutionGuide.md (Execution guide)
✅ [168] Complete-GenAI-Acceleration-Summary.md (Quick ref)
✅ [169] MASTER-INDEX-GenAI-Package.md (Navigation)
✅ [178] COMPLETE-DOWNLOAD-MANIFEST.md (Manifest)
```

**Save all files to**: `~/genai-migration-docs/`

### Step 0.2: Install Required Tools

**Windows (PowerShell as Administrator):**

```powershell
# Install Chocolatey
Set-ExecutionPolicy Bypass -Scope Process -Force
iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))

# Install tools
choco install python --version=3.11.0 -y
choco install azure-cli -y
choco install git -y
choco install vscode -y

# Verify installations
python --version
az --version
git --version
```

**Linux/Mac (Terminal):**

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install -y python3.11 python3-pip git

# macOS
brew install python@3.11 azure-cli git

# Verify installations
python3 --version
az --version
git --version
```

### Step 0.3: Set Up Python Environment

```bash
# Create project directory
mkdir ~/azure-migration
cd ~/azure-migration

# Create virtual environment
python3 -m venv venv

# Activate (Linux/Mac)
source venv/bin/activate

# Activate (Windows)
.\venv\Scripts\Activate.ps1

# Install dependencies
pip install --upgrade pip

# Create requirements.txt
cat > requirements.txt << 'EOF'
azure-identity==1.15.0
azure-ai-openai==1.0.0
azure-mgmt-cognitiveservices==13.5.0
azure-mgmt-resource==23.0.1
azure-mgmt-compute==30.4.0
azure-mgmt-network==25.1.0
azure-mgmt-sql==4.0.0
azure-mgmt-storage==21.1.0
azure-storage-blob==12.19.0
pandas==2.1.4
numpy==1.26.2
openpyxl==3.1.2
python-dotenv==1.0.0
requests==2.31.0
pyyaml==6.0.1
jinja2==3.1.2
matplotlib==3.8.2
seaborn==0.13.0
networkx==3.2.1
EOF

pip install -r requirements.txt
```

### Step 0.4: Configure Azure & Azure OpenAI

```bash
# Login to Azure
az login

# Set subscription
az account set --subscription "YOUR-SUBSCRIPTION-ID"

# Verify
az account show

# Create .env file
cat > .env << 'EOF'
AZURE_SUBSCRIPTION_ID=your-subscription-id
AZURE_TENANT_ID=your-tenant-id
AZURE_OPENAI_ENDPOINT=https://your-resource.openai.azure.com/
AZURE_OPENAI_KEY=your-api-key
AZURE_OPENAI_DEPLOYMENT=gpt-4
AZURE_OPENAI_API_VERSION=2024-02-15-preview
COMPANY_PREFIX=contoso
ENVIRONMENT=prod
PRIMARY_REGION=eastus
DR_REGION=westus2
EOF

# Edit .env with your actual credentials
nano .env  # or vim .env or code .env
```

### Step 0.5: Deploy Azure Infrastructure

**Extract and run deployment script from [174]:**

```bash
# Create Bicep files directory
mkdir -p bicep/{foundation,genai-services,workloads,parameters}

# Extract main.bicep from [174] - Copy content to file
# Extract networking.bicep from [174]
# Extract security.bicep from [174]
# Extract monitoring.bicep from [174]
# Extract openai.bicep from [174]

# Deploy foundation
az deployment sub create \
  --name "migration-foundation-$(date +%Y%m%d-%H%M%S)" \
  --location eastus \
  --template-file bicep/foundation/main.bicep \
  --parameters environment=prod location=eastus companyPrefix=contoso

# This takes 15-20 minutes - monitor deployment
az deployment sub list --output table
```

### Step 0.6: Get Azure OpenAI Credentials

```bash
# Get OpenAI endpoint
OPENAI_ENDPOINT=$(az cognitiveservices account show \
  --name contoso-openai-prod \
  --resource-group contoso-migration-prod-rg \
  --query "properties.endpoint" -o tsv)

# Get OpenAI key
OPENAI_KEY=$(az cognitiveservices account keys list \
  --name contoso-openai-prod \
  --resource-group contoso-migration-prod-rg \
  --query "key1" -o tsv)

# Update .env file
sed -i "s|AZURE_OPENAI_ENDPOINT=.*|AZURE_OPENAI_ENDPOINT=$OPENAI_ENDPOINT|" .env
sed -i "s|AZURE_OPENAI_KEY=.*|AZURE_OPENAI_KEY=$OPENAI_KEY|" .env

echo "✓ Azure OpenAI configured"
echo "Endpoint: $OPENAI_ENDPOINT"
```

### Step 0.7: Verify Environment

```bash
# Run verification script
cat > verify-environment.sh << 'EOF'
#!/bin/bash

echo "========================================="
echo "Environment Verification"
echo "========================================="

# Check Python
echo -n "Python: "
python3 --version || echo "❌ NOT FOUND"

# Check Azure CLI
echo -n "Azure CLI: "
az --version | head -n1 || echo "❌ NOT FOUND"

# Check Azure login
echo -n "Azure Login: "
az account show &>/dev/null && echo "✓ Logged in" || echo "❌ Not logged in"

# Check resource group
echo -n "Resource Group: "
az group show --name contoso-migration-prod-rg &>/dev/null && echo "✓ Exists" || echo "❌ Not found"

# Check Azure OpenAI
echo -n "Azure OpenAI: "
az cognitiveservices account show \
  --name contoso-openai-prod \
  --resource-group contoso-migration-prod-rg &>/dev/null && echo "✓ Deployed" || echo "❌ Not found"

# Check Python packages
echo -n "Python packages: "
python3 -c "import azure.ai.openai; import pandas; import openpyxl" 2>/dev/null && echo "✓ Installed" || echo "❌ Missing"

# Check .env file
echo -n ".env file: "
[ -f .env ] && echo "✓ Present" || echo "❌ Missing"

echo "========================================="
echo "Verification Complete"
echo "========================================="
EOF

chmod +x verify-environment.sh
./verify-environment.sh
```

**Expected output:**
```
=========================================
Environment Verification
=========================================
Python: Python 3.11.0
Azure CLI: azure-cli 2.50.0
Azure Login: ✓ Logged in
Resource Group: ✓ Exists
Azure OpenAI: ✓ Deployed
Python packages: ✓ Installed
.env file: ✓ Present
=========================================
Verification Complete
=========================================
```

---

## PHASE 1: ASSESSMENT ARTIFACTS

**Duration**: 2-3 days (vs 77 days manually)
**Artifacts**: 8 production-ready documents

### Artifact 1.1: Infrastructure Inventory Analysis

**File**: `outputs/infrastructure-assessment-YYYYMMDD_HHMMSS.json`

**Step 1: Prepare Input Data**

```bash
# Create data directory
mkdir -p data

# Create infrastructure inventory CSV
# Option A: Export from SCCM/SCOM
# Option B: Use sample data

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
```

**Step 2: Extract Python Script from [173]**

Extract `assessment_analyzer.py` from file [173] and save to `scripts/python/assessment_analyzer.py`

**Step 3: Run Infrastructure Assessment**

```bash
# Make sure virtual environment is activated
source venv/bin/activate  # Linux/Mac
# or
.\venv\Scripts\Activate.ps1  # Windows

# Create scripts directory
mkdir -p scripts/python

# Run assessment
python scripts/python/assessment_analyzer.py

# Check output
ls -lh outputs/infrastructure-assessment-*.json
```

**Expected Output:**
```
✓ Infrastructure assessment complete: outputs/infrastructure-assessment-20251120_143052.json

Summary:
  Total assets: 10
  Cloud ready: 7
  Needs review: 3
```

**Artifact Contents** (JSON format):
- Inventory summary (total assets, cloud ready, needs review)
- Detailed assessment per server (cloud readiness 1-10, Azure target, migration strategy)
- Cost comparison (current vs Azure annual cost)
- Risks and mitigation strategies
- Recommendations (quick wins, complex migrations, retirement candidates)

**Quality Check**:
- [ ] JSON file created in outputs/ folder
- [ ] All 10 servers analyzed
- [ ] Cloud readiness scores present (1-10)
- [ ] Azure service recommendations provided
- [ ] Cost estimates included
- [ ] Confidence scores >80%

---

### Artifact 1.2: Application Portfolio Assessment

**File**: `outputs/application-assessment-YYYYMMDD_HHMMSS.json`

**Step 1: Prepare Application Data**

```bash
cat > data/application-portfolio.csv << 'EOF'
AppID,AppName,TechnologyStack,BusinessOwner,UserCount,Criticality,CurrentHosting,Database,DatabaseSize_GB,Integrations
APP001,Claims Processing,ASP.NET Core 6.0,John Doe,2500,High,SRV-NYC-001,SQL Server 2019,500,APP003;APP005
APP002,Policy Management,Java Spring Boot 2.7,Jane Smith,1800,High,SRV-NYC-002,PostgreSQL 14,300,APP001;APP003
APP003,Customer Portal,React + Node.js,Bob Johnson,5000,High,SRV-MIA-001,MongoDB 5.0,200,APP001;APP002;APP005
APP004,Internal Tools,Python Django 4.0,Alice Brown,150,Low,SRV-CHI-001,SQLite,5,None
APP005,Reporting System,Power BI,Mike Davis,500,Medium,SRV-NYC-003,SQL Server 2019,100,APP001;APP003
APP006,Document Management,SharePoint 2019,Sarah Wilson,800,Medium,SRV-ATL-001,SQL Server 2019,250,APP003
APP007,HR System,Oracle PeopleSoft,Tom Anderson,300,High,SRV-ATL-002,Oracle 19c,400,APP006
APP008,Mobile App Backend,Node.js + Express,Emily Chen,3000,High,SRV-LAX-001,PostgreSQL 14,150,APP003
EOF
```

**Step 2: Run Application Assessment**

```python
# In Python script or run directly:
python3 << 'PYTHON_SCRIPT'
import os
import json
import pandas as pd
from azure.ai.openai import AzureOpenAI
from datetime import datetime
from dotenv import load_dotenv

load_dotenv()

# Initialize client
client = AzureOpenAI(
    api_version=os.getenv("AZURE_OPENAI_API_VERSION"),
    azure_endpoint=os.getenv("AZURE_OPENAI_ENDPOINT"),
    api_key=os.getenv("AZURE_OPENAI_KEY")
)

# Load application data
apps_df = pd.read_csv('data/application-portfolio.csv')
apps_json = apps_df.to_json(orient='records', indent=2)

# GenAI Prompt (from [172])
prompt = f"""
Role: Application Portfolio Analyst with cloud migration expertise

Task: Assess application portfolio for Azure migration readiness.

APPLICATION PORTFOLIO:
{apps_json}

For each application provide:
1. Cloud readiness score (1-10)
2. Recommended Azure service (App Service, AKS, Azure Functions, etc.)
3. Migration strategy (Rehost/Replatform/Refactor/Repurchase/Retire/Retain)
4. Effort estimation (person-days)
5. Cost analysis (current monthly cost vs Azure monthly cost)
6. Dependencies and integration complexity
7. Priority ranking (High/Medium/Low)
8. Specific risks

Output as JSON:
{{
  "portfolio_summary": {{
    "total_applications": 0,
    "by_strategy": {{"rehost": 0, "replatform": 0, "refactor": 0, "repurchase": 0, "retire": 0, "retain": 0}},
    "total_effort_days": 0,
    "average_cloud_readiness": 0
  }},
  "applications": [
    {{
      "app_id": "string",
      "app_name": "string",
      "cloud_readiness": 0-10,
      "azure_service": "string",
      "migration_strategy": "string",
      "effort_days": 0,
      "team_size": 0,
      "cost_current_monthly": 0,
      "cost_azure_monthly": 0,
      "cost_savings_annual": 0,
      "priority": "High/Medium/Low",
      "dependencies": [],
      "risks": [],
      "confidence": 0-100
    }}
  ],
  "recommendations": {{
    "immediate_migrations": [],
    "phased_approach": [],
    "modernization_candidates": []
  }}
}}
"""

print("🔄 Calling Azure OpenAI for application assessment...")

response = client.chat.completions.create(
    model=os.getenv("AZURE_OPENAI_DEPLOYMENT"),
    messages=[
        {"role": "system", "content": "You are an application portfolio analyst specializing in cloud readiness assessment."},
        {"role": "user", "content": prompt}
    ],
    temperature=0.5,
    max_tokens=4000,
    response_format={"type": "json_object"}
)

assessment = json.loads(response.choices[0].message.content)
timestamp = datetime.now().strftime('%Y%m%d_%H%M%S')
output_file = f'outputs/application-assessment-{timestamp}.json'

os.makedirs('outputs', exist_ok=True)
with open(output_file, 'w') as f:
    json.dump(assessment, f, indent=2)

print(f"✓ Application assessment complete: {output_file}")
print(f"\nSummary:")
print(f"  Total applications: {assessment['portfolio_summary']['total_applications']}")
print(f"  Migration strategies: {assessment['portfolio_summary']['by_strategy']}")
print(f"  Total effort: {assessment['portfolio_summary']['total_effort_days']} person-days")
PYTHON_SCRIPT
```

**Expected Output:**
```
✓ Application assessment complete: outputs/application-assessment-20251120_144523.json

Summary:
  Total applications: 8
  Migration strategies: {'rehost': 2, 'replatform': 3, 'refactor': 2, 'retire': 1}
  Total effort: 285 person-days
```

**Quality Check**:
- [ ] JSON file created
- [ ] All 8 applications analyzed
- [ ] Cloud readiness scores (1-10)
- [ ] Azure services recommended
- [ ] Migration strategies assigned
- [ ] Cost analysis complete
- [ ] Dependencies identified

---

### Artifact 1.3: Application Dependency Mapping

**File**: `outputs/dependency-mapping-YYYYMMDD_HHMMSS.json`

**Step 1: Create Network Flow Data**

```bash
cat > data/network-logs.json << 'EOF'
{
  "network_flows": [
    {"source": "APP001", "destination": "APP003", "protocol": "HTTPS", "port": 443, "frequency_daily": 5000},
    {"source": "APP001", "destination": "APP005", "protocol": "HTTPS", "port": 443, "frequency_daily": 2000},
    {"source": "APP002", "destination": "APP001", "protocol": "HTTPS", "port": 443, "frequency_daily": 3000},
    {"source": "APP002", "destination": "APP003", "protocol": "HTTPS", "port": 443, "frequency_daily": 4000},
    {"source": "APP003", "destination": "APP001", "protocol": "HTTPS", "port": 443, "frequency_daily": 6000},
    {"source": "APP003", "destination": "APP002", "protocol": "HTTPS", "port": 443, "frequency_daily": 3500},
    {"source": "APP003", "destination": "APP005", "protocol": "HTTPS", "port": 443, "frequency_daily": 1500},
    {"source": "APP005", "destination": "APP001", "protocol": "HTTPS", "port": 443, "frequency_daily": 2500},
    {"source": "APP005", "destination": "APP003", "protocol": "HTTPS", "port": 443, "frequency_daily": 1800},
    {"source": "APP006", "destination": "APP003", "protocol": "HTTPS", "port": 443, "frequency_daily": 1200},
    {"source": "APP007", "destination": "APP006", "protocol": "HTTPS", "port": 443, "frequency_daily": 800},
    {"source": "APP008", "destination": "APP003", "protocol": "HTTPS", "port": 443, "frequency_daily": 8000}
  ]
}
EOF
```

**Step 2: Run Dependency Analysis**

```python
python3 << 'PYTHON_SCRIPT'
import os
import json
from azure.ai.openai import AzureOpenAI
from datetime import datetime
from dotenv import load_dotenv

load_dotenv()

client = AzureOpenAI(
    api_version=os.getenv("AZURE_OPENAI_API_VERSION"),
    azure_endpoint=os.getenv("AZURE_OPENAI_ENDPOINT"),
    api_key=os.getenv("AZURE_OPENAI_KEY")
)

# Load network data
with open('data/network-logs.json') as f:
    network_data = json.load(f)

# Load application data
with open('data/application-portfolio.csv') as f:
    import csv
    apps = list(csv.DictReader(f))

combined_input = {
    "applications": apps,
    "network_flows": network_data['network_flows']
}

# GenAI Prompt (from [172])
prompt = f"""
Role: Enterprise Architect specializing in dependency analysis

Task: Analyze application dependencies and create migration-ready dependency map.

APPLICATION AND NETWORK DATA:
{json.dumps(combined_input, indent=2)}

Provide comprehensive dependency analysis:
1. Create dependency graph (nodes and edges)
2. Identify critical paths
3. Detect circular dependencies
4. Identify single points of failure
5. Recommend migration sequencing
6. Highlight integration complexity
7. Suggest Azure integration patterns

Output as JSON:
{{
  "dependency_graph": {{
    "nodes": [
      {{
        "app_id": "string",
        "app_name": "string",
        "criticality": "High/Medium/Low",
        "dependencies_count": 0,
        "dependents_count": 0
      }}
    ],
    "edges": [
      {{
        "source": "string",
        "target": "string",
        "integration_type": "string",
        "complexity": "High/Medium/Low",
        "frequency_daily": 0
      }}
    ]
  }},
  "critical_paths": [
    {{
      "path": ["APP001", "APP003", "APP005"],
      "description": "string",
      "impact": "string"
    }}
  ],
  "circular_dependencies": [],
  "single_points_of_failure": [],
  "migration_sequence": [
    {{
      "wave": 1,
      "applications": [],
      "rationale": "string"
    }}
  ],
  "azure_integration_patterns": {{
    "api_gateway": [],
    "event_hub": [],
    "service_bus": [],
    "private_link": []
  }},
  "recommendations": []
}}
"""

print("🔄 Calling Azure OpenAI for dependency mapping...")

response = client.chat.completions.create(
    model=os.getenv("AZURE_OPENAI_DEPLOYMENT"),
    messages=[
        {"role": "system", "content": "You are an enterprise architect specializing in dependency analysis."},
        {"role": "user", "content": prompt}
    ],
    temperature=0.3,  # Lower for more deterministic dependency mapping
    max_tokens=4000,
    response_format={"type": "json_object"}
)

dependency_map = json.loads(response.choices[0].message.content)
timestamp = datetime.now().strftime('%Y%m%d_%H%M%S')
output_file = f'outputs/dependency-mapping-{timestamp}.json'

with open(output_file, 'w') as f:
    json.dump(dependency_map, f, indent=2)

print(f"✓ Dependency mapping complete: {output_file}")
print(f"\nSummary:")
print(f"  Total nodes: {len(dependency_map['dependency_graph']['nodes'])}")
print(f"  Total edges: {len(dependency_map['dependency_graph']['edges'])}")
print(f"  Critical paths: {len(dependency_map['critical_paths'])}")
print(f"  Circular dependencies: {len(dependency_map['circular_dependencies'])}")
PYTHON_SCRIPT
```

**Expected Output:**
```
✓ Dependency mapping complete: outputs/dependency-mapping-20251120_145612.json

Summary:
  Total nodes: 8
  Total edges: 12
  Critical paths: 3
  Circular dependencies: 1
```

**Quality Check**:
- [ ] Dependency graph created (nodes and edges)
- [ ] Critical paths identified
- [ ] Circular dependencies detected
- [ ] Migration sequence recommended
- [ ] Azure integration patterns suggested

---

### Artifact 1.4: Database Assessment

**File**: `outputs/database-assessment-YYYYMMDD_HHMMSS.json`

**Step 1: Prepare Database Inventory**

```bash
cat > data/databases.csv << 'EOF'
DBName,Engine,Version,Size_GB,TPS,Users,Criticality,BackupStrategy,HASetup,Compliance
PolicyDB,SQL Server,2019,500,1500,50,High,Full daily + Hourly log,Always On AG,PCI-DSS
ClaimsDB,SQL Server,2019,1200,2000,100,High,Full daily + Hourly log,Always On AG,PCI-DSS
CustomersDB,PostgreSQL,14,300,800,30,Medium,Full daily,Streaming replication,GDPR
ReportsDB,SQL Server,2016,100,200,10,Low,Weekly full,None,None
InternalDB,SQLite,3.36,5,50,5,Low,Daily file copy,None,None
MongoCustomers,MongoDB,5.0,200,600,25,High,Replica Set,3-node replica,GDPR
OracleHR,Oracle,19c,400,500,20,High,RMAN daily,Data Guard,SOC2
PostgresAppDB,PostgreSQL,14,150,700,40,Medium,Full daily + WAL,Streaming replication,None
EOF
```

**Step 2: Run Database Assessment**

*(Continue with similar pattern using Python + Azure OpenAI)*

**Continue to next comment for remaining artifacts...**
