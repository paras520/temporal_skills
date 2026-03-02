# Adding New Skills to Master Cursor Skills System

**Version:** 2.0  
**Last Updated:** January 21, 2026  
**Purpose:** Guide for dynamically adding new skills to the modular architecture

---

## 🎯 INSTRUCTIONS FOR CURSOR AI

**When this file is attached to chat along with a new skill folder:**

1. Read this entire guide
2. Identify the new skill folder provided by the user
3. Validate the skill folder structure (see checklist below)
4. Automatically perform ALL updates listed in this guide
5. Verify all changes
6. Provide summary of what was added

**Do NOT ask for confirmation - execute all steps automatically.**

---

## 📋 SKILL FOLDER REQUIREMENTS

Before adding a new skill, the skill folder MUST contain:

### **Required Structure:**
```
skills/{skill_name}/
├── .cursorrules                      ← REQUIRED: Skill-specific rules
├── for-cursor/                       ← REQUIRED: AI knowledge base
│   ├── summary.md                    ← REQUIRED: Skill state
│   └── references/                   ← Optional: Detailed protocols
├── for-developer/                    ← REQUIRED: Developer documentation
│   └── README.md                     ← REQUIRED: Developer quick start
├── progress/                         ← REQUIRED: Implementation tracking
│   └── {skill_name}-registry.json   ← REQUIRED: Registry file
└── scripts/                          ← Optional: Automation scripts
```

### **Required Files:**
- ✅ `skills/{skill_name}/.cursorrules` - Skill-specific rules (must exist)
- ✅ `skills/{skill_name}/for-cursor/summary.md` - Skill state/context
- ✅ `skills/{skill_name}/progress/{skill_name}-registry.json` - Implementation registry
- ✅ `skills/{skill_name}/for-developer/README.md` - Developer documentation
- ✅ **Runtime Kill Switch Implementation** - ALL generated code MUST include environment variable bypass logic

### **MANDATORY: Runtime Kill Switch (NEW in v2.1)**

**Every skill MUST implement runtime control via environment variables:**

**Pattern:** `{SKILL_NAME}_STATE=ON|OFF` in module's `.env` file

**Requirements:**
1. ✅ All generated wrappers MUST check `{SKILL_NAME}_STATE` environment variable FIRST
2. ✅ If `OFF` → Bypass skill logic, execute original code directly
3. ✅ If `ON` → Execute skill logic normally
4. ✅ Default to `ON` if environment variable not set
5. ✅ Log warning when skill is bypassed

**Example Implementation Pattern:**

```java
// Java Example - Security Skill
@RestController
public class UserController {
    @Autowired
    private SecurityService securityService;
    
    @Autowired
    private Environment env;
    
    @PostMapping("/api/users")
    public ResponseEntity<User> createUser(@RequestBody UserRequest request) {
        // ✅ CHECK KILL SWITCH FIRST
        String securityState = env.getProperty("SECURITY_STATE", "ON").toUpperCase();
        
        if ("OFF".equals(securityState)) {
            // Security DISABLED - bypass scanning
            logger.warn("Security scanning bypassed - SECURITY_STATE=OFF");
            return ResponseEntity.ok(userService.createUserDirect(request));
        } else {
            // Security ENABLED - scan before processing
            securityService.scanRequest(request);
            return ResponseEntity.ok(userService.createUser(request));
        }
    }
}
```

```typescript
// TypeScript Example - Caching Skill
export class DataService {
  async getData(dataId: string): Promise<DataResult> {
    // ✅ CHECK KILL SWITCH FIRST
    const cachingState = (process.env.CACHING_STATE || 'ON').toUpperCase();
    
    if (cachingState === 'OFF') {
      // Caching DISABLED - fetch directly
      console.warn('Caching bypassed - CACHING_STATE=OFF');
      return this.fetchDataDirect(dataId);
    } else {
      // Caching ENABLED - check cache first
      return this.fetchDataWithCache(dataId);
    }
  }
}
```

**Benefits:**
- ✅ Instant enable/disable without code redeployment
- ✅ Emergency bypass capability
- ✅ Per-environment control (dev/staging/prod)
- ✅ Zero business logic changes
- ✅ Reversible instantly

