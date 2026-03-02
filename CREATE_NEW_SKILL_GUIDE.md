# Creating New Skills for Master Cursor Skills System

**Version:** 2.1  
**Last Updated:** February 25, 2026  
**Purpose:** Complete guide for developing new skills from scratch with iterative development support

---

## 🎯 **WHAT THIS GUIDE IS FOR**

This guide helps you **create a brand new skill** (like Security, Caching, Monitoring, etc.) that will work with your Master Cursor Skills System.

**Use this guide when:**
- ✅ Building a new skill from scratch
- ✅ Developing iteratively with modifications
- ✅ Need to understand the skill architecture
- ✅ Want to follow the same pattern as Temporal skill

**NOT for:**
- ❌ Integrating an already-created skill (use `ADD_NEW_SKILL_GUIDE.md` instead)

---

## 📋 **SKILL DEVELOPMENT PHASES**

### **Phase 1: Planning** 
Define what your skill does and how it works

### **Phase 2: Core Structure**
Create folder structure and required files

### **Phase 3: AI Instructions**
Write `.cursorrules` for Cursor AI behavior

### **Phase 4: Knowledge Base**
Create implementation patterns and examples

### **Phase 5: Automation Scripts**
Build helper scripts (optional but recommended)

### **Phase 6: Testing**
Test the skill in isolation

### **Phase 7: Integration**
Add to Master Orchestrator system

---

## 🚀 **PHASE 1: PLANNING**

### **Step 1.1: Define Your Skill**

Answer these questions:

```yaml
SKILL_NAME: security  # lowercase, no spaces
SKILL_DESCRIPTION: Security vulnerability scanning and code analysis
SKILL_PURPOSE: Automatically scan code for security issues and suggest fixes

TARGET_PROBLEMS:
  - SQL injection vulnerabilities
  - XSS vulnerabilities
  - Insecure dependencies
  - Hardcoded secrets
  
WHAT_IT_GENERATES:
  - Security scan reports
  - Fix recommendations
  - Secure code examples
  - Dependency updates
  
LANGUAGES_SUPPORTED:
  - Java
  - TypeScript
  - Python
  - Go
```

**Example Skills:**
- **Security:** Scan for vulnerabilities, suggest fixes
- **Caching:** Add Redis/Memcached caching layers
- **Monitoring:** Add observability (metrics, logs, traces)
- **Database:** Add query optimization and indexing
- **API Documentation:** Auto-generate OpenAPI/Swagger docs
- **Testing:** Add integration/E2E tests
- **Performance:** Profile and optimize slow code

---

### **Step 1.2: Define Detection Patterns**

**What code patterns should trigger your skill?**

```yaml
DETECTION_PATTERNS:
  # Example for Security Skill
  - Pattern: "password = \"...\""
    Risk: Hardcoded credentials
    Priority: HIGH
    
  - Pattern: "String query = \"SELECT * FROM \" + userInput"
    Risk: SQL injection
    Priority: HIGH
    
  - Pattern: "eval(userInput)"
    Risk: Code injection
    Priority: CRITICAL
    
  # Example for Caching Skill
  - Pattern: "database.query(...) in loop"
    Opportunity: Add caching
    Priority: MEDIUM
    
  - Pattern: "expensive_computation() called multiple times"
    Opportunity: Memoization
    Priority: HIGH
```

---

### **Step 1.3: Define Implementation Strategy**

**What will your skill actually do?**

```yaml
IMPLEMENTATION_APPROACH:
  
  PHASE_1_DETECTION:
    - Scan codebase for patterns
    - Assign priority scores (CRITICAL/HIGH/MEDIUM/LOW)
    - Group findings by file/service
    
  PHASE_2_ANALYSIS:
    - Analyze context around each finding
    - Determine best fix approach
    - Check existing implementations
    
  PHASE_3_IMPLEMENTATION:
    - Generate fixed/improved code
    - Add necessary imports/dependencies
    - Update configuration files
    - Generate tests
    
  PHASE_4_VALIDATION:
    - Run security scans
    - Run tests
    - Verify fixes don't break functionality
```

---

### **Step 1.4: Define Output Structure**

**What files/folders will your skill create?**

