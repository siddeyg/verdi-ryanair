# Documentation Index - verdi-ryanair

Welcome to the verdi-ryanair project documentation. This index provides an overview of all available documentation files and guides you to the right resource for your needs.

---

## Quick Start

**New to the project?** Start here:
1. 📖 Read [README.md](README.md) for basic setup
2. 🤖 Review [claude.md](claude.md) for quick project overview
3. 📚 Dive into [DOCUMENTATION.md](DOCUMENTATION.md) for comprehensive details

**Need to fix bugs?** Go here:
1. 🔍 Read [SECURITY_ANALYSIS.md](SECURITY_ANALYSIS.md) to understand issues
2. 🔧 Apply patches from [BUG_PATCHES.md](BUG_PATCHES.md)

**German speakers?** Read:
1. 🇩🇪 [ARTIKEL_DE.md](ARTIKEL_DE.md) - Detailed German article about the project

---

## Documentation Files

### 1. README.md
**Purpose:** Basic project setup and getting started guide
**Audience:** All users
**Language:** English
**Length:** Short (~200 words)

**Contents:**
- Quick installation instructions
- How to run development server
- How to build for production
- Deployment instructions

**When to use:**
- Setting up the project for the first time
- Quick reference for common commands
- Checking basic requirements

---

### 2. claude.md
**Purpose:** Concise project overview optimized for AI assistants
**Audience:** AI assistants (Claude, GPT, etc.) and developers wanting quick reference
**Language:** English
**Length:** Medium (~1,500 words)

**Contents:**
- Quick summary of project purpose and tech stack
- Architecture overview
- Component structure
- Critical security vulnerabilities
- Common development tasks
- Code patterns to follow
- File locations reference
- AI assistant guidance

**When to use:**
- Training AI assistants on the project
- Getting a quick understanding of the codebase
- Looking up file locations or patterns
- Checking for known issues before making changes

---

### 3. DOCUMENTATION.md
**Purpose:** Comprehensive technical documentation
**Audience:** Developers, maintainers
**Language:** English
**Length:** Long (~6,000 words)

**Contents:**
- Detailed project overview
- Complete technology stack breakdown
- Architecture and design patterns
- Full project structure explanation
- Component documentation (all 17 components)
- Pages and routing details
- Design system (tokens, colors, typography, breakpoints)
- Build and deployment process
- Development guide
- Dependencies analysis
- Configuration files
- Campaign content details

**When to use:**
- Understanding the complete architecture
- Learning how components work
- Modifying the design system
- Adding new features
- Onboarding new developers
- Understanding the campaign message

**Table of Contents:**
1. Project Overview
2. Technology Stack
3. Architecture
4. Project Structure
5. Components
6. Pages & Routing
7. Design System
8. Build & Deployment
9. Development Guide
10. Dependencies
11. Configuration

---

### 4. SECURITY_ANALYSIS.md
**Purpose:** Security and code quality analysis
**Audience:** Developers, security engineers, project maintainers
**Language:** English
**Length:** Long (~5,000 words)

**Contents:**
- Executive summary
- 20 identified issues across 4 severity levels:
  - 🔴 Critical: 4 issues
  - 🟠 High: 4 issues
  - 🟡 Medium: 6 issues
  - 🟢 Low: 6 issues
- Detailed analysis of each issue
- Impact assessments
- Exploitation scenarios
- Recommendations for fixes
- Remediation priority timeline
- Tools for ongoing security

**Critical Issues Covered:**
1. Vulnerable XML parser (xmldom) - 4 CVEs
2. No input validation on RSS feed
3. Unsafe data rendering (XSS risk)
4. Outdated dependencies

**When to use:**
- Before deploying to production
- Planning security improvements
- Conducting security audit
- Understanding project vulnerabilities
- Prioritizing bug fixes

---

### 5. BUG_PATCHES.md
**Purpose:** Complete patches and fixes for all identified bugs
**Audience:** Developers implementing fixes
**Language:** English (code + explanations)
**Length:** Very Long (~7,000 words)