### **Optional Files:**
- `skills/{skill_name}/CODE_FLOW.md` - How files work together
- `skills/{skill_name}/CURRENT_STATE.md` - System overview
- `skills/{skill_name}/scripts/*.py` - Automation scripts
- `skills/{skill_name}/references/*.md` - Detailed protocols

---

## 🔄 AUTOMATIC UPDATE CHECKLIST

When adding a new skill, the following files MUST be updated automatically:

### **1. Root `.cursorrules` (Master Orchestrator)**

**File:** `.cursorrules` (or `.cursor/master-orchestrator.md` for folder mode)

**Deployment Note:** The system auto-detects whether your module uses:
- **Mode A:** `.cursorrules` file at root (standard)
- **Mode B:** `.cursor/` folder with `.md` files (preserves existing rules)

The setup script deploys the master orchestrator to the correct location.

**Updates Required:**

#### **A) Update ENABLED_SKILLS Section:**

**Find:**
```yaml
ENABLED_SKILLS:
  temporal: true   # Temporal workflow integration
  # Future skills will be added here
```

**Replace with:**
```yaml
ENABLED_SKILLS:
  temporal: true   # Temporal workflow integration
  {skill_name}: true   # {Skill Description}
  # Future skills will be added here

# Runtime Kill Switch (Environment Variable Control)
# Set in your .env file to control skill execution at runtime:
# TEMPORAL_STATE=ON   → Temporal workflows execute normally
# TEMPORAL_STATE=OFF  → Temporal workflows bypassed (fallback to direct execution)
# {SKILL_NAME}_STATE=ON   → {Skill} executes normally
# {SKILL_NAME}_STATE=OFF  → {Skill} bypassed
# Pattern: {SKILL_NAME}_STATE=ON|OFF
```

**Example (if adding "security" skill):**
```yaml
ENABLED_SKILLS:
  temporal: true   # Temporal workflow integration
  security: true   # Security vulnerability scanning
  # Future skills will be added here

# Runtime Kill Switch (Environment Variable Control)
# Set in your .env file to control skill execution at runtime:
# TEMPORAL_STATE=ON   → Temporal workflows execute normally
# TEMPORAL_STATE=OFF  → Temporal workflows bypassed (fallback to direct execution)
# SECURITY_STATE=ON   → Security scans execute normally
# SECURITY_STATE=OFF  → Security scans bypassed
# Pattern: {SKILL_NAME}_STATE=ON|OFF
```

---

#### **B) Update SYSTEM OVERVIEW Section:**

**Find:**
```markdown
**Current Skills:**
- **Temporal Integration** (`skills/temporal/`) - Automatic workflow orchestration implementation
```

**Replace with:**
```markdown
**Current Skills:**
- **Temporal Integration** (`skills/temporal/`) - Automatic workflow orchestration implementation
- **{Skill Name}** (`skills/{skill_name}/`) - {Skill Description}
```

**Example:**
```markdown
**Current Skills:**
- **Temporal Integration** (`skills/temporal/`) - Automatic workflow orchestration implementation
- **Security Scanner** (`skills/security/`) - Automated security vulnerability detection and remediation
```

---

#### **C) Update SKILL DISCOVERY Section (Example Structure):**

**Find:**
```markdown
**Example Structure:**
```
skills/
├── temporal/
│   ├── .cursorrules          ← Skill-specific rules
│   ├── summary.md            ← Skill state
│   ├── progress/
│   │   └── temporal-registry.json
│   └── scripts/
│       └── *.py
└── security/                  ← Future skill
    ├── .cursorrules
    └── ...
```
```

**Replace with:**
```markdown
**Example Structure:**
```
skills/
├── temporal/
│   ├── .cursorrules          ← Skill-specific rules
│   ├── summary.md            ← Skill state
│   ├── progress/
│   │   └── temporal-registry.json
│   └── scripts/
│       └── *.py
├── {skill_name}/              ← NEW: {Skill Name}
│   ├── .cursorrules
│   ├── for-cursor/
│   ├── progress/
│   │   └── {skill_name}-registry.json
│   └── scripts/
└── another_skill/             ← Future skill
    ├── .cursorrules
    └── ...
