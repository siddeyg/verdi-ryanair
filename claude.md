# verdi-ryanair - Claude AI Project Overview

This file provides a concise overview of the verdi-ryanair project optimized for AI assistants like Claude.

---

## Quick Summary

**Project Type:** Static campaign website built with Next.js
**Purpose:** Labor organizing campaign for Ryanair cabin crew workers
**Organization:** ver.di (Vereinte Dienstleistungsgewerkschaft - United Services Union, Germany)
**Status:** Legacy project from 2018, needs security updates
**Tech Stack:** Next.js 7, React 16.6, styled-jsx, RSS feed integration

---

## Project Context

This is a digital campaign hub created by ver.di to organize Ryanair cabin crew workers across Europe. The website:
- Presents worker demands for better conditions
- Showcases political support from 38 "guardians" (politicians, union leaders)
- Provides calls-to-action for union membership and meetings
- Displays news via RSS feed integration
- Uses emotional appeals through worker testimonials

The project was created in 2018 and has not been significantly updated since, leading to outdated dependencies and security vulnerabilities.

---

## Architecture Overview

### Build System
- **Framework:** Next.js 7.0.2 (static site generation)
- **Export Target:** Static HTML files in `/dist` directory
- **Deployment:** Any static host (Netlify mentioned)
- **Build Command:** `npm run export`

### Component Structure
```
components/
├── layout/         # Global wrapper, fonts, base styles
├── header/         # Site header with navigation
├── footer/         # Site footer
├── hero/           # Full-viewport banner
├── text/           # Article-style sections
├── quote/          # Worker testimonials
├── demands/        # Categorized demands list
├── facts/          # Statistics display
├── guardians/      # Supporter grid with photos
├── news/           # RSS feed display
├── button/         # Reusable button
├── cta/            # Call-to-action sections
└── withRSS/        # HOC for RSS fetching
```

### Pages (Routes)
- `/` - Homepage (main campaign page)
- `/guardians` - 38 supporter profiles
- `/news` - RSS feed from ver.di

### Design System
**Location:** `tokens.js`
- Colors: Blue (rgb(12, 56, 141)), Yellow (rgb(254, 244, 55)), White
- Font: Novel Display (custom font, 5 weights)
- Breakpoints: 400px, 767px, 820px, 1200px, 1590px (mobile-first)

### Styling Approach
- styled-jsx (CSS-in-JS scoped to components)
- Each component has `index.jsx` and `styles.js`
- Design tokens imported from `tokens.js`

---

## Critical Information for AI Assistants

### Security Vulnerabilities (IMPORTANT)
**Status:** 🔴 HIGH RISK - 20 issues identified

**Critical Issues:**
1. **xmldom@0.1.27** - 4 critical CVEs (XXE, prototype pollution, RCE)
2. **No input validation** on RSS feed data
3. **XSS vulnerability** in RSS content rendering
4. **Outdated dependencies** - Next.js 7, React 16.6 (both from 2018)

**Patches Available:** See `BUG_PATCHES.md` for complete fixes

### RSS Feed Integration
**Implementation:** `components/withRSS/index.jsx`
- Fetches from: `https://verkehr.verdi.de/themen/nachrichten/rss`
- Parsing: xmldom + xmltojson (VULNERABLE - needs replacement)
- Timing: At build time via `getInitialProps`
- Error handling: None (needs adding)

### Data Structure Patterns

**RSS Items:**
```javascript
{
  title: { _text: "Article title" },
  description: { _text: "Description" },
  link: { _text: "https://..." },
  pubDate: "Wed, 01 Jan 2020 12:00:00 +0100"
}
```

**Guardian Objects:**
```javascript
{
  name: "Full Name",
  role: "Position/Title",
  quote: "Support statement"
}
```

---

## Common Development Tasks

### Running the Project
```bash
npm install          # Install dependencies
npm run dev          # Dev server on :3000
npm run export       # Build static site to /dist
npm run lint         # ESLint with auto-fix
```

### Adding a Component
1. Create `components/my-component/index.jsx`
2. Create `components/my-component/styles.js`
3. Import design tokens: `import { colors, mq } from '../../tokens'`
4. Use styled-jsx: `<style jsx>{styles}</style>`

### Adding a Page
1. Create file in `pages/` (e.g., `pages/about/index.jsx`)
2. Wrap in `<Layout>` component
3. Include `<Header>` and `<Footer>`
4. Automatically becomes route (`/about`)

