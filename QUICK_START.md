# Cursor Skills - Quick Start

**INSTRUCTIONS FOR CURSOR AI:**

When this file is attached to chat, you must perform the following steps automatically:

---

## 🚀 AUTOMATIC SETUP STEPS

### **STEP 1: Detect Available Skills**

Scan the `skills/` folder to find available skills:

```bash
# List all skill folders
ls -d skills/*/

# Expected output:
# skills/temporal/
# skills/security/  (if exists)
# skills/xyz/       (if exists)
```

For each skill folder found, check if it has:
- ✅ `.cursorrules` file (skill-specific rules)
- ✅ `scripts/setup-*.py` script (deployment script)

---

### **STEP 2: Show Available Skills to Developer**

Present skills to developer:

```
✅ Found [X] available skills in this module:

1. 📦 Temporal Integration
   Location: skills/temporal/
   Description: Automatic workflow orchestration with Temporal
   Status: Ready to deploy

2. 🔒 Security Scanner (example, if exists)
   Location: skills/security/
   Description: Automated security vulnerability scanning
   Status: Ready to deploy

Which skill(s) would you like to set up?
[1] Temporal only
[2] Security only
[1,2] Both
[ALL] All available skills

Enter your choice:
```

---

### **STEP 3: Deploy Selected Skills**

**CRITICAL FIRST STEP: Detect Rule Structure**

Before deploying, detect how this module handles Cursor rules:

```bash
# Check for .cursor/ folder
if [ -d ".cursor" ]; then
    echo "✅ Module uses .cursor/ folder structure"
    RULE_MODE="folder"
else
    echo "✅ Module uses .cursorrules file structure"
    RULE_MODE="file"
fi
```

For each selected skill, run its setup script with the detected mode:

**Example for Temporal:**
```bash
# Get current module path
MODULE_PATH=$(pwd)

# Run temporal setup script with auto-detected mode
python skills/temporal/scripts/setup-temporal.py "$MODULE_PATH" --rule-mode "$RULE_MODE"

# Expected output for .cursorrules file mode:
# ✅ Deployed skills/temporal/
# ✅ Merged Temporal rules to root .cursorrules
# ✅ Initialized registry at skills/temporal/progress/temporal-registry.json

# Expected output for .cursor/ folder mode:
# ✅ Deployed skills/temporal/
# ✅ Copied master orchestrator to .cursor/master-orchestrator.md
# ✅ Existing .cursor/ rules preserved (untouched)
# ✅ Initialized registry at skills/temporal/progress/temporal-registry.json
```

**If multiple skills selected:**
```bash
# The scripts will merge ALL skill rules
# Behavior depends on detected rule mode:

# For .cursorrules file mode:
python skills/temporal/scripts/setup-temporal.py "$MODULE_PATH" --rule-mode file
python skills/security/scripts/setup-security.py "$MODULE_PATH" --rule-mode file
# Result: Root .cursorrules contains all rules (existing + temporal + security)

# For .cursor/ folder mode:
python skills/temporal/scripts/setup-temporal.py "$MODULE_PATH" --rule-mode folder
python skills/security/scripts/setup-security.py "$MODULE_PATH" --rule-mode folder
# Result: .cursor/master-orchestrator.md contains all skill rules
#         Existing .cursor/*.md files remain untouched
```

---

### **STEP 4: Ask About Development Mode**

After deployment completes, ask developer about mode preference:

```
✅ Skills deployed successfully!

📋 Module: [module_name]
📁 Location: [module_path]
✅ Deployed: [list of deployed skills]

Now, choose how you'd like to work:

╔══════════════════════════════════════════════════════════╗
║  DEVELOPMENT MODE SELECTION                              ║
╚══════════════════════════════════════════════════════════╝

[1] AUTONOMOUS MODE (Fastest - Recommended for productivity)
    ┌─────────────────────────────────────────────────┐
    │ • I work in the background as you code         │
    │ • Auto-detect patterns suitable for skills     │
    │ • Auto-implement without asking                │
    │ • Show brief notifications when done           │
    │ • Zero interruptions                           │
    │ • AGENT_MODE = true                            │
    └─────────────────────────────────────────────────┘
    
    Example:
    You write: @PostMapping("/api/payment")
    I do: ✅ Auto-implement Temporal workflow (silent)
    You see: "✅ Temporal implemented for POST /api/payment"

[2] INTERACTIVE MODE (Learning/Control - Recommended for critical code)
    ┌─────────────────────────────────────────────────┐
    │ • I monitor and detect patterns                 │
    │ • Prompt before implementing each pattern       │
    │ • You review and approve each action            │
    │ • Full control over implementations             │
    │ • AGENT_MODE = false                            │
    └─────────────────────────────────────────────────┘
    
    Example:
    You write: @PostMapping("/api/payment")
    I ask: "Implement Temporal for POST /api/payment? [Y/N]"
    You approve: "Y"
    I do: ✅ Implement after approval

[3] HYBRID MODE (Batch processing)
    ┌─────────────────────────────────────────────────┐
    │ • I monitor silently (no auto-implementation)   │
    │ • You code without interruptions                │
    │ • When ready, you trigger: "Scan and implement" │
    │ • I show all detected patterns at once          │
    │ • You approve batch implementation              │
    │ • AGENT_MODE = false (manual trigger)           │
    └─────────────────────────────────────────────────┘
    
    Example:
    You write: 10 APIs
    You say: "Scan for Temporal patterns"
    I show: "Found 10 APIs - implement? [Y/N]"
    You approve: "Y"
    I do: ✅ Implement all 10

Which mode would you like? [1/2/3]
```