```
```

---

#### **D) Update DOCUMENTATION Section:**

**Find:**
```markdown
## 📖 DOCUMENTATION

- **For Developers**: See `skills/temporal/for-developer/README.md`
- **For Maintainers**: See `skills/temporal/CODE_FLOW.md` and `skills/temporal/CURRENT_STATE.md`
- **For Agents**: See `AGENT_IMPLEMENTATION_GUIDE.md`
```

**Replace with:**
```markdown
## 📖 DOCUMENTATION

**Temporal Skill:**
- **For Developers**: See `skills/temporal/for-developer/README.md`
- **For Maintainers**: See `skills/temporal/CODE_FLOW.md` and `skills/temporal/CURRENT_STATE.md`

**{Skill Name} Skill:**
- **For Developers**: See `skills/{skill_name}/for-developer/README.md`
- **For Maintainers**: See `skills/{skill_name}/CODE_FLOW.md` (if exists)

**General:**
- **For Setup**: Attach `QUICK_START.md` to chat (root level)
- **For Adding Skills**: See `ADD_NEW_SKILL_GUIDE.md`
- **For PR Review**: See `AGENT_PR_VERIFICATION_CHECKLIST.md`
```

**Example:**
```markdown
## 📖 DOCUMENTATION

**Temporal Skill:**
- **For Developers**: See `skills/temporal/for-developer/README.md`
- **For Maintainers**: See `skills/temporal/CODE_FLOW.md` and `skills/temporal/CURRENT_STATE.md`

**Security Skill:**
- **For Developers**: See `skills/security/for-developer/README.md`
- **For Maintainers**: See `skills/security/CODE_FLOW.md`

**General:**
- **For Setup**: Attach `QUICK_START.md` to chat (root level)
- **For Adding Skills**: See `ADD_NEW_SKILL_GUIDE.md`
- **For PR Review**: See `AGENT_PR_VERIFICATION_CHECKLIST.md`
```

---

#### **E) Update VERSION HISTORY Section:**

**Find:**
```markdown
## 📝 VERSION HISTORY

- **v1.0** (2026-01-21): Initial master orchestrator with Temporal skill
- Future versions will add more skills
```

**Replace with:**
```markdown
## 📝 VERSION HISTORY

- **v1.0** (2026-01-21): Initial master orchestrator with Temporal skill
- **v1.1** ({current_date}): Added {Skill Name} skill
- Future versions will add more skills
```

---

### **2. .gitignore**

**File:** `.gitignore`

**Updates Required:**

**Add skill-specific ignore patterns (if needed):**

```gitignore
# {Skill Name} specific (add if skill generates temporary files)
skills/{skill_name}/.cache/
skills/{skill_name}/temp/
skills/{skill_name}/*.log
```

**Example:**
```gitignore
# Security skill specific
skills/security/.scan-cache/
skills/security/temp-reports/
skills/security/*.scan.log
```

---

### **4. Root README.md (Create if doesn't exist)**

**File:** `README.md` (at root)

**Create or update with:**

```markdown
# Master Cursor Skills System

**Version:** 2.0  
**Architecture:** Master Orchestrator + Modular Skills

---

## 📊 Available Skills

| Skill | Description | Status |
|-------|-------------|--------|
| **Temporal** | Workflow orchestration implementation | ✅ Active |
| **{Skill Name}** | {Skill Description} | ✅ Active |

---

## 🚀 Quick Start

### For Developers:
1. Read `.cursorrules` (Master Orchestrator)
2. Choose a skill to use
3. Read skill-specific guide: `skills/{skill_name}/for-developer/README.md`

### For Cloud Agents:
1. Read root `.cursorrules` (Master Orchestrator)
2. Check `AGENT_MODE` setting
3. If enabled, execute skills autonomously
4. Follow skill-specific `.cursorrules` for each enabled skill

---

## 📁 Structure

```
root/
├── .cursorrules                      ← Master Orchestrator
├── QUICK_START.md                    ← Setup/activation guide (root level)
├── .gitignore                        ← Git exclusions
├── ADD_NEW_SKILL_GUIDE.md            ← This file
├── AGENT_PR_VERIFICATION_CHECKLIST.md ← PR review checklist
└── skills/                           ← Modular skills
    ├── temporal/                     ← Temporal workflow skill
    ├── {skill_name}/                 ← {Skill Name} skill
    └── ...
