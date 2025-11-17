# verdi-ryanair - Comprehensive Project Documentation

## Table of Contents
1. [Project Overview](#project-overview)
2. [Technology Stack](#technology-stack)
3. [Architecture](#architecture)
4. [Project Structure](#project-structure)
5. [Components](#components)
6. [Pages & Routing](#pages--routing)
7. [Design System](#design-system)
8. [Build & Deployment](#build--deployment)
9. [Development Guide](#development-guide)
10. [Dependencies](#dependencies)
11. [Configuration](#configuration)

---

## Project Overview

### About
**verdi-ryanair** is a campaign website created by ver.di (Vereinte Dienstleistungsgewerkschaft - United Services Union), Germany's largest service trade union. The website supports organizing efforts for Ryanair cabin crew workers in Germany and across Europe to demand better working conditions, fair wages, and collective bargaining rights.

### Key Information
- **Project Type:** Static Campaign Website
- **License:** MIT
- **Copyright:** 2018 Gustav Pursche
- **Repository:** https://github.com/gustavpursche/verdi-ryanair.git
- **Primary Languages:** Mixed English and German content

### Purpose
The website serves as a digital campaign hub with the following objectives:
- Educate Ryanair cabin crew about their rights
- Present specific demands for improved working conditions
- Showcase political and union support through "guardians"
- Provide calls to action (join ver.di, book meetings)
- Share news updates via RSS feed integration
- Build solidarity through worker testimonials

---

## Technology Stack

### Core Framework
- **Next.js v7.0.2** - React framework for server-side rendering and static site generation
- **React v16.6.3** - JavaScript library for building user interfaces
- **React DOM v16.6.3** - DOM-specific methods for React

### Styling
- **styled-jsx** - CSS-in-JS solution (built into Next.js)
- Custom design tokens system (`tokens.js`)
- Mobile-first responsive design

### Data Fetching
- **isomorphic-fetch v2.2.1** - Universal HTTP requests
- **xmldom v0.1.27** - XML DOM parser
- **xmltojson v1.3.5** - XML to JSON converter for RSS feeds

### Build Tools
- **next-images v1.0.3** - Image import plugin for Next.js

### Code Quality Tools
- **ESLint v5.10.0** - JavaScript linting
- **Prettier v1.15.3** - Code formatting
- **eslint-config-airbnb** - Airbnb's ESLint configuration
- **eslint-plugin-jsx-a11y** - Accessibility linting

### Runtime Environment
- **Node.js v10.11.0** (specified in `.nvmrc`)

---

## Architecture

### Design Pattern
The project follows a **component-based architecture** with the following principles:

1. **Component Isolation**
   - Each component in its own directory
   - Self-contained styles
   - Single responsibility

2. **Static Site Generation**
   - All content baked into HTML at build time
   - No runtime server required
   - SEO-friendly

3. **Mobile-First Responsive Design**
   - Five breakpoint system
   - Progressive enhancement
   - Flexible layouts

4. **Design Token System**
   - Centralized design variables
   - Consistent theming
   - Easy maintenance

### Data Flow
```
RSS Feed (External)
    ↓
withRSS HOC (Fetch at build time)
    ↓
getInitialProps (Next.js)
    ↓
News Component (Render)
    ↓
Static HTML (Export)
```

---

## Project Structure

```
/home/user/verdi-ryanair/
├── components/              # Reusable React components
│   ├── button/             # Button UI component
│   ├── cta/                # Call-to-action sections
│   ├── demands/            # Worker demands display
│   ├── facts/              # Statistical facts component
│   ├── footer/             # Site footer
│   ├── guardians/          # Guardian profiles grid
│   ├── header/             # Site header
│   │   └── navigation/     # Navigation sub-component
│   ├── hero/               # Hero banner
│   ├── layout/             # Global layout wrapper
│   ├── news/               # News feed component
│   ├── quote/              # Quote/testimonial display
│   ├── text/               # Text content sections
│   ├── text-headline/      # Headline component
│   ├── title/              # Section title component
│   └── withRSS/            # HOC for RSS data fetching
│
├── pages/                  # Next.js pages (routes)
│   ├── index.jsx           # Homepage - main campaign page
│   ├── guardians/
│   │   └── index.jsx       # Guardians page
│   └── news/
│       └── index.jsx       # News page
│
├── static/                 # Static assets
│   ├── fonts/              # Custom fonts
│   │   └── novel-display/  # Novel Display font family
│   └── images/             # Images
│       ├── guardians/      # Guardian portrait photos
│       ├── hero.jpg        # Hero banner image
│       └── verdi-logo.svg  # Ver.di logo
│
├── tokens.js               # Design system tokens
├── next.config.js          # Next.js configuration
├── package.json            # Dependencies and scripts
├── .eslintrc.json          # ESLint configuration
├── .prettierrc             # Prettier configuration
├── .nvmrc                  # Node version specification
└── README.md               # Basic project documentation
```

### File Count
- **36 JavaScript/JSX files** (excluding node_modules, .next, dist, .git)
- **17 component directories**
- **3 page routes**

---

## Components

### Component Structure Pattern
Each component follows this consistent structure:
```
component-name/
├── index.jsx       # Component logic and JSX
└── styles.js       # Component styles using styled-jsx
```

### Component Categories

#### 1. Layout Components

**Layout** (`components/layout/index.jsx`)
- Global wrapper for all pages
- Provides base styles and font-face declarations
- Sets up viewport meta tags
- Defines global CSS reset

**Header** (`components/header/index.jsx`)
- Site header with ver.di logo
- Desktop and mobile navigation
- Sticky positioning on scroll

**Navigation** (`components/header/navigation/index.jsx`)
- Internal site navigation
- Links to: Home, Guardians, News
- Responsive menu

**Footer** (`components/footer/index.jsx`)
- External links (ver.di, Facebook)
- Copyright information
- Minimal footer design

#### 2. Content Components

**Hero** (`components/hero/index.jsx`)
- Full-viewport hero banner
- Background image support
- Large title overlay
- Responsive sizing

**Props:**
```javascript
{
  image: String,      // Image path
  title: String,      // Hero title
  children: Node      // Optional child content
}
```

**Text** (`components/text/index.jsx`)
- Article-style text sections
- Responsive width constraints
- Paragraph spacing
- Markdown-like styling

**Quote** (`components/quote/index.jsx`)
- Blockquote component
- Worker testimonials
- Styled quotation marks
- Author attribution support

**Demands** (`components/demands/index.jsx`)
- Displays categorized worker demands
- Three categories:
  1. Economic Conditions
  2. National Law
  3. Codetermination
- Bulleted lists with custom styling

**Facts** (`components/facts/index.jsx`)
- Statistical information display
- Large number emphasis
- Descriptive text
- Grid layout on desktop

**Guardians** (`components/guardians/index.jsx`)
- Grid of guardian profiles
- Portrait images
- Names and roles
- Support quotes
- Responsive grid (1-4 columns)

**Props:**
```javascript
{
  people: Array<{
    name: String,
    role: String,
    quote: String
  }>
}
```

**News** (`components/news/index.jsx`)
- RSS feed news display
- Article list with dates
- Links to full articles
- Loading state handling

**Props:**
```javascript
{
  title: String,
  items: Array<{
    title: Object,
    description: Object,
    link: Object,
    date: String
  }>
}
```

#### 3. UI Components

**Button** (`components/button/index.jsx`)
- Reusable button component
- Customizable colors (blue/yellow)
- Link support
- Hover states

**Props:**
```javascript
{
  href: String,           // Link URL
  children: Node,         // Button text
  colorScheme: String     // 'blue' or 'yellow'
}
```

**CTA** (`components/cta/index.jsx`)
- Call-to-action section
- Image + Title + Button pattern
- Colored background support
- Responsive layout

**Props:**
```javascript
{
  title: String,
  button: String,         // Button text
  image: String,          // Image path
  href: String,           // CTA link
  colorScheme: String     // Background color
}
```

**Title** (`components/title/index.jsx`)
- Section title component
- Consistent typography
- Responsive sizing

**Text Headline** (`components/text-headline/index.jsx`)
- Sub-headline component
- Used within text sections
- Smaller than main titles

#### 4. Higher-Order Components

**withRSS** (`components/withRSS/index.jsx`)
- HOC for RSS feed data fetching
- Fetches and parses XML RSS feeds
- Converts XML to JSON
- Server-side rendering compatible

**Usage:**
```javascript
export default withRSS(
  'https://verkehr.verdi.de/themen/nachrichten/rss',
  Component
);
```

---

## Pages & Routing

### Homepage (`/`)
**File:** `pages/index.jsx`

Comprehensive campaign page with these sections:

1. **Hero Section**
   - "Time for change at Ryanair" message
   - Full-width background image

2. **Introduction**
   - Explanation of organizing efforts
   - Background on Ryanair labor issues

3. **Demands Section**
   - Economic Conditions (wage, leave, sickness pay)
   - National Law compliance
   - Codetermination rights

4. **Call-to-Action #1**
   - "Book a date" meeting scheduler
   - Links to Typeform

5. **Worker Testimonials**
   - Multiple quote components
   - First-person accounts

6. **About ver.di**
   - Union background
   - Strategy explanation
   - International coordination

7. **Call-to-Action #2**
   - Join ver.di membership
   - Links to membership form

8. **Facts & Statistics**
   - 65% pressured on sales
   - 40% stressed about sickness
   - Based on worker surveys

### Guardians Page (`/guardians`)
**File:** `pages/guardians/index.jsx`

Displays **38 prominent supporters** including:

**Politicians:**
- SPD (Social Democratic Party)
- Die Linke (The Left)
- Bündnis 90/Die Grünen (Green Party)
- CDU (Christian Democratic Union)

**Union Leaders:**
- Frank Bsirske (ver.di Federal Chairman)
- Christine Behle (Deputy Federal Chairman)
- Others from various sectors

**Government Officials:**
- Ministers
- City mayors
- Regional representatives

Each guardian has:
- Portrait photograph
- Name and current role
- Quote explaining their support

**Content Language:** Primarily German

### News Page (`/news`)
**File:** `pages/news/index.jsx`

- Fetches RSS feed from: `https://verkehr.verdi.de/themen/nachrichten/rss`
- Displays latest articles
- Shows: Date, Title, Description, Link
- Server-side rendered at build time

---

## Design System

### Design Tokens (`tokens.js`)

#### Colors
```javascript
colors: {
  blue: 'rgb(12, 56, 141)',      // Primary brand color
  yellow: 'rgb(254, 244, 55)',   // Accent color
  white: 'rgb(255, 255, 255)'    // Text/background
}
```

#### Typography
**Font Family:** Novel Display (Custom font)

**Font Weights:**
- SemiBold
- Bold
- Black
- ExtraBlack
- UltraBlack

**Font Files:** Located in `static/fonts/novel-display/`

#### Breakpoints
```javascript
breakpoints: {
  phone: '400px',           // Mobile phones
  tabletPortrait: '767px',  // Tablets (portrait)
  tablet: '820px',          // Tablets (landscape)
  desktop: '1200px',        // Desktop
  desktopWide: '1590px'     // Wide desktop
}
```

#### Media Queries
```javascript
mq: {
  phone: '@media (min-width: 400px)',
  tabletPortrait: '@media (min-width: 767px)',
  tablet: '@media (min-width: 820px)',
  desktop: '@media (min-width: 1200px)',
  desktopWide: '@media (min-width: 1590px)'
}
```

**Approach:** Mobile-first with `min-width` breakpoints

#### Usage Example
```javascript
import { colors, mq } from '../../tokens';

export default css`
  .button {
    background: ${colors.blue};
  }

  ${mq.tablet} {
    .button {
      padding: 20px 40px;
    }
  }
`;
```

---

## Build & Deployment

### Build Process

#### Development Mode
```bash
npm install        # Install dependencies
npm run dev        # Start dev server on http://localhost:3000
```

Features:
- Hot module replacement
- Error overlay
- Fast refresh

#### Production Build
```bash
npm run build      # Build optimized production version
npm start          # Start production server
```

#### Static Export (Primary Deployment Method)
```bash
npm run export     # Build and export to /dist
```

This command:
1. Runs `npm run build`
2. Exports static HTML to `/dist` directory
3. Creates standalone static files
4. Ready for deployment to any static host

### Deployment

**Supported Hosts:**
- Netlify (mentioned in README)
- Vercel
- GitHub Pages
- AWS S3
- Any static file server

**Deployment Steps:**
1. Run `npm run export`
2. Deploy contents of `/dist` directory
3. Configure server to serve `index.html` for routes

### Configuration

**next.config.js:**
```javascript
const withImages = require('next-images');

module.exports = withImages({
  webpack: config => config
});
```

**Purpose:**
- Enables image imports via `require()`
- Minimal webpack customization
- Compatible with static export

---

## Development Guide

### Getting Started

1. **Prerequisites:**
   - Node.js v10.11.0 (use nvm: `nvm use`)
   - npm v6+

2. **Installation:**
   ```bash
   git clone https://github.com/gustavpursche/verdi-ryanair.git
   cd verdi-ryanair
   npm install
   ```

3. **Run Development Server:**
   ```bash
   npm run dev
   ```
   Open http://localhost:3000

4. **Build for Production:**
   ```bash
   npm run export
   ```

### Adding a New Component

1. Create component directory:
   ```bash
   mkdir components/my-component
   ```

2. Create `index.jsx`:
   ```javascript
   import css from 'styled-jsx/css';
   import styles from './styles';

   const MyComponent = ({ title, children }) => (
     <div className="my-component">
       <h2>{title}</h2>
       {children}
       <style jsx>{styles}</style>
     </div>
   );

   export default MyComponent;
   ```

3. Create `styles.js`:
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

### Adding a New Page

1. Create file in `pages/`:
   ```javascript
   // pages/about/index.jsx
   import Layout from '../../components/layout';
   import Header from '../../components/header';
   import Footer from '../../components/footer';

   const AboutPage = () => (
     <Layout>
       <Header />
       <main>
         <h1>About</h1>
       </main>
       <Footer />
     </Layout>
   );

   export default AboutPage;
   ```

2. Page automatically available at `/about`

### Code Style

**ESLint Configuration:**
- Extends Airbnb style guide
- Prettier integration
- JSX accessibility rules

**Run Linter:**
```bash
npm run lint        # Lint and auto-fix
```

**Prettier Settings:**
- Print width: 100 characters
- Single quotes: Yes
- Semicolons: Yes

### Best Practices

1. **Components:**
   - One component per directory
   - Separate styles into `styles.js`
   - Use functional components
   - Destructure props

2. **Styling:**
   - Use design tokens from `tokens.js`
   - Mobile-first approach
   - Scoped styles with styled-jsx

3. **Images:**
   - Place in `static/images/`
   - Import via `require()`
   - Use descriptive filenames

4. **Accessibility:**
   - Use semantic HTML
   - Add alt text to images
   - Ensure keyboard navigation

---

## Dependencies

### Production Dependencies (7)
```json
{
  "isomorphic-fetch": "^2.2.1",    // Universal fetch API
  "next": "^7.0.2",                // React framework
  "next-images": "^1.0.3",         // Image imports
  "react": "^16.6.3",              // UI library
  "react-dom": "^16.6.3",          // React renderer
  "xmldom": "^0.1.27",             // XML parser
  "xmltojson": "^1.3.5"            // XML to JSON
}
```

### Development Dependencies (8)
```json
{
  "eslint": "^5.10.0",
  "eslint-config-airbnb": "^17.1.0",
  "eslint-config-prettier": "^3.3.0",
  "eslint-plugin-import": "^2.14.0",
  "eslint-plugin-jsx-a11y": "^6.1.2",
  "eslint-plugin-prettier": "^3.0.0",
  "eslint-plugin-react": "^7.11.1",
  "prettier": "^1.15.3"
}
```

### Dependency Notes
- **Lightweight footprint** - Only essential dependencies
- **Outdated versions** - Created in 2018, needs updates
- **Security concerns** - Known vulnerabilities in old versions
- **No TypeScript** - Uses plain JavaScript

---

## Configuration

### ESLint (`.eslintrc.json`)
```json
{
  "extends": ["airbnb", "prettier"],
  "plugins": ["prettier"],
  "rules": {
    "react/react-in-jsx-scope": 0,        // Not needed in Next.js
    "react/prop-types": 0,                // PropTypes not enforced
    "jsx-a11y/anchor-is-valid": 0,        // Next.js Link compatibility
    "prettier/prettier": "error"
  },
  "env": {
    "browser": true
  },
  "globals": {
    "document": true,
    "window": true
  }
}
```

### Prettier (`.prettierrc`)
```json
{
  "printWidth": 100,
  "singleQuote": true
}
```

### Git Ignore (`.gitignore`)
```
node_modules/
.DS_Store
npm-debug.log
.next/
dist/
```

### Node Version (`.nvmrc`)
```
10.11.0
```

---

## Campaign Content

### Worker Demands

#### Economic Conditions
- Fair living wage and guaranteed income
- Annual leave
- Seniority pay increases
- Proper sickness leave and sick pay
- Fair allocation of working times and flights

#### National Law
- Employment in line with the law of the country where cabin crew are based
- Equal treatment of all cabin crew

#### Codetermination
- Transparent and comprehensible targets
- End to bullying
- Democratic say in working conditions
- Fair working culture

### Key Statistics
- **65%** of cabin crew feel pressured to meet inflight sales targets
- **40%** feel stressed when calling in sick
- Source: Cabin crew survey

### External Resources
- **Book a meeting:** https://my-ryanair-cabin-crew-job.typeform.com/to/mkOr7o
- **Join ver.di:** https://mitgliedwerden.verdi.de/beitritt/verdi
- **Ver.di website:** https://www.verdi.de
- **Aviation section:** https://verkehr.verdi.de
- **Facebook page:** https://www.facebook.com/Verdi-Cabin-Crew-United-Germany-475233959645901/

---

## Maintenance & Support

### Current Status
- **Last Updated:** 2019 (based on dependency versions)
- **Active Development:** No recent commits
- **Issues:** See SECURITY_ANALYSIS.md

### Recommended Updates
1. Upgrade Next.js to v14+
2. Upgrade React to v18+
3. Replace xmldom with @xmldom/xmldom
4. Add TypeScript
5. Implement testing framework
6. Update all dependencies

### Contributing
This is a campaign website for a specific labor organizing effort. For questions about contributing, contact ver.di directly.

---

## Additional Documentation

- **SECURITY_ANALYSIS.md** - Detailed security and bug analysis
- **BUG_PATCHES.md** - Patches for identified bugs
- **claude.md** - AI assistant project overview
- **ARTIKEL_DE.md** - German article about the project
- **DOCS_INDEX.md** - Documentation index

---

## License

MIT License - Copyright (c) 2018 Gustav Pursche

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
