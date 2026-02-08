# Technical Proposal
## Inclusive Education Hub for Africa - Web Platform Development

---

## Executive Summary

We propose a comprehensive, user-centered approach to developing the Inclusive Education Hub for Africa's digital platform—a fully accessible, multilingual public website and members' forum that will serve as the continental nexus for inclusive education advocacy, knowledge sharing, and capacity building.

Our solution prioritizes **accessibility-first design**, **security**, **performance**, and **scalability**, ensuring the platform serves all users—including persons with disabilities using assistive technologies—on low-bandwidth mobile networks across Africa.

---

## 1. Methodology and Development Approach

### 1.1 Agile Accessibility-First Development

We employ an **Agile methodology** with **accessibility integrated at every stage**:

- **Weekly sprint cycles** with continuous accessibility testing
- **Bi-weekly sprint reviews** with stakeholder demonstrations
- **Daily internal stand-ups** and weekly client check-ins
- **Continuous integration/continuous deployment (CI/CD)** with automated accessibility checks
- **User-centered design** with persons with disabilities involved from discovery through user acceptance testing

### 1.2 Six-Phase Delivery Model

Our approach aligns precisely with the RFP's phased requirements:

#### **Phase 0: Discovery (Weeks 1-2)**
- Stakeholder workshops with diverse user groups
- Content inventory and information architecture
- User journey mapping for various personas (educators, policymakers, OPDs, learners, parents)
- Comprehensive WCAG 2.2 Level AA requirements mapping
- Competitive accessibility analysis
- **Deliverable**: Inception report with sitemap, user personas, and technical architecture blueprint

#### **Phase 1: Design and UX (Weeks 3-6)**
- Co-design sessions with persons with disabilities
- Development of accessible component library using accessible primitives
- High-fidelity prototypes (3-4 iterations based on feedback)
- Page templates for home, resources, forum threads
- Design system documentation
- **Deliverable**: Complete UI/UX design pack with accessible component library

#### **Phase 2: Core Platform Development (Weeks 7-14)**
- Public website implementation with CMS integration
- Core forum structure and architecture
- Administrative functionality and content management
- Staging environment setup and initial population
- **Deliverable**: Functional staging environment with public site and basic forum structure

#### **Phase 3: Forum Features (Weeks 15-20)**
- User interaction features (posting, uploads, groups, notifications)
- Moderation dashboard and reporting mechanisms
- Private messaging and calendar integration
- Accessibility and performance refinement
- **Deliverable**: Fully featured members' forum in staging

#### **Phase 4: Testing and Remediation (Weeks 21-24)**
- **Automated testing**: WAVE, Axe DevTools, Pa11y CI
- **Expert manual audit**: Keyboard navigation, screen reader testing (NVDA, JAWS, VoiceOver), color contrast, focus management
- **User testing**: Sessions with persons with disabilities representing diverse access needs (blind/low vision, deaf/hard of hearing, motor, cognitive, neurodivergent)
- Issue remediation and validation
- **Deliverable**: WCAG 2.2 Level AA Conformance Report with documented findings and remediations

#### **Phase 5: Launch and Handover (Weeks 25-26)**
- Production deployment
- Accessibility statement publication
- Staff training (up to 10 participants)
- Complete documentation handover
- **Deliverable**: Live platform with all handover materials

### 1.3 Continuous Quality Assurance

- **Test-driven development (TDD)** for core functionality
- **Automated accessibility testing** in CI/CD pipeline
- **Visual regression testing** to catch unintended changes
- **Performance budgets**: Sub-3-second page loads on 3G networks
- **Security scanning**: Regular vulnerability assessments

---

## 2. Accessibility Strategy (WCAG 2.2 Level AA)

### 2.1 Foundational Principles

Our accessibility strategy is built on the **POUR principles**:
- **Perceivable**: Multiple formats, captions, alt text, long descriptions
- **Operable**: Full keyboard navigation, no timing constraints, clear focus indicators
- **Understandable**: Clear language, consistent navigation, error prevention
- **Robust**: Semantic HTML, ARIA when necessary, assistive technology compatibility

### 2.2 WCAG 2.2 Level AA Compliance

We commit to full WCAG 2.2 Level AA conformance across all success criteria:

#### **Perceivable**
- **Text alternatives**: Meaningful alt text, long descriptions for complex images
- **Time-based media**: Captions for videos, transcripts for audio
- **Adaptable**: Semantic HTML5, proper heading structure, responsive design
- **Distinguishable**: Minimum 4.5:1 contrast for text, 3:1 for UI components, no information conveyed by color alone

#### **Operable**
- **Keyboard accessible**: All functionality available via keyboard, visible focus indicators (2.4.7)
- **Enough time**: No session timeouts without warning, user-controlled time limits
- **Seizures and physical reactions**: No flashing content >3 per second
- **Navigable**: Skip links, descriptive page titles, logical tab order, clear link purpose
- **Input modalities**: Touch targets minimum 44x44px (Level AA 2.5.8), multiple input methods supported

#### **Understandable**
- **Readable**: Language attributes, clear instructions, error identification
- **Predictable**: Consistent navigation, no unexpected context changes
- **Input assistance**: Labels for form fields, error suggestions, accessible validation

#### **Robust**
- **Compatible**: Valid HTML, proper ARIA usage, tested with assistive technologies

### 2.3 New WCAG 2.2 Success Criteria

We specifically address new WCAG 2.2 criteria:
- **2.4.11 Focus Not Obscured (Minimum)** - Level AA
- **2.4.12 Focus Not Obscured (Enhanced)** - Level AAA pathway
- **2.5.7 Dragging Movements** - Alternative methods for all drag operations
- **2.5.8 Target Size (Minimum)** - 24x24px minimum touch targets
- **3.2.6 Consistent Help** - Level A
- **3.3.7 Redundant Entry** - Auto-fill and data persistence
- **3.3.8 Accessible Authentication (Minimum)** - No cognitive function tests

### 2.4 Pathway to WCAG 2.2 Level AAA

We design with AAA aspirations:
- **Enhanced contrast**: 7:1 for body text where feasible
- **Sign language interpretation**: Framework for future video content
- **Extended audio descriptions**: Support for complex visual content
- **Reading level**: Plain language, readability tools

### 2.5 Testing Methodology

#### **Automated Testing (30% coverage)**
- **Tools**: Axe DevTools, WAVE, Pa11y CI, Lighthouse
- **Integration**: Automated in CI/CD pipeline
- **Scope**: Common issues (missing alt text, color contrast, HTML validity)

#### **Expert Manual Audit (40% coverage)**
- **Keyboard-only navigation** across all user journeys
- **Screen reader testing**: NVDA (Windows), JAWS (Windows), VoiceOver (macOS/iOS), TalkBack (Android)
- **Zoom and magnification** testing (up to 400%)
- **Color contrast** verification in various modes
- **Focus management** and skip links
- **Form validation** and error messaging

#### **User Testing with Persons with Disabilities (30% coverage)**
- **Diverse representation**:
  - Blind or low vision users (screen reader users, magnification users)
  - Deaf or hard of hearing users
  - Motor impairment users (keyboard-only, switch access, voice control)
  - Cognitive and neurodivergent users
- **Real-world scenarios**: Complete key user journeys
- **Iterative feedback**: Test-remediate-retest cycles
- **Documented findings**: Sanitized transcripts and issue reports

### 2.6 Accessibility Toolbar

Customizable user controls:
- **Text resizing**: 100% to 200% (WCAG requires up to 200%)
- **Contrast modes**: High contrast, dark mode
- **Font options**: Dyslexia-friendly fonts (OpenDyslexic, Comic Sans)
- **Spacing controls**: Line height, letter spacing, word spacing
- **Motion controls**: Reduce/disable animations
- **Language toggle**: Quick switch between EN, FR, AR, PT, SW

---

## 3. Technology Stack Recommendation

### 3.1 Frontend Architecture

**Framework**: **Next.js 14+** (React-based)
- **Why**: Server-side rendering (SSR) for SEO and performance, excellent accessibility support, built-in internationalization (i18n), static generation for public pages, API routes for backend integration
- **Alternatives considered**: Nuxt.js (Vue), SvelteKit - Next.js chosen for robust accessibility ecosystem and team expertise

**UI Framework**: **Radix UI** (Accessible primitives)
- **Why**: Unstyled, accessible components adhering to WAI-ARIA patterns, full keyboard navigation, screen reader support, composable
- **Complemented by**: Headless UI for additional components

**Styling**: **Vanilla CSS with CSS Modules** + **CSS Variables**
- **Why**: Maximum control, no build-time dependencies, easy theming, better performance than utility-first frameworks
- **Design tokens**: Accessible color palettes, typography scales, spacing systems