**Contents:**
- 9 detailed patches with complete code
- Critical patches:
  - Replace xmldom with fast-xml-parser
  - Add input validation and error handling
  - Sanitize RSS content
  - Add external link security
- High priority patches:
  - Add PropTypes
  - Fix anonymous exports
  - Add error boundary
- Medium priority patches:
  - Fix string replacement bug
  - Fix data duplication
- Dependency update instructions
- Testing checklist
- Rollback instructions

**When to use:**
- Implementing security fixes
- Fixing identified bugs
- Updating dependencies
- Testing patches
- Learning how to fix similar issues

**Patch Categories:**
1. Critical Patches (Security)
2. High Priority Patches (Code Quality)
3. Medium Priority Patches (Bugs)
4. Dependency Updates

---

### 6. ARTIKEL_DE.md
**Purpose:** Comprehensive German article about the project
**Audience:** German-speaking readers, campaign organizers, union members
**Language:** German
**Length:** Long (~2,000 words)

**Contents:**
- Introduction to the campaign
- Technical background and architecture
- Design and user experience
- Campaign goals and messaging
- Security analysis and recommendations
- Future development potential
- Conclusion

**When to use:**
- Understanding the campaign context in German
- Sharing technical details with German stakeholders
- Learning about the union organizing context
- Documentation for German-speaking contributors

---

### 7. DOCS_INDEX.md
**Purpose:** This file - navigation guide for all documentation
**Audience:** All users
**Language:** English
**Length:** Medium (~1,000 words)

**When to use:**
- Finding the right documentation file
- Understanding what each document covers
- Planning what to read

---

## Documentation by Use Case

### I want to...

#### Set up the project
→ Start with **README.md**

#### Understand the project quickly
→ Read **claude.md**

#### Learn the architecture in detail
→ Read **DOCUMENTATION.md**

#### Fix security vulnerabilities
1. Read **SECURITY_ANALYSIS.md**
2. Apply patches from **BUG_PATCHES.md**

#### Add a new feature
1. Read **DOCUMENTATION.md** (sections 5-9)
2. Check **claude.md** for patterns
3. Review **SECURITY_ANALYSIS.md** for security considerations

#### Upgrade dependencies
1. Read **SECURITY_ANALYSIS.md** (section on outdated dependencies)
2. Follow **BUG_PATCHES.md** (Dependency Updates section)

#### Understand the campaign (in German)
→ Read **ARTIKEL_DE.md**

#### Train an AI assistant
→ Provide **claude.md**

#### Conduct security audit
→ Read **SECURITY_ANALYSIS.md**

#### Onboard new developer
1. **README.md** - Setup
2. **claude.md** - Overview
3. **DOCUMENTATION.md** - Deep dive
4. **SECURITY_ANALYSIS.md** - Known issues

---

## Documentation by Audience

### Developers
**Essential:**
- README.md
- DOCUMENTATION.md
- claude.md

**Important:**
- SECURITY_ANALYSIS.md
- BUG_PATCHES.md

**Optional:**
- ARTIKEL_DE.md (if German-speaking)

### Security Engineers
**Essential:**
- SECURITY_ANALYSIS.md
- BUG_PATCHES.md

**Important:**
- DOCUMENTATION.md (Architecture section)
- claude.md (Critical Information section)

### Project Managers
**Essential:**
- claude.md (Quick Summary)
- SECURITY_ANALYSIS.md (Executive Summary)

**Optional:**
- DOCUMENTATION.md (Project Overview)
- ARTIKEL_DE.md

### Campaign Organizers / Union Members
**Essential:**
- ARTIKEL_DE.md (German)

**Optional:**
- DOCUMENTATION.md (Campaign Content section)

### AI Assistants
**Essential:**
- claude.md

**Important:**
- SECURITY_ANALYSIS.md
- BUG_PATCHES.md

**Reference:**
- DOCUMENTATION.md

---

## Documentation Statistics

### Total Documentation
- **7 files**
- **~22,000 words total**
- **5 English files**
- **1 German file**
- **1 Bilingual file (this index)**