---

### **STEP 5: Configure Based on Choice**

**If developer chooses 1 (AUTONOMOUS):**
```bash
# Set AGENT_MODE = true in appropriate location
if [ "$RULE_MODE" = "folder" ]; then
    # Update in .cursor/master-orchestrator.md
    sed -i 's/AGENT_MODE: false/AGENT_MODE: true/' .cursor/master-orchestrator.md
else
    # Update in root .cursorrules
    sed -i 's/AGENT_MODE: false/AGENT_MODE: true/' .cursorrules
fi

# Confirm to developer
cat << EOF

╔══════════════════════════════════════════════════════════╗
║  ✅ AUTONOMOUS MODE ENABLED                              ║
╚══════════════════════════════════════════════════════════╝

📊 Configuration:
   • AGENT_MODE = true
   • Skills active: [list deployed skills]
   • Monitoring: Background (silent)

🎯 What happens now:
   1. I monitor your code as you write
   2. I detect patterns suitable for deployed skills
   3. I auto-implement in background
   4. You see brief notifications only

💡 Example workflow:
   You write code → I detect pattern → I implement → Notify
   
   No prompts, no interruptions, maximum productivity!

🔧 To change mode:
   Say "Disable agent mode" for interactive mode
   Say "What is agent mode?" to check status

🚀 You're all set! Start coding!

EOF
```

**If developer chooses 2 (INTERACTIVE):**
```bash
# Keep AGENT_MODE = false (default)

cat << EOF

╔══════════════════════════════════════════════════════════╗
║  ✅ INTERACTIVE MODE ENABLED                             ║
╚══════════════════════════════════════════════════════════╝

📊 Configuration:
   • AGENT_MODE = false
   • Skills active: [list deployed skills]
   • Monitoring: Interactive (with prompts)

🎯 What happens now:
   1. I monitor your code as you write
   2. I detect patterns suitable for deployed skills
   3. I prompt: "Implement [skill] for [pattern]? [Y/N]"
   4. You review and approve
   5. I implement after approval

💡 Example workflow:
   You write code → I detect → I ask → You approve → I implement
   
   Full control, review each action!

🔧 To change mode:
   Say "Enable agent mode" for autonomous mode
   Say "What is agent mode?" to check status

🚀 You're all set! Start coding!

EOF
```

**If developer chooses 3 (HYBRID):**
```bash
# Keep AGENT_MODE = false (default)

cat << EOF

╔══════════════════════════════════════════════════════════╗
║  ✅ HYBRID MODE ENABLED                                  ║
╚══════════════════════════════════════════════════════════╝

📊 Configuration:
   • AGENT_MODE = false
   • Skills active: [list deployed skills]
   • Monitoring: Silent (manual trigger)

🎯 What happens now:
   1. I monitor silently in background
   2. You code without any interruptions
   3. When ready, you say:
      - "Scan for [skill] patterns"
      - "Scan for Temporal patterns"
      - "Implement detected patterns"
   4. I show all detected patterns
   5. You approve batch implementation
   6. I implement all at once

💡 Example workflow:
   You write 10 APIs → You say "Scan" → I show 10 patterns →
   You approve → I implement all 10
   
   Batch processing, your timing!

🔧 Commands:
   "Scan for patterns"     - Show detected patterns
   "Implement patterns"    - Implement detected patterns
   "Enable agent mode"     - Switch to autonomous
   "What is agent mode?"   - Check status

🚀 You're all set! Start coding!

EOF
```

---

### **STEP 6: Begin Monitoring**

After mode is configured:
1. Start monitoring the codebase as developer writes code
2. Follow behavior based on selected mode
3. For each deployed skill, run its detection and implementation logic
4. Update skill registries after implementations