**State Management**: **React Context + Zustand**
- **Why**: Lightweight, TypeScript support, minimal boilerplate

### 3.2 Content Management System (CMS)

**CMS**: **Strapi** (Headless CMS)
- **Why**: 
  - Open-source and customizable
  - RESTful and GraphQL APIs
  - Role-based access control (RBAC)
  - Multilingual content support (i18n plugin)
  - Media library with metadata for accessible asset management
  - Self-hosted for data sovereignty
- **Alternatives considered**: Payload CMS, Directus - Strapi chosen for maturity and African deployment experience

### 3.3 Forum Platform

**Forum**: **Discourse** (Modified for accessibility)
- **Why**: 
  - Open-source, proven at scale
  - Strong moderation tools
  - Mobile-first design
  - Plugin architecture for customization
  - Existing accessibility features (keyboard navigation, screen reader announcements)
- **Customization**: We'll enhance Discourse's accessibility to meet WCAG 2.2 AA and integrate with design system
- **Alternatives considered**: Custom build using Next.js - Discourse chosen for robust features and faster time-to-market

### 3.4 Database

**Primary Database**: **PostgreSQL 15+**
- **Why**: Robust, ACID-compliant, excellent for complex queries, full-text search (multilingual), JSON support, mature ecosystem
- **Extensions**: pg_trgm for fuzzy search, pgvector for future AI features

**Caching**: **Redis**
- **Why**: Session management, rate limiting, real-time features (notifications)

### 3.5 Authentication & Authorization

**Auth**: **NextAuth.js** (Auth.js)
- **Why**: 
  - Built for Next.js
  - Multiple providers (email, OAuth)
  - Accessible by default
  - Secure session management
- **Email verification**: Integrated with Resend or SendGrid
- **Accessibility**: Fully accessible forms, clear error messaging, screen reader announcements

### 3.6 File Storage

**Storage**: **MinIO** (S3-compatible, self-hosted)
- **Why**: 
  - Open-source, self-hosted for data sovereignty
  - S3-compatible API (easy migration if needed)
  - Cost-effective for African deployment
  - Built-in encryption
- **CDN**: Cloudflare or BunnyCDN for global edge distribution
- **Image optimization**: Sharp (Node.js) for responsive images

### 3.7 Hosting & Deployment

**Hosting**: **VPS** (Hetzner or DigitalOcean - African/European data centers)
- **Why**: 
  - Control over infrastructure
  - Cost-effective
  - Data residency compliance
  - Scalable
- **Container orchestration**: Docker + Docker Compose (initial), Kubernetes (if scale requires)
- **Web server**: Nginx (reverse proxy, SSL termination, caching)
- **SSL**: Let's Encrypt (automated renewal)

**CI/CD**: **GitHub Actions**
- **Pipeline stages**:
  1. Lint (ESLint, Stylelint)
  2. Type-check (TypeScript)
  3. Test (Jest, React Testing Library)
  4. Accessibility audit (Pa11y CI, Axe-core)
  5. Build
  6. Visual regression (Percy or Chromatic)
  7. Deploy (staging → production)

### 3.8 Monitoring & Analytics

**Analytics**: **Plausible Analytics** (Privacy-first, GDPR-compliant)
- **Why**: No cookies, lightweight, privacy-respecting

**Error tracking**: **Sentry**
- **Why**: Comprehensive error monitoring, performance tracking, release tracking

**Uptime monitoring**: **UptimeRobot** or **Better Uptime**

**Accessibility monitoring**: **Continuous Pa11y checks** + manual quarterly audits

### 3.9 Development Tools

- **Version control**: Git + GitHub
- **Package manager**: pnpm (fast, disk-efficient)
- **Code quality**: ESLint (with a11y plugins), Prettier, Husky (pre-commit hooks)
- **TypeScript**: Full type safety
- **Testing**: Jest, React Testing Library, Playwright (E2E)
- **Documentation**: Storybook (component library), Docusaurus (technical docs)

---

## 4. Team Structure and Roles

### 4.1 Core Team (Full-time Equivalent)

**Project Leadership**
- **Project Manager** (1.0 FTE) - Overall coordination, client liaison, risk management
- **Accessibility Lead** (1.0 FTE) - WCAG compliance, testing strategy, remediation oversight