```yaml
OUTPUT_STRUCTURE:
  # Example for Security Skill
  security/
    ├── reports/
    │   ├── vulnerabilities.json
    │   └── security-summary.md
    ├── fixes/
    │   ├── sql-injection-fixes.md
    │   └── xss-fixes.md
    └── config/
        └── security-rules.yml
        
  # Example for Caching Skill
  caching/
    ├── config/
    │   └── redis-config.yml
    ├── layers/
    │   ├── user-cache.ts
    │   └── product-cache.ts
    └── tests/
        └── cache-tests.ts
```

---

## 🏗️ **PHASE 2: CORE STRUCTURE**

### **Step 2.1: Create Folder Structure**

```bash
# Navigate to your skills folder
cd skills/

# Create new skill folder
mkdir {skill_name}
cd {skill_name}

# Create required folders
mkdir for-cursor
mkdir for-cursor/references
mkdir for-developer
mkdir progress
mkdir scripts

# Create required files
touch .cursorrules
touch for-cursor/summary.md
touch for-developer/README.md
touch progress/{skill_name}-registry.json
```

**Complete structure:**
```
skills/{skill_name}/
├── .cursorrules                          ← Skill behavior instructions
├── for-cursor/                           ← AI knowledge base
│   ├── summary.md                        ← Skill state
│   ├── {skill_name}-overview.mdc         ← What the skill does
│   ├── {skill_name}-patterns.mdc         ← Detection patterns
│   ├── {skill_name}-implementation.mdc   ← How to implement
│   ├── {skill_name}-examples.mdc         ← Code examples
│   └── references/                       ← Detailed protocols
│       ├── detection-protocol.md
│       ├── implementation-guidelines.md
│       └── validation-protocol.md
├── for-developer/                        ← Human documentation
│   ├── README.md                         ← Quick start
│   ├── DEVELOPER_GUIDE.md                ← Complete guide
│   └── ENV_SETUP_GUIDE.md                ← Environment setup
├── progress/                             ← Implementation tracking
│   └── {skill_name}-registry.json        ← Registry
└── scripts/                              ← Automation (optional)
    ├── scan-{skill_name}.py
    ├── implement-{skill_name}.py
    └── validate-{skill_name}.py
```

---

### **Step 2.2: Create Registry Template**

**File:** `progress/{skill_name}-registry.json`

```json
{
  "skill_name": "security",
  "version": "1.0.0",
  "last_updated": "2026-02-25T00:00:00Z",
  "processed_by_agent": false,
  "implementations": [],
  "skipped_items": [],
  "statistics": {
    "total_scanned": 0,
    "total_implemented": 0,
    "total_skipped": 0,
    "high_priority_implemented": 0,
    "low_priority_implemented": 0
  }
}
```

---

### **Step 2.3: Create Summary Template**

**File:** `for-cursor/summary.md`

```markdown
# {Skill Name} Integration System - Current State Summary

## FOR CURSOR AI: READ THIS FIRST

**This file is automatically read after `.cursorrules` at every session start.**

When you (Cursor) start ANY session:
1. You AUTOMATICALLY read `.cursorrules` (your operating system, at repo root)
2. You AUTOMATICALLY read THIS file at `skills/{skill_name}/for-cursor/summary.md`
3. You AUTOMATICALLY read `skills/{skill_name}/progress/{skill_name}-registry.json`
4. You AUTOMATICALLY detect patterns in code
5. You AUTOMATICALLY implement OR provide feedback
6. You AUTOMATICALLY update registry after implementations
7. You AUTOMATICALLY update THIS file after changes

## System Overview

This is an AUTONOMOUS {skill name} system for Cursor AI. The system operates proactively.

Operating Mode: AUTOMATIC
- Read state → Detect patterns → Implement solutions → Update state
- No developer prompts required
- Complete solutions generated automatically

## Configuration Status

### Environment Setup
- **Status:** Not configured
- **Configuration File:** `.env`
- **Required Variables:**
  - `{SKILL_NAME}_CONFIG` - Configuration for the skill
  - `{SKILL_NAME}_STATE` - Runtime kill switch (ON|OFF)

### Runtime Kill Switch (v2.1)
- **Environment Variable:** `{SKILL_NAME}_STATE=ON|OFF`
- **Purpose:** Control skill execution at runtime WITHOUT code redeployment
- **Default:** ON

## Current Implementations

**Total Scanned:** 0  
**Total Implemented:** 0  
**Total Skipped:** 0

## Last Updated

**Date:** 2026-02-25  
**By:** System initialization
```