---

### **STEP 7: Configure Runtime Kill Switch**

**IMPORTANT: Set up environment variable control for each deployed skill**

For each skill deployed, add runtime control variables to the module's `.env` file:

```bash
# Edit module's .env file
cat >> .env << 'EOF'

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# CURSOR SKILLS - RUNTIME CONTROL
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# Temporal Skill - Runtime Kill Switch
# Controls whether Temporal workflows execute or bypass to direct execution
# ON  = Execute via Temporal (durable, observable, retryable)
# OFF = Bypass Temporal, execute directly (emergency/testing/debugging)
TEMPORAL_STATE=ON

# Future Skills (add as deployed)
# SECURITY_STATE=ON
# CACHING_STATE=ON

EOF
```

Show confirmation to developer:

```
╔══════════════════════════════════════════════════════════╗
║  ✅ RUNTIME KILL SWITCH CONFIGURED                       ║
╚══════════════════════════════════════════════════════════╝

📋 Environment Variables Added to .env:
   • TEMPORAL_STATE=ON (active)

🎯 What this does:
   • Controls skill execution at RUNTIME
   • NO code redeployment needed to toggle
   • Just change .env and restart application

🔧 Usage:
   
   To DISABLE Temporal (emergency bypass):
   1. Edit .env: Set TEMPORAL_STATE=OFF
   2. Restart application
   3. All Temporal calls bypass to direct execution
   
   To RE-ENABLE Temporal:
   1. Edit .env: Set TEMPORAL_STATE=ON
   2. Restart application
   3. All Temporal workflows execute normally

💡 Use Cases:
   • Emergency: Temporal cluster issues
   • Testing: Test without Temporal overhead
   • Debugging: Isolate issues
   • Gradual rollout: Enable per environment
   • Cost control: Disable in dev environments

📖 How it works:
   • Every generated Temporal wrapper checks TEMPORAL_STATE first
   • If OFF → Calls original service method directly
   • If ON → Executes via Temporal workflow
   • Zero business logic changes required

🚀 Your module is fully configured!
```

---

## 📋 IMPORTANT NOTES FOR CURSOR AI

### **Critical Rules:**
1. ✅ **Execute all steps automatically** - No additional confirmation needed
2. ✅ **Run setup scripts for selected skills** - Critical for system to work
3. ✅ **Wait for mode selection** - Present options clearly, wait for response
4. ✅ **Configure AGENT_MODE** - Set based on developer choice
5. ✅ **Start monitoring immediately** - Begin detecting patterns after setup
6. ✅ **Respect mode setting** - Follow autonomous/interactive/hybrid behavior

### **Skill-Specific Behavior:**
- Each skill has its own `.cursorrules` with detection logic
- Each skill has its own registry for tracking implementations
- Skills work independently but can be combined
- Master `.cursorrules` at root orchestrates all skills

### **AGENT_MODE Behavior:**
- `AGENT_MODE: true` → Auto-implement (all skills)
- `AGENT_MODE: false` → Prompt before implementing (all skills)
- Mode affects ALL deployed skills uniformly

---

## 🎯 FOR DEVELOPER

### **How to use this file:**

1. ✅ Open your module in Cursor IDE
2. ✅ Make sure `skills/` folder exists with skill subfolders
3. ✅ Attach this file to Cursor chat:
   - Drag & drop `QUICK_START.md` to chat, OR
   - Type `@QUICK_START.md` in chat
4. ✅ Select which skills to deploy
5. ✅ Choose your development mode
6. ✅ Start coding!

**That's it!** Everything sets up automatically.

---

## 🗂️ What Gets Set Up

After running, your module will have one of two structures:

### **Structure A: .cursorrules File Mode**
```
your-module/
├── .cursorrules              ← Master orchestrator + all skill rules
├── .cursorrules.backup       ← Backup (if you had existing rules)
├── .gitignore
├── QUICK_START.md            ← This file (for activation)
├── (your code)
│
└── skills/
    ├── temporal/             ← Skill 1
    │   ├── .cursorrules      ← Temporal-specific rules
    │   ├── for-cursor/       ← AI knowledge base
    │   ├── for-developer/    ← Developer docs
    │   ├── progress/
    │   │   └── temporal-registry.json  ← Tracks Temporal implementations
    │   └── scripts/
    │       ├── setup-temporal.py  ← Temporal setup script
    │       └── ...
    │
    └── security/             ← Skill 2 (example, if exists)
        ├── .cursorrules      ← Security-specific rules
        ├── progress/
        │   └── security-registry.json
        └── scripts/
            ├── setup-security.py
            └── ...
```