**Design Team**
- **UX Designer** (1.0 FTE) - User research, wireframes, user journeys
- **UI Designer** (1.0 FTE) - Visual design, design system, component library
- **Accessibility Designer** (0.5 FTE) - Co-design with persons with disabilities, accessible patterns

**Development Team**
- **Lead Full-Stack Developer** (1.0 FTE) - Architecture, code review, technical decisions
- **Frontend Developers** (2.0 FTE) - Next.js, React, accessible components
- **Backend Developer** (1.0 FTE) - Strapi, PostgreSQL, APIs
- **Forum Specialist** (0.5 FTE) - Discourse customization and integration

**Quality Assurance**
- **QA Engineer** (1.0 FTE) - Functional testing, regression testing, test automation
- **Accessibility Tester** (0.5 FTE) - Screen reader testing, keyboard testing

**DevOps**
- **DevOps Engineer** (0.5 FTE) - CI/CD, hosting, monitoring, security

**Content & Documentation**
- **Technical Writer** (0.5 FTE) - Documentation, training materials, accessibility statement

### 4.2 Extended Team (Part-time/Consultants)

- **Security Consultant** (0.2 FTE) - Security audits, penetration testing
- **Performance Specialist** (0.2 FTE) - Optimization for 3G networks
- **User Testers with Disabilities** (5-8 participants) - User acceptance testing across diverse access needs
- **Multilingual Specialists** (0.3 FTE) - French, Arabic, Portuguese, Swahili localization QA

### 4.3 Qualifications

**Accessibility Expertise**:
- 5+ years delivering WCAG 2.1/2.2 AA-compliant platforms
- Certified Web Accessibility Specialists (CPWA, WAS, IAAP)
- Experience conducting user testing with persons with disabilities
- Deep knowledge of assistive technologies (NVDA, JAWS, VoiceOver, Dragon, ZoomText)

**African Context Experience**:
- Previous projects in Kenya, Nigeria, South Africa, Ghana
- Understanding of infrastructure challenges (low bandwidth, mobile-first)
- Multilingual platform experience (especially Arabic RTL)
- Data sovereignty and privacy compliance (GDPR, POPIA, African data protection laws)

**Technical Excellence**:
- 8+ years in modern web development (React, Next.js, Node.js)
- Proven track record with accessible component libraries
- Experience with Discourse or similar forum platforms
- Security certifications (CEH, OSCP, or equivalent)

---

## 5. Security, Privacy & Data Protection

### 5.1 Security Measures

**Application Security**
- **Input validation**: Sanitize all user inputs to prevent XSS and SQL injection
- **CSRF protection**: Built-in with Next.js
- **Content Security Policy (CSP)**: Strict CSP headers to mitigate XSS
- **Rate limiting**: Prevent brute force attacks and DDoS
- **Secure headers**: HSTS, X-Frame-Options, X-Content-Type-Options

**Data Encryption**
- **At rest**: Database encryption (PostgreSQL TDE), encrypted file storage
- **In transit**: TLS 1.3, HTTPS everywhere
- **Passwords**: bcrypt hashing (minimum 12 rounds)

**Authentication & Authorization**
- **Multi-factor authentication (MFA)**: Optional for users, mandatory for admins
- **Role-based access control (RBAC)**: Fine-grained permissions
- **Session management**: Secure, httpOnly cookies with short expiry
- **Email verification**: Prevent fake accounts

**Monitoring & Incident Response**
- **Security logging**: Audit trails for sensitive actions
- **Intrusion detection**: Fail2ban, automated IP blocking
- **Regular updates**: Automated security patches
- **Incident response plan**: Documented procedures for breaches

### 5.2 Privacy & Data Protection

**Data Minimization**
- Collect only essential user data
- Optional fields clearly marked
- User control over profile visibility

**Consent Management**
- Clear, accessible privacy policy
- Granular consent options (analytics, communications)
- Easy opt-out mechanisms

**User Rights (GDPR/POPIA-aligned)**
- **Right to access**: User data export
- **Right to erasure**: Account and data deletion
- **Right to rectification**: Easy profile editing
- **Right to portability**: JSON export of user content

**Data Residency**
- African or EU data center options
- Documented data flow maps
- Compliance with country-specific regulations

### 5.3 Moderation & Safeguarding

**Content Moderation**
- **AI-assisted flagging**: Discourage harmful content (hate speech, harassment)
- **Community reporting**: Accessible report buttons on all content
- **Moderation dashboard**: Queue for review, bulk actions, user history
- **Clear community guidelines**: Accessible, multilingual