### File Sizes
1. BUG_PATCHES.md: ~7,000 words (largest)
2. DOCUMENTATION.md: ~6,000 words
3. SECURITY_ANALYSIS.md: ~5,000 words
4. ARTIKEL_DE.md: ~2,000 words
5. claude.md: ~1,500 words
6. DOCS_INDEX.md: ~1,000 words (this file)
7. README.md: ~200 words (smallest)

### Coverage
- ✅ Setup and installation
- ✅ Architecture and design
- ✅ Component documentation
- ✅ Security analysis
- ✅ Bug fixes and patches
- ✅ Campaign context
- ✅ German language documentation
- ✅ AI assistant optimization

---

## Contributing to Documentation

### Documentation Standards

**Language:**
- Technical docs: English
- Campaign content: German or bilingual
- Code comments: English

**Format:**
- Markdown (.md)
- Clear headings and sections
- Table of contents for long documents
- Code examples with syntax highlighting
- Links to related documents

**Structure:**
- Start with summary/overview
- Organize by topic or severity
- Include practical examples
- End with actionable recommendations

### Adding New Documentation

When creating new documentation:

1. **Choose appropriate filename:**
   - Technical: UPPERCASE.md
   - Guides: Title-Case.md
   - Language suffix: _DE.md, _FR.md

2. **Add to this index:**
   - Update file list
   - Add to use case sections
   - Add to audience sections
   - Update statistics

3. **Cross-reference:**
   - Link from related docs
   - Update claude.md if relevant
   - Add to README.md if needed

4. **Follow patterns:**
   - Similar structure to existing docs
   - Consistent heading levels
   - Clear navigation

---

## Document Maintenance

### Last Updated
- All documentation created: November 2025
- Based on project state: 2018-2019
- Next review recommended: Before any major updates

### Update Triggers
Update documentation when:
- ✅ Dependencies are upgraded
- ✅ New security issues are found
- ✅ Architecture changes significantly
- ✅ New features are added
- ✅ Bug patches are applied

### Ownership
Documentation maintained by: Project contributors
Original author: Gustav Pursche
License: MIT (same as project)

---

## Additional Resources

### External Links
- **GitHub Repository:** https://github.com/gustavpursche/verdi-ryanair.git
- **ver.di Website:** https://www.verdi.de
- **ver.di Aviation:** https://verkehr.verdi.de
- **Campaign Facebook:** https://www.facebook.com/Verdi-Cabin-Crew-United-Germany-475233959645901/

### Related Documentation
- Next.js 7 docs: https://nextjs.org/docs (archived)
- React 16 docs: https://legacy.reactjs.org/docs
- styled-jsx: https://github.com/vercel/styled-jsx

### Security Resources
- npm audit: https://docs.npmjs.com/cli/v8/commands/npm-audit
- OWASP Top 10: https://owasp.org/www-project-top-ten/
- CVE Database: https://cve.mitre.org/

---

## Quick Command Reference

```bash
# Setup
npm install

# Development
npm run dev         # Start dev server on :3000

# Build
npm run build       # Build production
npm run export      # Export static site to /dist

# Quality
npm run lint        # Run ESLint
npm audit           # Security audit

# Deployment
# Deploy /dist to static host after npm run export
```

---

## Getting Help

### For Technical Issues
1. Check relevant documentation file (use this index)
2. Search GitHub issues
3. Review SECURITY_ANALYSIS.md for known issues
4. Check BUG_PATCHES.md for fixes

### For Campaign Questions
1. Read ARTIKEL_DE.md (German)
2. Contact ver.di directly
3. Check ver.di website

### For Security Concerns
1. Read SECURITY_ANALYSIS.md immediately
2. Apply critical patches from BUG_PATCHES.md
3. Run `npm audit`
4. Report new vulnerabilities responsibly

---

## Feedback

Documentation improvements welcome! When suggesting changes:
- Be specific about what's unclear
- Suggest concrete improvements
- Note your use case
- Indicate if you're a developer, organizer, etc.

---

Thank you for reading! This documentation was created to help everyone understand and improve the verdi-ryanair campaign website. Whether you're a developer fixing bugs, a security engineer conducting an audit, or a campaign organizer understanding the technical side, we hope this documentation serves you well.

For questions or contributions, please refer to the project repository.