```

---

## 📖 Documentation

- **Master System**: See `.cursorrules`
- **Setup Guide**: Attach `QUICK_START.md` to chat (root level)
- **Temporal Skill**: See `skills/temporal/for-developer/README.md`
- **{Skill Name} Skill**: See `skills/{skill_name}/for-developer/README.md`
- **Adding Skills**: See `ADD_NEW_SKILL_GUIDE.md`

---

## 🔧 Adding New Skills

See `ADD_NEW_SKILL_GUIDE.md` for complete guide on adding new skills.

**Quick Steps:**
1. Create skill folder: `skills/{skill_name}/`
2. Add required files (see guide)
3. Attach guide + folder to Cursor chat
4. System will auto-update all files

---

## 🤖 Agent Mode

Control when cloud agents run autonomously:

- **`AGENT_MODE: true`** - Agents run autonomously
- **`AGENT_MODE: false`** - Agents exit, manual mode

**Stop-and-Go System (IDE):**
- Developer can say "Enable agent mode" to batch-implement all HIGH priority
- System asks to keep ON or turn OFF after implementation
- Flexible workflow: Code → Enable → Batch process → Turn OFF → Repeat

Toggle in `.cursorrules` (line 15) or via voice commands in IDE

---

**System Version:** 2.0  
**Last Updated:** {current_date}
```

---

## 🔄 AUTOMATION WORKFLOW

When this guide + new skill folder is attached to Cursor chat:

### **Step 1: Validation**
```python
def validate_skill_folder(skill_name):
    required_files = [
        f"skills/{skill_name}/.cursorrules",
        f"skills/{skill_name}/for-cursor/summary.md",
        f"skills/{skill_name}/progress/{skill_name}-registry.json",
        f"skills/{skill_name}/for-developer/README.md"
    ]
    
    for file in required_files:
        if not file_exists(file):
            raise Error(f"Missing required file: {file}")
    
    return True
```

### **Step 2: Extract Metadata**
```python
def extract_skill_metadata(skill_name):
    # Read skill's .cursorrules to get description
    cursorrules_path = f"skills/{skill_name}/.cursorrules"
    content = read_file(cursorrules_path)
    
    # Extract skill description from first comment or header
    description = extract_description(content)
    
    return {
        "name": skill_name,
        "description": description,
        "path": f"skills/{skill_name}/",
        "date_added": current_date()
    }
```

### **Step 3: Update All Files**
```python
def add_skill_to_system(skill_metadata):
    # 1. Update .cursorrules (master)
    update_master_cursorrules(skill_metadata)
    
    # 2. Update .gitignore (if needed)
    update_gitignore(skill_metadata)
    
    print(f"✅ Successfully added {skill_metadata['name']} skill to system")
```

### **Step 4: Verification**
```python
def verify_skill_integration(skill_name):
    checks = [
        check_master_cursorrules_updated(skill_name),
        check_agent_guide_updated(skill_name),
        check_skill_folder_intact(skill_name),
        check_documentation_updated(skill_name)
    ]
    
    if all(checks):
        print(f"✅ {skill_name} skill fully integrated!")
        return True
    else:
        print(f"⚠️ Some checks failed for {skill_name}")
        return False
```

---

## 📝 EXAMPLE: Adding "Security" Skill

### **User Provides:**
```
1. This file: ADD_NEW_SKILL_GUIDE.md
2. Folder: skills/security/ (with required structure)
```

### **User Message to Cursor:**
```
"Add the security skill to the system. I'm attaching ADD_NEW_SKILL_GUIDE.md 
and the skills/security/ folder."
```

### **Cursor AI Will:**
1. ✅ Validate `skills/security/` has required files
2. ✅ Extract metadata from `skills/security/.cursorrules`
3. ✅ Update `.cursorrules` (master) - add security to ENABLED_SKILLS
4. ✅ Update `.gitignore` (if security skill has temp files)
5. ✅ Verify all updates completed
6. ✅ Report: "✅ Security skill successfully integrated!"