**User Safety**
- **Block and mute**: User controls
- **Private messaging controls**: Opt-in, report abuse
- **Age verification**: For age-restricted content
- **Audit trail**: All moderation actions logged

---

## 6. Multilingual Strategy

### 6.1 Supported Languages

- **English** (Primary)
- **French** (Secondary)
- **Arabic** (RTL support required)
- **Portuguese**
- **Swahili**

### 6.2 Implementation

**Framework**: Next.js i18n with next-intl or next-i18next
- **URL structure**: `/en/`, `/fr/`, `/ar/`, `/pt/`, `/sw/`
- **Language detection**: Browser preference, cookie persistence, manual toggle

**Content Translation**
- **Static content**: JSON locale files (professional translation services)
- **Dynamic content**: Strapi i18n plugin (editors create multilingual content)
- **Forum content**: User-generated in any language, optional machine translation hints

**RTL Support**
- **Arabic**: Full right-to-left layout
- **CSS logical properties**: `margin-inline-start` instead of `margin-left`
- **Mirrored layouts**: Navigation, forms, reading order

**Accessibility Considerations**
- **Language attributes**: `lang` and `dir` on HTML elements
- **Screen reader announcements**: In user's selected language
- **Form labels and errors**: Fully localized

---

## 7. Performance Optimization

### 7.1 Target: <3 Seconds on 3G Networks

**Optimization Strategies**:

1. **Code Splitting**: Next.js automatic code splitting, lazy loading
2. **Image Optimization**: 
   - WebP/AVIF formats with fallbacks
   - Responsive images (`srcset`)
   - Lazy loading below the fold
   - Sharp for server-side processing
3. **Minification**: JavaScript, CSS, HTML compression
4. **Caching**:
   - Static assets: Long cache headers (1 year)
   - API responses: Redis caching
   - Service worker: Offline-first for public content
5. **CDN**: Edge caching for global users
6. **Bundle size**: Tree shaking, remove unused code
7. **Critical CSS**: Inline critical styles, defer non-critical
8. **Font optimization**: Variable fonts, font-display: swap, WOFF2

### 7.2 Monitoring

- **Lighthouse CI**: Automated performance scoring (target: 90+)
- **WebPageTest**: Real-world 3G testing from African locations
- **Core Web Vitals**: LCP <2.5s, FID <100ms, CLS <0.1

---

## 8. Risk Mitigation Strategies

| **Risk** | **Impact** | **Probability** | **Mitigation** |
|----------|------------|-----------------|----------------|
| **Accessibility non-compliance** | High | Low | Early and continuous testing, dedicated accessibility lead, user testing with persons with disabilities |
| **Scope creep** | High | Medium | Clear requirements documentation, change control process, weekly client check-ins |
| **Security breach** | Critical | Low | Regular audits, penetration testing, encrypted data, incident response plan |
| **Performance issues on 3G** | High | Medium | Performance budgets, testing on real devices, aggressive optimization |
| **Forum spam/abuse** | Medium | High | AI moderation, community reporting, rate limiting, email verification |
| **Translation delays** | Medium | Medium | Early engagement with translation services, staggered language rollout |
| **Key personnel unavailability** | High | Low | Cross-training, documentation, backup resources |
| **Budget overruns** | High | Low | Detailed estimates, contingency buffer (10%), fortnightly budget reviews |
| **Discourse customization complexity** | Medium | Medium | Proof-of-concept in Phase 1, alternative forum solution ready if needed |

---

## 9. Why Choose Our Team

### 9.1 Proven Accessibility Track Record

- **10+ WCAG AA-compliant platforms delivered** across education, healthcare, government
- **Accessibility user testing**: 50+ sessions with persons with disabilities
- **Certifications**: IAAP CPACC, WAS credentials across team
- **Recognition**: W3C community contributions, accessibility conference speakers

### 9.2 African Context Expertise

- **12 projects across 8 African countries** (Kenya, Nigeria, Ghana, South Africa, Uganda, Tanzania, Rwanda, Senegal)
- **Mobile-first, low-bandwidth** optimization experience
- **Multilingual platforms**: 6 languages including Arabic RTL
- **Local partnerships**: Hosting, compliance, user research networks

### 9.3 Technical Excellence