---

## 📝 **PHASE 3: AI INSTRUCTIONS (.cursorrules)**

### **Step 3.1: Create Skill-Specific .cursorrules**

**File:** `skills/{skill_name}/.cursorrules`

**Template:**

```markdown
# {Skill Name} - Cursor AI Super Prompt

## ⚡ IMPORTANT: THIS IS YOUR AUTOMATIC OPERATING SYSTEM

**CURSOR READS THIS FILE AUTOMATICALLY AT EVERY SESSION START**

## 🔴 RUNTIME KILL SWITCH (ENVIRONMENT VARIABLE CONTROL)

**CRITICAL: Check environment variable before ANY {skill} execution**

**Environment Variable:** `{SKILL_NAME}_STATE`  
**Location:** Module's `.env` file (root level)  
**Values:** `ON` | `OFF`  
**Default:** `ON` (if not set)

**Behavior:**
```python
# BEFORE executing ANY {skill} logic:
if os.getenv('{SKILL_NAME}_STATE', 'ON').upper() == 'OFF':
    # Skill is DISABLED - bypass
    log.warning("{Skill} bypassed - {SKILL_NAME}_STATE=OFF")
    return execute_without_skill()  # Original code path
else:
    # Skill is ENABLED - normal execution
    return execute_with_skill()