### Modifying Styles
1. All styles in component's `styles.js`
2. Use `css` from `styled-jsx/css`
3. Import and use design tokens
4. Mobile-first media queries from `mq`

---

## File Locations Reference

### Configuration
- `next.config.js` - Next.js config (image plugin)
- `.eslintrc.json` - Linting rules
- `.prettierrc` - Code formatting
- `.nvmrc` - Node version (10.11.0)
- `tokens.js` - Design system

### Key Components
- `components/withRSS/index.jsx` - RSS fetching (SECURITY RISK)
- `components/layout/index.jsx` - Global layout
- `components/header/index.jsx` - Site header
- `components/guardians/index.jsx` - Supporter grid
- `components/news/index.jsx` - News display

### Pages
- `pages/index.jsx` - Homepage
- `pages/guardians/index.jsx` - Guardians page
- `pages/news/index.jsx` - News page (uses withRSS)

### Static Assets
- `static/fonts/novel-display/` - Custom fonts
- `static/images/` - Images
- `static/images/guardians/` - Guardian photos (named as Name_Surname.jpg)

---

## Known Issues

### High Priority
1. **xmldom CVEs** - Replace with fast-xml-parser or @xmldom/xmldom
2. **No error handling** - RSS fetch can crash build
3. **XSS vulnerability** - RSS content not sanitized
4. **No PropTypes** - No runtime type checking

### Medium Priority
5. **Anonymous exports** - Hard to debug
6. **No error boundaries** - Component errors crash app
7. **String replacement bug** - `name.replace(' ', '_')` only replaces first space
8. **Data duplication** - Duplicate quotes in guardians data

### Low Priority
9. **No tests** - No testing infrastructure
10. **Hardcoded URLs** - No config file
11. **No image optimization** - Large bundle sizes
12. **Missing a11y attributes** - Some accessibility gaps

**Full Analysis:** See `SECURITY_ANALYSIS.md`
**Complete Patches:** See `BUG_PATCHES.md`

---

## Content & Campaign Information

### Worker Demands (3 categories)

**Economic Conditions:**
- Fair living wage and guaranteed income
- Annual leave
- Seniority pay
- Proper sickness leave and pay
- Fair allocation of working times

**National Law:**
- Employment in line with the law of country where based
- Equal treatment of all cabin crew

**Codetermination:**
- Transparent targets
- End to bullying
- Democratic say in working conditions
- Fair working culture

### Key Statistics
- 65% feel pressured to meet sales targets
- 40% feel stressed when calling in sick

### External Links
- Book meeting: https://my-ryanair-cabin-crew-job.typeform.com/to/mkOr7o
- Join ver.di: https://mitgliedwerden.verdi.de/beitritt/verdi
- RSS feed: https://verkehr.verdi.de/themen/nachrichten/rss
- Facebook: https://www.facebook.com/Verdi-Cabin-Crew-United-Germany-475233959645901/

### Guardians (38 total)
Mix of German politicians (SPD, Die Linke, Grüne, CDU), union leaders, and government officials. Each has photo, name, role, and quote. Photos in `static/images/guardians/`.

---

## Code Patterns to Follow

### Component Template
```javascript
import css from 'styled-jsx/css';
import PropTypes from 'prop-types';
import styles from './styles';

const MyComponent = ({ title, children }) => (
  <div className="my-component">
    <h2>{title}</h2>
    {children}
    <style jsx>{styles}</style>
  </div>
);

MyComponent.propTypes = {
  title: PropTypes.string.isRequired,
  children: PropTypes.node
};

export default MyComponent;
```

### Styles Template
```javascript
import css from 'styled-jsx/css';
import { colors, mq } from '../../tokens';

export default css`
  .my-component {
    padding: 20px;
    background: ${colors.white};
  }

  ${mq.tablet} {
    .my-component {
      padding: 40px;
    }
  }
`;
```

---

## Important Conventions

### Image Imports
```javascript
// Use require() for images
const image = require('../static/images/hero.jpg');
<img src={image} alt="Description" />
```

### Guardian Photo Naming
Format: `Name_Surname.jpg` (spaces replaced with underscores)
Example: `Peter_Feldmann.jpg`

### Text Content
- Homepage: Mixed English/German
- Guardians page: Primarily German
- News feed: German

### ESLint Rules
- No `react/react-in-jsx-scope` (Next.js handles it)
- No `react/prop-types` (currently, but should add)
- No `jsx-a11y/anchor-is-valid` (Next.js Link compatibility)