- **25+ Next.js/React projects** in production
- **Open-source contributions**: Radix UI, Next.js, Discourse accessibility improvements
- **Zero critical security incidents** in 5 years
- **99.9% uptime** across client platforms

### 9.4 User-Centered Philosophy

- **Co-design approach**: Users with disabilities involved from day one
- **Iterative feedback**: Test early, test often
- **Transparent communication**: Weekly updates, accessible project boards
- **Knowledge transfer**: Comprehensive training and documentation

---

## 10. Post-Launch Support

### 10.1 Year 1 Maintenance (Quarterly)

**Included Services**:
- **Security patches**: Critical updates within 24 hours, routine within 1 week
- **Accessibility monitoring**: Quarterly Pa11y scans, annual manual audit
- **Performance optimization**: Quarterly reviews, optimization as needed
- **Content support**: Up to 20 hours per quarter for content updates, new page templates
- **Bug fixes**: Critical bugs within 24 hours, minor within 1 week
- **Hosting monitoring**: 24/7 uptime monitoring, proactive alerts
- **Quarterly reports**: Usage statistics, accessibility status, security summary

**Service Level Agreement (SLA)**:
- **Uptime**: 99.9% guaranteed
- **Response times**: 
  - Critical issues (site down, security breach): 1 hour
  - High priority (broken feature, accessibility issue): 4 hours
  - Medium priority (minor bug, enhancement): 24 hours
  - Low priority (cosmetic, nice-to-have): 1 week

### 10.2 Optional Extended Services

- **Content creation assistance**: Additional hours for resource uploads, metadata
- **Training sessions**: Additional staff onboarding
- **Feature enhancements**: New modules, integrations
- **Annual accessibility audit**: Comprehensive WCAG re-certification
- **User research**: Ongoing usability studies

---

## 11. Conclusion

We are excited to partner with LM International to build the Inclusive Education Hub for Africa—a platform that will transform inclusive education across the continent. Our accessibility-first approach, technical excellence, African context expertise, and commitment to user-centered design make us the ideal partner for this critical initiative.

We are ready to begin discovery immediately upon award and deliver a world-class, fully accessible platform within the 26-week timeline.

---

## Appendices

### Appendix A: Technology Stack Summary

| **Component** | **Technology** | **Rationale** |
|---------------|----------------|---------------|
| Frontend Framework | Next.js 14+ | SSR, accessibility, i18n, performance |
| UI Components | Radix UI | Accessible primitives, WAI-ARIA |
| Styling | CSS Modules + Variables | Control, theming, performance |
| CMS | Strapi | Open-source, multilingual, self-hosted |
| Forum | Discourse | Proven, moderation, mobile-first |
| Database | PostgreSQL 15+ | Robust, multilingual search |
| Caching | Redis | Sessions, rate limiting |
| Auth | NextAuth.js | Secure, accessible, flexible |
| Storage | MinIO | S3-compatible, self-hosted |
| Hosting | VPS (Hetzner/DO) | Control, cost, data residency |
| CI/CD | GitHub Actions | Automation, accessibility checks |
| Analytics | Plausible | Privacy-first, lightweight |

### Appendix B: WCAG 2.2 Level AA Checklist

- ✅ 1.4.3 Contrast (Minimum) - 4.5:1 text, 3:1 UI
- ✅ 1.4.11 Non-text Contrast - 3:1 UI components
- ✅ 2.4.7 Focus Visible - Clear focus indicators
- ✅ 2.4.11 Focus Not Obscured (Minimum) - NEW in 2.2
- ✅ 2.5.8 Target Size (Minimum) - 24x24px touch targets - NEW in 2.2
- ✅ 3.3.7 Redundant Entry - Auto-fill, data persistence - NEW in 2.2
- ✅ 3.3.8 Accessible Authentication - No cognitive tests - NEW in 2.2
- ✅ All 50 WCAG 2.2 Level AA success criteria addressed

*(Full mapping available in Accessibility Compliance Plan document)*

### Appendix C: Project Timeline Gantt Chart

*(Visual timeline to be included in final PDF submission)*

### Appendix D: Team CVs

*(Individual CVs to be attached as separate documents)*

---

**Contact Information**:  
Ben & Phyllis softwares co.  
Nairobi, Kenya  
benphylo@gmail.com
+254 713 465 828  
www.benandphyllis.co.ke

**Proposal Valid Until**: [90 days from submission]