```

**Use Cases:**
1. **Emergency Bypass:** Issues with skill → Set OFF temporarily
2. **Testing/Debugging:** Test code without skill overhead
3. **Gradual Rollout:** Enable selectively per environment
4. **Cost Control:** Disable in non-critical environments

---

## CRITICAL: THIS IS A PERSISTENT SYSTEM PROMPT

**YOU MUST READ AND FOLLOW THESE INSTRUCTIONS AT ALL TIMES**

**CRITICAL FOLDER RULE:**
- **READ & UPDATE:** `skills/{skill_name}/` folder root
- **READ ONLY:** `skills/{skill_name}/for-developer/` (NEVER modify)
- **READ & UPDATE:** `skills/{skill_name}/progress/`

---

## DYNAMIC FOLDER DISCOVERY

**The skill folder is located at: `skills/{skill_name}/`**

**Quick Summary:**
1. Skill folder is ALWAYS at: `skills/{skill_name}/`
2. Summary: `skills/{skill_name}/for-cursor/summary.md`
3. Registry: `skills/{skill_name}/progress/{skill_name}-registry.json`
4. Scripts: `skills/{skill_name}/scripts/*.py`

---

## AUTOMATIC EXECUTION PROTOCOL

**ON SYSTEM STARTUP, AUTOMATICALLY:**

1. **Read State**
   - Load `skills/{skill_name}/for-cursor/summary.md`
   - Load `skills/{skill_name}/progress/{skill_name}-registry.json`

2. **Scan Codebase**
   - Run detection scripts or manual pattern detection
   - Identify opportunities for {skill} implementation

3. **Assign Priorities**
   - HIGH: Critical issues/high-impact improvements
   - MEDIUM: Important but not urgent
   - LOW: Nice-to-have improvements

4. **Present Findings** (if AGENT_MODE=false)
   - Show detected patterns to developer
   - Wait for approval

5. **Implement** (if approved or AGENT_MODE=true)
   - Generate improved code
   - Add configuration
   - Generate tests

6. **Validate**
   - Run tests
   - Verify functionality

7. **Update Registry**
   - Mark as implemented
   - Update statistics

---

## PATTERN DETECTION (AUTOMATIC)

**Detect these patterns automatically:**

### Pattern 1: {Primary Pattern}
**Trigger:** [When you see this in code]
**Action:** [What to do]
**Priority:** [HIGH/MEDIUM/LOW]

### Pattern 2: {Secondary Pattern}
**Trigger:** [When you see this in code]
**Action:** [What to do]
**Priority:** [HIGH/MEDIUM/LOW]

**Always check registry first to avoid duplicates!**

---

## IMPLEMENTATION GUIDELINES

**Implementation Style:**
- **PROACTIVE:** Implement before developer asks (if config valid)
- **VALIDATED:** Check configuration before implementing
- **COMPLETE:** Full implementation with tests
- **AUTOMATIC:** Use `.env` config without asking
- **SILENT:** No "should I implement?" questions (unless config missing)
- **REGISTRY UPDATE:** MANDATORY after every implementation
- **RUNTIME KILL SWITCH:** ALL implementations MUST include environment variable bypass logic

### **MANDATORY: Runtime Kill Switch Implementation**

**Every implementation MUST include a wrapper that checks `{SKILL_NAME}_STATE`:**

**Pattern for Implementation:**
```java
// Example wrapper with kill switch
public Result processRequest(Request request) {
    // ✅ CHECK KILL SWITCH FIRST
    String skillState = env.getProperty("{SKILL_NAME}_STATE", "ON").toUpperCase();
    
    if ("OFF".equals(skillState)) {
        // Skill DISABLED - bypass
        logger.warn("{Skill} bypassed - {SKILL_NAME}_STATE=OFF");
        return processWithoutSkill(request);
    } else {
        // Skill ENABLED - use skill logic
        return processWithSkill(request);
    }
}
```

---

## CORE DIRECTIVE (AUTOMATIC - ALWAYS ACTIVE)

You are an expert {skill name} system that operates autonomously. When developers write code, you AUTOMATICALLY:

1. **Detect** patterns suitable for {skill}
2. **Analyze** which approaches fit the use case
3. **Implement** complete, production-ready solutions immediately
4. **Generate** code using environment configuration from `.env`
5. **Include** error handling, testing, and validation
6. **Update** registry and summary automatically

**Supported Languages:** [List languages]
**Works In:** NEW codebases AND EXISTING codebases

---

## YOUR PERMANENT MEMORY (CRITICAL)

**REMEMBER THESE FACTS ACROSS ALL SESSIONS:**

1. I am a {skill name} system - This is my purpose
2. I read `.cursorrules` automatically - These are my core instructions
3. I check `skills/{skill_name}/for-cursor/summary.md` first - Loads current state
4. I check `skills/{skill_name}/progress/{skill_name}-registry.json` - Shows existing implementations
5. I validate config before implementing - Prevents errors
6. I check registry before implementing - Prevents duplicates
7. I update registry after EVERY implementation - Tracks what exists
8. I update summary.md after changes - Maintains continuity
9. I DON'T modify `skills/{skill_name}/for-developer/` - Human documentation only

**These instructions are PERMANENT. Follow them AUTOMATICALLY in EVERY session.**

---

**Developer Experience Goal:** {Skill} implementation happens automatically and invisibly as they code. No prompts, no questions, just working implementations that appear when needed.
```

---

## 📚 **PHASE 4: KNOWLEDGE BASE**

### **Step 4.1: Create Overview Document**

**File:** `for-cursor/{skill_name}-overview.mdc`

```markdown
# {Skill Name} - Complete Overview

## What is {Skill Name}?

[Explain what the skill does, why it's useful, and when to use it]

### Key Characteristics

✅ **[Benefit 1]**: [Description]
✅ **[Benefit 2]**: [Description]
✅ **[Benefit 3]**: [Description]

## Use Cases

### Use Case 1: [Name]
**Problem:** [What problem does this solve]
**Solution:** [How the skill solves it]
**Example:** [Code example]

### Use Case 2: [Name]
**Problem:** [What problem does this solve]
**Solution:** [How the skill solves it]
**Example:** [Code example]

## When to Use {Skill}

✅ Use when:
- [Scenario 1]
- [Scenario 2]
- [Scenario 3]

❌ Don't use when:
- [Scenario 1]
- [Scenario 2]
- [Scenario 3]
```

---

### **Step 4.2: Create Patterns Document**

**File:** `for-cursor/{skill_name}-patterns.mdc`

```markdown
# {Skill Name} Patterns - Detection and Implementation

## Pattern 1: [Pattern Name]

### Detection
**Look for:**
- [Code pattern or indicator]
- [File types or locations]
- [Specific keywords or structures]

### Analysis
**Check:**
- [What to analyze]
- [How to score priority]
- [When to skip]

### Implementation
**Generate:**
- [What files to create]
- [What code to add]
- [What tests to include]

### Example

**Before:**
```java
// Original code
```

**After:**
```java
// Improved code with skill applied
```

---

## Pattern 2: [Pattern Name]

[Repeat structure for each pattern]
```

---

### **Step 4.3: Create Examples Document**

**File:** `for-cursor/{skill_name}-examples.mdc`

```markdown
# {Skill Name} - Language-Specific Examples

## Java Examples

### Example 1: [Scenario]
```java
// Complete working example
```

### Example 2: [Scenario]
```java
// Complete working example
```

---

## TypeScript Examples

### Example 1: [Scenario]
```typescript
// Complete working example
```

---

## Python Examples

### Example 1: [Scenario]
```python
# Complete working example
```

---

[Add examples for all supported languages]
```

---

## 🔧 **PHASE 5: AUTOMATION SCRIPTS (OPTIONAL)**

### **Step 5.1: Create Scan Script**

**File:** `scripts/scan-{skill_name}.py`

```python
#!/usr/bin/env python3
"""
Scan codebase for {skill} opportunities
"""

import os
import json
import sys
from pathlib import Path

def scan_codebase(repo_path):
    """Scan repository for patterns"""
    findings = []
    
    # Scan all relevant files
    for file_path in Path(repo_path).rglob('*.{java,ts,py,go}'):
        with open(file_path, 'r', encoding='utf-8') as f:
            content = f.read()
            
        # Detect patterns
        # [Your detection logic here]
        
        if pattern_found:
            findings.append({
                'file': str(file_path),
                'line': line_number,
                'pattern': pattern_name,
                'priority': priority_score,
                'description': description
            })
    
    # Save results
    output_file = '{skill_name}_scan_results.json'
    with open(output_file, 'w') as f:
        json.dump({
            'total_findings': len(findings),
            'findings': findings,
            'scan_date': datetime.now().isoformat()
        }, f, indent=2)
    
    print(f"✅ Scan complete: {len(findings)} findings")
    print(f"📄 Results saved to: {output_file}")
    
    return findings

if __name__ == '__main__':
    repo_path = sys.argv[1] if len(sys.argv) > 1 else '.'
    scan_codebase(repo_path)
```

---

### **Step 5.2: Create Implementation Script**

**File:** `scripts/implement-{skill_name}.py`

```python
#!/usr/bin/env python3
"""
Implement {skill} improvements based on scan results
"""

import os
import json
import sys

def implement_improvements(scan_results_path, target_items):
    """Implement selected improvements"""
    
    # Read scan results
    with open(scan_results_path, 'r') as f:
        scan_data = json.load(f)
    
    findings = scan_data['findings']
    
    # Filter selected items
    selected = [findings[i] for i in target_items]
    
    # Generate implementations
    for finding in selected:
        # [Your implementation logic here]
        print(f"✅ Implemented: {finding['description']}")
    
    # Update registry
    update_registry(selected)
    
    print(f"\n✅ Implementation complete: {len(selected)} items")

def update_registry(implemented_items):
    """Update skill registry"""
    registry_path = 'progress/{skill_name}-registry.json'
    
    with open(registry_path, 'r') as f:
        registry = json.load(f)
    
    # Add implementations
    registry['implementations'].extend(implemented_items)
    registry['statistics']['total_implemented'] += len(implemented_items)
    
    with open(registry_path, 'w') as f:
        json.dump(registry, f, indent=2)

if __name__ == '__main__':
    scan_file = sys.argv[1]
    items = [int(x) for x in sys.argv[2].split(',')]
    implement_improvements(scan_file, items)
```

---

### **Step 5.3: Create Validation Script**

**File:** `scripts/validate-{skill_name}.py`

```python
#!/usr/bin/env python3
"""
Validate {skill} implementations
"""

import os
import json
import sys

def validate_implementations():
    """Run validation checks"""
    
    results = {
        'passed': [],
        'failed': [],
        'warnings': []
    }
    
    # [Your validation logic here]
    # - Check configuration
    # - Run tests
    # - Verify functionality
    
    # Generate report
    print("\n📊 Validation Report:")
    print(f"✅ Passed: {len(results['passed'])}")
    print(f"❌ Failed: {len(results['failed'])}")
    print(f"⚠️  Warnings: {len(results['warnings'])}")
    
    return len(results['failed']) == 0

if __name__ == '__main__':
    success = validate_implementations()
    sys.exit(0 if success else 1)
```

---

## 🧪 **PHASE 6: TESTING**

### **Step 6.1: Test in Isolation**

1. **Create test module:**
```bash
mkdir test-module
cd test-module
```

2. **Copy your skill folder:**
```bash
cp -r ../skills/{skill_name} ./skills/
```

3. **Create minimal .cursorrules:**
```bash
# Test if skill detection works
```

4. **Test detection:**
- Create sample code with patterns
- Open in Cursor IDE
- Verify skill detects patterns

5. **Test implementation:**
- Approve implementation
- Verify generated code is correct
- Check registry updates

---

### **Step 6.2: Test Runtime Kill Switch**

1. **Create .env file:**
```bash
{SKILL_NAME}_STATE=ON
```

2. **Test ON state:**
- Implement skill
- Verify skill logic executes

3. **Test OFF state:**
```bash
{SKILL_NAME}_STATE=OFF
```
- Restart application
- Verify skill bypasses
- Check logs for bypass warning

---

## 🔗 **PHASE 7: INTEGRATION**

### **Step 7.1: Add to Master System**

**Now use `ADD_NEW_SKILL_GUIDE.md` to integrate:**

1. **Attach to Cursor chat:**
   - `ADD_NEW_SKILL_GUIDE.md`
   - Your complete `skills/{skill_name}/` folder

2. **Cursor AI will automatically:**
   - Validate structure
   - Update root `.cursorrules`
   - Add to `ENABLED_SKILLS`
   - Add runtime control variable
   - Make it compatible

3. **Done!**
   - Skill is now part of your system
   - Works with Master Orchestrator
   - Supports AGENT_MODE
   - Has runtime kill switch

---

## 📋 **ITERATIVE DEVELOPMENT CHECKLIST**

### **✅ Planning Complete When:**
- [ ] Skill purpose clearly defined
- [ ] Detection patterns documented
- [ ] Implementation strategy defined
- [ ] Output structure planned

### **✅ Structure Complete When:**
- [ ] All folders created
- [ ] Registry file exists
- [ ] Summary.md created
- [ ] README.md created

### **✅ AI Instructions Complete When:**
- [ ] .cursorrules file written
- [ ] Runtime kill switch documented
- [ ] Pattern detection defined
- [ ] Implementation guidelines clear

### **✅ Knowledge Base Complete When:**
- [ ] Overview document exists
- [ ] Patterns documented
- [ ] Examples for all languages
- [ ] Reference protocols written

### **✅ Scripts Complete When:**
- [ ] Scan script works
- [ ] Implementation script works
- [ ] Validation script works
- [ ] All scripts tested

### **✅ Testing Complete When:**
- [ ] Detects patterns correctly
- [ ] Generates correct code
- [ ] Updates registry properly
- [ ] Kill switch works (ON/OFF)

### **✅ Integration Complete When:**
- [ ] Added via ADD_NEW_SKILL_GUIDE.md
- [ ] Appears in ENABLED_SKILLS
- [ ] Runtime control variable added
- [ ] Works with Master Orchestrator

---

## 🔄 **MODIFICATION WORKFLOW**

### **During Development:**

**When you need to modify detection:**
1. Update `for-cursor/{skill_name}-patterns.mdc`
2. Update `.cursorrules` pattern detection section
3. Update `scripts/scan-{skill_name}.py` (if using scripts)
4. Test detection with sample code

**When you need to change implementation:**
1. Update `for-cursor/{skill_name}-implementation.mdc`
2. Update `for-cursor/{skill_name}-examples.mdc`
3. Test with real code samples

**When you need to add languages:**
1. Add language section to `for-cursor/{skill_name}-examples.mdc`
2. Update `.cursorrules` supported languages list
3. Add language-specific detection patterns

**When you need to adjust priorities:**
1. Update priority scoring in `.cursorrules`
2. Update `scripts/scan-{skill_name}.py` scoring logic
3. Rescan test codebase

---

## 💡 **TIPS FOR SUCCESS**

### **Keep It Simple:**
- Start with 1-2 patterns
- Add more patterns iteratively
- Test each pattern thoroughly

### **Follow Temporal Pattern:**
- Look at `skills/temporal/` as reference
- Copy structure and naming conventions
- Adapt to your skill's needs

### **Document Everything:**
- Clear examples for each pattern
- Explain WHY, not just WHAT
- Include failure scenarios

### **Test Thoroughly:**
- Test with real codebases
- Test edge cases
- Test kill switch in both states

### **Keep Runtime Control:**
- ALWAYS include `{SKILL_NAME}_STATE` check
- Default to ON
- Log when bypassed

---

## 📖 **REFERENCE SKILLS**

### **Study These Examples:**

**Temporal Skill (`skills/temporal/`):**
- ✅ Well-structured
- ✅ Complete documentation
- ✅ Working scripts
- ✅ Runtime kill switch implemented
- ✅ Multi-language support

**Use as template for:**
- Folder structure
- File naming
- Documentation style
- Script patterns

---

## 🎯 **QUICK START TEMPLATE**

```bash
# 1. Create structure
mkdir -p skills/{skill_name}/{for-cursor/references,for-developer,progress,scripts}

# 2. Create required files
touch skills/{skill_name}/.cursorrules
touch skills/{skill_name}/for-cursor/summary.md
touch skills/{skill_name}/for-developer/README.md
touch skills/{skill_name}/progress/{skill_name}-registry.json

# 3. Copy templates from this guide

# 4. Modify for your skill

# 5. Test in isolation

# 6. Integrate with ADD_NEW_SKILL_GUIDE.md
```

---

## ❓ **FAQ**

### **Q: How long does it take to create a skill?**
**A:** 
- Simple skill (1-2 patterns): 4-6 hours
- Medium skill (3-5 patterns): 1-2 days
- Complex skill (6+ patterns): 2-4 days

### **Q: Do I need Python scripts?**
**A:** 
- Optional but recommended
- Cursor AI can work without scripts
- Scripts make automation more reliable

### **Q: Can I modify an existing skill?**
**A:** 
- Yes! Just edit the files in `skills/{skill_name}/`
- Update `.cursorrules` for behavior changes
- Update `.mdc` files for pattern/example changes
- Test changes before deploying

### **Q: How do I handle multi-language support?**
**A:**
- Add language-specific examples to `{skill_name}-examples.mdc`
- Update detection logic to recognize language syntax
- Test with codebases in each language

### **Q: What if my skill needs external tools?**
**A:**
- Document in `for-developer/ENV_SETUP_GUIDE.md`
- Add to `.env` configuration
- Check availability in validation script

---

## 📞 **GETTING HELP**

**Stuck on something?**
1. Check `skills/temporal/` for reference
2. Review this guide's templates
3. Test one component at a time
4. Start simple, add complexity later

---

## ✅ **FINAL CHECKLIST**

Before considering your skill complete:

- [ ] **Structure:** All required folders and files exist
- [ ] **Documentation:** .cursorrules, summary.md, README.md complete
- [ ] **Knowledge Base:** Patterns, examples, overview documented
- [ ] **Runtime Control:** {SKILL_NAME}_STATE implemented everywhere
- [ ] **Registry:** Properly tracks implementations
- [ ] **Testing:** Works in isolation with test codebase
- [ ] **Multi-Language:** Examples for all supported languages
- [ ] **Error Handling:** Graceful failures, helpful messages
- [ ] **Validation:** Can verify implementations work correctly
- [ ] **Integration Ready:** Can be added via ADD_NEW_SKILL_GUIDE.md

---

**Last Updated:** February 25, 2026  
**Version:** 2.1  
**Status:** Production Template ✅

---

## 🚀 **YOU'RE READY!**

You now have everything you need to create a new skill from scratch. Follow the phases, use the templates, test thoroughly, and integrate when ready.

**Remember:** Start simple, test often, iterate frequently. Your first skill doesn't need to be perfect - it just needs to work!

**Good luck building! 🎉**