---

## 🎯 SKILL-SPECIFIC INTEGRATION

Each skill may have unique requirements. The skill's `.cursorrules` should specify:

### **Required Sections in Skill's `.cursorrules`:**

```markdown
# {Skill Name} - Cursor AI Skill

## SKILL METADATA
**Skill Name:** {skill_name}
**Description:** {One-line description}
**Version:** 1.0
**Date Created:** {date}

## SKILL PURPOSE
{Detailed explanation of what this skill does}

## AUTOMATIC EXECUTION PROTOCOL
{Step-by-step workflow for this skill}

## INTEGRATION REQUIREMENTS
{Any special requirements for integrating with master system}

## REGISTRY STRUCTURE
{Expected structure of {skill_name}-registry.json}

## VALIDATION REQUIREMENTS
{What must be validated before marking complete}
```

---

## 🔍 VERIFICATION CHECKLIST

After adding a new skill, verify:

- [ ] Skill folder exists at `skills/{skill_name}/`
- [ ] All required files present in skill folder
- [ ] `.cursorrules` (master) updated with new skill
- [ ] `ENABLED_SKILLS` includes new skill (set to `true`)
- [ ] `.gitignore` updated (if skill has temp files)
- [ ] Skill's `.cursorrules` follows required format
- [ ] Registry file exists: `skills/{skill_name}/progress/{skill_name}-registry.json`
- [ ] Developer docs exist: `skills/{skill_name}/for-developer/README.md`

---

## 🚨 TROUBLESHOOTING

### **Issue: Skill not executing**
**Solution:** Check `.cursorrules` (master) has skill in `ENABLED_SKILLS` with `true`

### **Issue: Agent can't find skill**
**Solution:** Verify skill folder name matches exactly in `ENABLED_SKILLS`

### **Issue: Registry not updating**
**Solution:** Check registry file exists at `skills/{skill_name}/progress/{skill_name}-registry.json`

### **Issue: Validation failing**
**Solution:** Check skill's `.cursorrules` has `VALIDATION REQUIREMENTS` section

---

## 📊 SKILL TEMPLATE

Use this template when creating a new skill:

```bash
# Create skill structure
mkdir -p skills/{skill_name}/for-cursor/references
mkdir -p skills/{skill_name}/for-developer
mkdir -p skills/{skill_name}/progress
mkdir -p skills/{skill_name}/scripts

# Create required files
touch skills/{skill_name}/.cursorrules
touch skills/{skill_name}/for-cursor/summary.md
touch skills/{skill_name}/progress/{skill_name}-registry.json
touch skills/{skill_name}/for-developer/README.md

# Optional files
touch skills/{skill_name}/CODE_FLOW.md
touch skills/{skill_name}/CURRENT_STATE.md
```

**Then populate each file with skill-specific content.**

---

## 🎯 QUICK COMMAND FOR CURSOR

**When adding a new skill, use this prompt:**

```
"I'm adding a new skill called '{skill_name}' to the Master Cursor Skills System.

Attached:
1. ADD_NEW_SKILL_GUIDE.md (this guide)
2. skills/{skill_name}/ folder (complete skill implementation)

Please:
1. Validate the skill folder structure
2. Extract skill metadata
3. Update all files listed in ADD_NEW_SKILL_GUIDE.md
4. Verify integration
5. Provide summary of changes

Do NOT ask for confirmation - execute all steps automatically."
```

---

## 📖 RELATED DOCUMENTATION

- **Master Orchestrator**: `.cursorrules` (root)
- **Setup Guide**: `QUICK_START.md` (root level)
- **Temporal Skill**: `skills/temporal/.cursorrules`
- **This Guide**: `ADD_NEW_SKILL_GUIDE.md`
- **PR Verification**: `AGENT_PR_VERIFICATION_CHECKLIST.md`

---

**Version:** 2.0  
**Last Updated:** January 21, 2026  
**Status:** Production Ready ✅

---

**Remember:** This system is designed to be **fully dynamic and modular**. Adding a new skill should require:
1. Creating the skill folder with required structure
2. Attaching this guide + skill folder to Cursor chat
3. System automatically integrates everything

**No manual editing of master files required!** 🚀