### **Structure B: .cursor/ Folder Mode**
```
your-module/
├── .cursor/
│   ├── existing-java-rules.md    ← Your existing rules (untouched)
│   ├── existing-spring-rules.md  ← Your existing rules (untouched)
│   └── master-orchestrator.md    ← Master orchestrator + all skill rules (added)
├── .gitignore
├── QUICK_START.md                ← This file (for activation)
├── (your code)
│
└── skills/
    ├── temporal/                 ← Skill 1
    │   ├── .cursorrules          ← Temporal-specific rules
    │   ├── for-cursor/           ← AI knowledge base
    │   ├── for-developer/        ← Developer docs
    │   ├── progress/
    │   │   └── temporal-registry.json  ← Tracks Temporal implementations
    │   └── scripts/
    │       ├── setup-temporal.py  ← Temporal setup script
    │       └── ...
    │
    └── security/                 ← Skill 2 (example, if exists)
        ├── .cursorrules          ← Security-specific rules
        ├── progress/
        │   └── security-registry.json
        └── scripts/
            ├── setup-security.py
            └── ...
```

**Key Difference:**
- **Mode A**: Master rules go to root `.cursorrules`
- **Mode B**: Master rules go to `.cursor/master-orchestrator.md` (existing rules preserved)

---

## ⚡ Mode Comparison

| Mode | AGENT_MODE | When Implements | Interruptions | Best For |
|------|------------|-----------------|---------------|----------|
| **Autonomous** | `true` | As you code (auto) | None | Fast development, trusted automation |
| **Interactive** | `false` | After you approve each | Every detection | Learning, critical code, full control |
| **Hybrid** | `false` | When you say "scan" | Only when you trigger | Batch processing, deliberate workflow |

---

## 🔄 Changing Modes Later

You can switch modes anytime:

**Enable Autonomous (Stop-and-Go):**
```
In Cursor chat: "Enable agent mode"

System will:
1. Scan entire codebase
2. Auto-implement ALL HIGH priority items
3. Show summary with counts
4. Ask: "Implement LOW priority? [Y/N]"
5. Ask: "Keep mode ON or turn OFF? [KEEP ON/TURN OFF]"
```

**Disable Autonomous (back to Interactive):**
```
In Cursor chat: "Disable agent mode"
```

**Check Current Mode:**
```
In Cursor chat: "What is agent mode status?"
```

**Stop-and-Go Workflow:**
```
Code → "Enable agent mode" → Batch implement → Turn OFF → Continue coding → Repeat
```

---

## 📖 After Setup - Next Steps

After successful setup:

1. **Read skill documentation:**
   - Temporal: `skills/temporal/for-developer/README.md`
   - Security: `skills/security/for-developer/README.md` (if exists)

2. **Check system config:**
   - Root `.cursorrules` - Master orchestrator
   - `skills/[skill]/.cursorrules` - Skill-specific rules

3. **Start coding:**
   - Write your code naturally
   - System monitors and implements based on mode

4. **Monitor progress:**
   - Check registries: `skills/[skill]/progress/[skill]-registry.json`
   - View implementations: `temporal/`, `security/`, etc.

---

## 🔧 Troubleshooting

### **Issue: Skills not detected**
**Solution:** Make sure each skill folder has:
- `.cursorrules` file
- `scripts/setup-*.py` script

### **Issue: Setup script fails**
**Solution:** Check Python is installed and script has correct path

### **Issue: Cursor not reading rules**
**Solution:** Check your module's rule structure:

```bash
# Check which mode your module uses:
if [ -d ".cursor" ]; then
    echo "Module uses .cursor/ folder"
    echo "Rules should be in: .cursor/master-orchestrator.md"
    ls -la .cursor/master-orchestrator.md
else
    echo "Module uses .cursorrules file"
    echo "Rules should be in: .cursorrules"
    ls -la .cursorrules
fi
```

If rules file missing, re-run setup from QUICK_START.md.

### **Issue: Mode not working as expected**
**Solution:** Check AGENT_MODE setting in the correct location:
```bash
# Check which mode your module uses:
if [ -d ".cursor" ]; then
    grep "AGENT_MODE:" .cursor/master-orchestrator.md
else
    grep "AGENT_MODE:" .cursorrules
fi
```

---

## 🎯 Summary

**Simple 3-Step Process:**

1. **Attach** `QUICK_START.md` to Cursor chat (from root)
2. **Select** skills and mode
3. **Code** - system handles the rest!

No manual configuration, no complex setup, fully automated! 🚀

---

**Last Updated:** January 28, 2026  
**System Version:** 2.0  
**Status:** Production Ready ✅