---

## Upgrade Path

### Immediate (Security Critical)
1. Replace xmldom with fast-xml-parser
2. Add input validation and error handling
3. Add content sanitization (DOMPurify)
4. Add PropTypes

### Short-term
5. Upgrade to Next.js 9+ (major changes required)
6. Upgrade to React 17+
7. Add error boundaries
8. Fix anonymous exports

### Long-term
9. Migrate to Next.js 13+ (App Router)
10. Migrate to React 18
11. Add TypeScript
12. Add testing framework
13. Implement CSP headers
14. Add CI/CD pipeline

---

## Dependencies to Know

### Production
- `next@7.0.2` - Framework (OUTDATED)
- `react@16.6.3` - UI library (OUTDATED)
- `isomorphic-fetch@2.2.1` - HTTP client
- `xmldom@0.1.27` - XML parser (VULNERABLE)
- `xmltojson@1.3.5` - XML to JSON
- `next-images@1.0.3` - Image imports

### Development
- `eslint` + plugins - Linting
- `prettier` - Formatting

### Recommended Additions
- `prop-types` - Runtime type checking
- `fast-xml-parser` - Safe XML parsing (replace xmldom)
- `isomorphic-dompurify` - Content sanitization

---

## Testing Commands

```bash
# Development
npm run dev              # Start dev server

# Build
npm run build            # Build for production
npm run export           # Export static site

# Quality
npm run lint             # Run ESLint
npm audit                # Check for vulnerabilities
npm outdated             # Check for updates

# Deployment
# Point web server to /dist after running npm run export
```

---

## AI Assistant Guidance

### When Helping with This Project:

**DO:**
- Always check `SECURITY_ANALYSIS.md` before suggesting changes
- Use design tokens from `tokens.js` for all styles
- Add PropTypes to new components
- Follow the component structure pattern (index.jsx + styles.js)
- Use mobile-first media queries from `mq`
- Sanitize any external data (especially RSS feed)
- Add error handling to async operations
- Test build with `npm run export`

**DON'T:**
- Install new dependencies without checking compatibility with Next.js 7
- Suggest upgrading Next.js/React without warning about breaking changes
- Use xmldom (it's vulnerable)
- Render RSS content without sanitization
- Create components without PropTypes
- Use class components (prefer functional)
- Hardcode external URLs (use config)

**SECURITY PRIORITY:**
If asked to modify RSS fetching or display, ALWAYS:
1. Add input validation
2. Add error handling
3. Sanitize content before rendering
4. Validate URLs
5. Add security attributes to external links

---

## Documentation Files

- `DOCUMENTATION.md` - Complete project documentation
- `SECURITY_ANALYSIS.md` - Security and code quality analysis (20 issues)
- `BUG_PATCHES.md` - Patches for all identified bugs
- `claude.md` - This file (AI assistant overview)
- `DOCS_INDEX.md` - Documentation index
- `ARTIKEL_DE.md` - German article about the project
- `README.md` - Basic setup instructions

---

## Quick Reference

### Directory Structure
```
/
├── components/          # 17 React components
├── pages/              # 3 routes (/, /guardians, /news)
├── static/             # Fonts and images
├── tokens.js           # Design system
├── next.config.js      # Next.js config
└── package.json        # Dependencies
```

### Color Palette
```javascript
blue:   rgb(12, 56, 141)    // Primary
yellow: rgb(254, 244, 55)   // Accent
white:  rgb(255, 255, 255)  // Background
```

### Breakpoints
```javascript
400px   // phone
767px   // tabletPortrait
820px   // tablet
1200px  // desktop
1590px  // desktopWide
```

---

## Git & Deployment

### Repository
- GitHub: https://github.com/gustavpursche/verdi-ryanair.git
- License: MIT
- Author: Gustav Pursche

### Deployment Process
1. `npm run export` - Builds to `/dist`
2. Deploy `/dist` contents to static host
3. Mentioned: Netlify (any static host works)

---

## Contact & Support

For questions about:
- **Campaign content:** Contact ver.di directly
- **Technical issues:** See GitHub issues
- **Security concerns:** Apply patches from BUG_PATCHES.md immediately

---

## Last Updated

Documentation created: 2025
Project last updated: ~2019 (based on dependencies)
Node version: 10.11.0 (specified in .nvmrc)

---

This overview is optimized for AI assistants to quickly understand the project structure, identify security concerns, and provide accurate assistance with modifications or bug fixes.
