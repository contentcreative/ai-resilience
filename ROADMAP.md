# AI Resilience Audit - Development Roadmap

**Project**: AI Resilience Audit MVP (ai-proof.ai)  
**Goal**: Build a fully automated funnel system that generates personalized 5-part career strategy reports  
**Status**: 🚧 In Development

---

## 📋 Table of Contents

1. [Phase 0: Project Setup & Infrastructure](#phase-0-project-setup--infrastructure)
2. [Phase 1: Database & Schema Implementation](#phase-1-database--schema-implementation)
3. [Phase 2: Authentication & User Management](#phase-2-authentication--user-management)
4. [Phase 3: Core Funnel - Free Score Feature](#phase-3-core-funnel---free-score-feature)
5. [Phase 4: Payment Integration](#phase-4-payment-integration)
6. [Phase 5: Paid Audit Submission & Processing](#phase-5-paid-audit-submission--processing)
7. [Phase 6: AI Processing & Report Generation](#phase-6-ai-processing--report-generation)
8. [Phase 7: UI/UX Implementation](#phase-7-uiux-implementation)
9. [Phase 8: Upsells & Subscription Management](#phase-8-upsells--subscription-management)
10. [Phase 9: Security & RLS Policies](#phase-9-security--rls-policies)
11. [Phase 10: Testing & Quality Assurance](#phase-10-testing--quality-assurance)
12. [Phase 11: Deployment & Production](#phase-11-deployment--production)
13. [Phase 12: Monitoring & Maintenance](#phase-12-monitoring--maintenance)

---

## Phase 0: Project Setup & Infrastructure

**Status**: 🟡 Partially Complete  
**Estimated Time**: 2-4 hours

### Tasks

- [x] Clone repository and detach from original remote
- [x] Connect to new GitHub repository
- [ ] **Update project name and metadata**
  - [ ] Update `package.json` name and description
  - [ ] Update README.md with project-specific information
  - [ ] Remove boilerplate-specific content
- [ ] **Environment Variables Setup**
  - [ ] Create `.env.example` with all required variables
  - [ ] Document all environment variables needed:
    - [ ] `DATABASE_URL` (Supabase PostgreSQL)
    - [ ] `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`
    - [ ] `CLERK_SECRET_KEY`
    - [ ] `NEXT_PUBLIC_CLERK_SIGN_IN_URL`
    - [ ] `NEXT_PUBLIC_CLERK_SIGN_UP_URL`
    - [ ] `STRIPE_SECRET_KEY`
    - [ ] `STRIPE_WEBHOOK_SECRET`
    - [ ] `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY`
    - [ ] `STRIPE_AUDIT_PRICE_ID` (£39)
    - [ ] `STRIPE_CV_KIT_PRICE_ID` (£99)
    - [ ] `STRIPE_SUBSCRIPTION_PRICE_ID` (£19/mo)
    - [ ] `OPENAI_API_KEY`
    - [ ] `CRON_SECRET` (for cron job security)
- [ ] **Install Missing Dependencies**
  - [ ] Verify `openai` package is installed
  - [ ] Verify all required packages are present
- [ ] **Project Structure Cleanup**
  - [ ] Remove unused boilerplate code
  - [ ] Organize folder structure per PRD requirements

---

## Phase 1: Database & Schema Implementation

**Status**: 🔴 Not Started  
**Estimated Time**: 4-6 hours

### Tasks

- [ ] **Create Database Schema (`/db/schema/audits-schema.ts`)**
  - [ ] Define `users` table with all required fields:
    - [ ] `id` (text, primary key - Clerk userId)
    - [ ] `email` (varchar, unique, not null)
    - [ ] `createdAt` (timestamp, default now)
    - [ ] `hasPurchasedAudit` (boolean, default false)
    - [ ] `unlockedCvKit` (boolean, default false)
    - [ ] `isProSubscriber` (boolean, default false)
    - [ ] `stripeCustomerId` (varchar, nullable)
    - [ ] `stripeSubscriptionId` (varchar, nullable)
  - [ ] Define `audits` table with all required fields:
    - [ ] `id` (uuid, primary key, default random)
    - [ ] `userId` (text, foreign key to users.id)
    - [ ] `status` (varchar, default 'pending_payment')
    - [ ] `riskScore` (numeric, nullable)
    - [ ] `rawTasksInput` (text, nullable)
    - [ ] `rawCvInput` (text, nullable)
    - [ ] `reportContent` (jsonb with TypeScript type)
    - [ ] `paymentId` (varchar, nullable)
    - [ ] `createdAt` (timestamp, default now)
    - [ ] `completedAt` (timestamp, nullable)
  - [ ] Add indexes:
    - [ ] `audits_user_idx` on `userId`
    - [ ] `audits_status_idx` on `status`
- [ ] **Create TypeScript Types**
  - [ ] Define `ReportContent` type interface
  - [ ] Export types from schema file
- [ ] **Update Schema Index**
  - [ ] Update `/db/schema/index.ts` to export new schemas
- [ ] **Generate Migration**
  - [ ] Run `npm run db:generate` to create migration
  - [ ] Review migration SQL
  - [ ] Run `npm run db:migrate` to apply to database
- [ ] **Verify Database Connection**
  - [ ] Test database connection
  - [ ] Verify tables are created correctly
  - [ ] Test basic CRUD operations

---

## Phase 2: Authentication & User Management

**Status**: 🟡 Partially Complete (Clerk is set up)  
**Estimated Time**: 3-4 hours

### Tasks

- [ ] **Clerk Integration Verification**
  - [ ] Verify Clerk middleware is configured correctly
  - [ ] Test sign-up flow
  - [ ] Test sign-in flow
- [ ] **User Sync Mechanism**
  - [ ] Create Clerk webhook handler (`/api/webhooks/clerk`)
  - [ ] OR create server action to sync user on first login
  - [ ] Implement user creation in `users` table on Clerk sign-up
  - [ ] Handle user updates (email changes, etc.)
- [ ] **User Query Utilities**
  - [ ] Create `/db/queries/users.ts` with helper functions:
    - [ ] `getUserById(userId: string)`
    - [ ] `createUser(userId: string, email: string)`
    - [ ] `updateUserPurchaseStatus(userId: string, updates: {...})`
- [ ] **Test User Flow**
  - [ ] Test new user sign-up creates database record
  - [ ] Test existing user login retrieves correct data

---

## Phase 3: Core Funnel - Free Score Feature

**Status**: 🔴 Not Started  
**Estimated Time**: 6-8 hours

### Tasks

- [ ] **Create Server Action (`/actions/audit-actions.ts`)**
  - [ ] Implement `startFreeAudit(jobTitle: string, industry: string)`:
    - [ ] Verify user is authenticated (Clerk)
    - [ ] Check if user exists in DB, create if not
    - [ ] Call OpenAI GPT-4o Mini with simple prompt
    - [ ] Generate generic risk score (0-100)
    - [ ] Create new audit record with:
      - [ ] `status: 'free_score_generated'`
      - [ ] `riskScore: <generated_score>`
    - [ ] Return audit ID and score
- [ ] **OpenAI Integration Setup**
  - [ ] Create `/lib/openai.ts` utility:
    - [ ] Initialize OpenAI client
    - [ ] Create helper function for risk score generation
    - [ ] Implement error handling
- [ ] **Landing Page (`/app/page.tsx`)**
  - [ ] Design hero section with headline
  - [ ] Create free score input form:
    - [ ] Job Title input field
    - [ ] Industry dropdown/input
    - [ ] Submit button (calls `startFreeAudit`)
  - [ ] Handle form submission
  - [ ] Redirect to dashboard on success
- [ ] **Dashboard Page (`/app/dashboard/page.tsx`)**
  - [ ] Display user's exposure score (riskScore)
  - [ ] Show CTA to proceed to paid audit
  - [ ] Link to `/audit/submit`
  - [ ] Display user's audit history (if any)
- [ ] **Test Free Score Flow**
  - [ ] Test unauthenticated user → redirects to sign-in
  - [ ] Test authenticated user → generates score
  - [ ] Verify score is saved to database
  - [ ] Verify dashboard displays score correctly

---

## Phase 4: Payment Integration

**Status**: 🟡 Partially Complete (Stripe is installed)  
**Estimated Time**: 8-10 hours

### Tasks

- [ ] **Stripe Configuration**
  - [ ] Create Stripe products in dashboard:
    - [ ] £39 Audit product
    - [ ] £99 CV Kit product
    - [ ] £19/mo Subscription product
  - [ ] Get Price IDs for each product
  - [ ] Add Price IDs to environment variables
- [ ] **Checkout API Route (`/app/api/checkout/route.ts`)**
  - [ ] Create POST handler:
    - [ ] Verify authentication
    - [ ] Validate request body (auditId, userId, priceId)
    - [ ] Create Stripe Checkout Session:
      - [ ] Set price
      - [ ] Add metadata: `auditId`, `userId`, `productType`
      - [ ] Set success/cancel URLs
    - [ ] Return checkout session URL
  - [ ] Implement error handling
- [ ] **Stripe Webhook Handler (`/app/api/webhooks/stripe/route.ts`)**
  - [ ] Verify Stripe signature header
  - [ ] Handle `checkout.session.completed` event:
    - [ ] Extract metadata (auditId, userId, productType)
    - [ ] If productType === 'audit':
      - [ ] Update `audits` table: `status = 'paid'`
      - [ ] Update `users` table: `hasPurchasedAudit = true`
      - [ ] Save `stripeCustomerId` if new customer
    - [ ] If productType === 'cv_kit':
      - [ ] Update `users` table: `unlockedCvKit = true`
  - [ ] Handle `customer.subscription.created` event:
    - [ ] Update `users` table: `isProSubscriber = true`
    - [ ] Save `stripeSubscriptionId`
  - [ ] Handle `customer.subscription.deleted` event:
    - [ ] Update `users` table: `isProSubscriber = false`
  - [ ] Return 200 status for all handled events
- [ ] **Webhook Testing Setup**
  - [ ] Set up Stripe CLI for local testing
  - [ ] Test webhook events locally
  - [ ] Configure webhook endpoint in Stripe dashboard
- [ ] **Payment Status Utilities**
  - [ ] Create helper functions to check payment status
  - [ ] Create query to get user's purchase history

---

## Phase 5: Paid Audit Submission & Processing

**Status**: 🔴 Not Started  
**Estimated Time**: 6-8 hours

### Tasks

- [ ] **Submit Full Audit Server Action**
  - [ ] Extend `submitFullAudit(tasks: string, cv: string)` in `/actions/audit-actions.ts`:
    - [ ] Verify authentication
    - [ ] Get user's latest audit record
    - [ ] Update audit with:
      - [ ] `rawTasksInput = tasks`
      - [ ] `rawCvInput = cv`
      - [ ] `status = 'pending_payment'`
    - [ ] Call `/api/checkout` to create Stripe session
    - [ ] Redirect user to Stripe Checkout
- [ ] **Audit Submission Page (`/app/audit/submit/page.tsx`)**
  - [ ] Create two-step form:
    - [ ] Step 1: Tasks input (large textarea)
    - [ ] Step 2: CV input (large textarea or file upload)
  - [ ] Form validation
  - [ ] Submit button calls `submitFullAudit`
  - [ ] Loading states during submission
  - [ ] Error handling and display
- [ ] **Audit Query Utilities (`/db/queries/audits.ts`)**
  - [ ] `getAuditById(auditId: string, userId: string)`
  - [ ] `getUserAudits(userId: string)`
  - [ ] `getLatestAuditByUser(userId: string)`
  - [ ] `updateAuditStatus(auditId: string, status: string)`
  - [ ] `updateAuditReport(auditId: string, reportContent: ReportContent)`
- [ ] **Test Submission Flow**
  - [ ] Test form submission
  - [ ] Verify data is saved correctly
  - [ ] Test Stripe checkout redirect
  - [ ] Test webhook updates audit status

---

## Phase 6: AI Processing & Report Generation

**Status**: 🔴 Not Started  
**Estimated Time**: 10-12 hours

### Tasks

- [ ] **Master Prompt Design**
  - [ ] Create comprehensive prompt that generates:
    - [ ] `vulnerabilityMap`: Analysis of AI exposure risks
    - [ ] `collaborationStrategy`: How to work with AI effectively
    - [ ] `curriculum`: Learning path recommendations
    - [ ] `cvRetrofit`: CV optimization suggestions
    - [ ] `futureRoles`: Career path recommendations
  - [ ] Ensure prompt enforces JSON output format
  - [ ] Test prompt with sample inputs
  - [ ] Refine prompt based on output quality
- [ ] **OpenAI Report Generation (`/lib/openai.ts`)**
  - [ ] Create `generateAuditReport(tasks: string, cv: string)` function:
    - [ ] Construct master prompt with user inputs
    - [ ] Call GPT-4o Mini API
    - [ ] Parse JSON response
    - [ ] Validate response structure
    - [ ] Return structured report content
  - [ ] Implement retry logic for API failures
  - [ ] Implement token usage tracking
- [ ] **Cron Job API Route (`/app/api/cron/process-audit/route.ts`)**
  - [ ] Implement security:
    - [ ] Verify `CRON_SECRET` Bearer token
    - [ ] Reject unauthorized requests
  - [ ] Query all audits with `status = 'paid'`
  - [ ] For each audit:
    - [ ] Update status to `'processing'`
    - [ ] Call `generateAuditReport()` with `rawTasksInput` and `rawCvInput`
    - [ ] Save report to `reportContent` field
    - [ ] Update status to `'complete'`
    - [ ] Set `completedAt` timestamp
    - [ ] Handle errors (log, update status appropriately)
  - [ ] Return processing summary
- [ ] **Vercel Cron Configuration**
  - [ ] Create `vercel.json` with cron job schedule:
    - [ ] Set frequency (e.g., every 5 minutes)
    - [ ] Configure endpoint URL
    - [ ] Set `CRON_SECRET` in Vercel environment variables
- [ ] **Error Handling & Retry Logic**
  - [ ] Implement retry mechanism for failed AI calls
  - [ ] Log errors for monitoring
  - [ ] Handle partial failures gracefully
- [ ] **Test AI Processing**
  - [ ] Test with sample data
  - [ ] Verify JSON structure is correct
  - [ ] Test cron job manually
  - [ ] Verify report is saved correctly

---

## Phase 7: UI/UX Implementation

**Status**: 🟡 Partially Complete (UI components exist)  
**Estimated Time**: 12-16 hours

### Tasks

- [ ] **Landing Page (`/app/page.tsx`)**
  - [ ] Design modern, conversion-optimized landing page
  - [ ] Hero section with value proposition
  - [ ] Free score form (job title + industry)
  - [ ] Social proof section
  - [ ] Call-to-action buttons
  - [ ] Responsive design (mobile, tablet, desktop)
- [ ] **Dashboard Page (`/app/dashboard/page.tsx`)**
  - [ ] Display exposure score prominently
  - [ ] Visual score representation (progress bar, gauge, etc.)
  - [ ] CTA to proceed to paid audit
  - [ ] User's audit history list
  - [ ] Navigation to other sections
- [ ] **Audit Submission Page (`/app/audit/submit/page.tsx`)**
  - [ ] Two-step form with progress indicator
  - [ ] Step 1: Daily tasks input
  - [ ] Step 2: CV input (textarea or file upload)
  - [ ] Form validation and error messages
  - [ ] Loading states
  - [ ] Success redirect to checkout
- [ ] **Audit Results Page (`/app/audit/[id]/page.tsx`)**
  - [ ] Fetch audit data by ID
  - [ ] Check user ownership (security)
  - [ ] Status-based rendering:
    - [ ] `pending_payment` or `paid`: Show "Processing" message with progress
    - [ ] `processing`: Show "Generating your report..." message
    - [ ] `complete`: Render full 5-part report:
      - [ ] Vulnerability Map section
      - [ ] Collaboration Strategy section
      - [ ] Curriculum section
      - [ ] CV Retrofit section
      - [ ] Future Roles section
  - [ ] Upsell CTAs (CV Kit, Accelerator subscription)
  - [ ] Download/Share functionality
  - [ ] Beautiful, readable report design
- [ ] **CV Kit Resources Page (`/app/resources/cv-kit/page.tsx`)**
  - [ ] Check `unlockedCvKit` flag
  - [ ] Show access denied if not unlocked
  - [ ] Display downloadable resources
  - [ ] Resource list with download links
- [ ] **Navigation & Layout**
  - [ ] Create main layout with navigation
  - [ ] User menu (profile, settings, sign out)
  - [ ] Protected route wrapper
  - [ ] Loading states and skeletons
- [ ] **Responsive Design**
  - [ ] Mobile-first approach
  - [ ] Tablet optimization
  - [ ] Desktop enhancement
  - [ ] Test on multiple devices
- [ ] **Accessibility**
  - [ ] ARIA labels
  - [ ] Keyboard navigation
  - [ ] Screen reader compatibility
  - [ ] Color contrast compliance

---

## Phase 8: Upsells & Subscription Management

**Status**: 🔴 Not Started  
**Estimated Time**: 6-8 hours

### Tasks

- [ ] **CV Kit Upsell Integration**
  - [ ] Add CV Kit checkout button to audit results page
  - [ ] Create checkout flow for £99 CV Kit
  - [ ] Verify webhook unlocks access
  - [ ] Test unlock mechanism
- [ ] **Subscription Management**
  - [ ] Create subscription checkout flow (£19/mo)
  - [ ] Implement Stripe Customer Portal integration:
    - [ ] Create portal link generation
    - [ ] Add "Manage Subscription" button
    - [ ] Handle subscription cancellation
  - [ ] Update user status on subscription events
- [ ] **Upsell UI Components**
  - [ ] Create upsell cards/components
  - [ ] Add to audit results page
  - [ ] Add to dashboard
  - [ ] Design compelling CTAs
- [ ] **Subscription Benefits Page**
  - [ ] Create `/resources/accelerator` page
  - [ ] Show subscription benefits
  - [ ] Gated content for subscribers
- [ ] **Test Upsell Flows**
  - [ ] Test CV Kit purchase
  - [ ] Test subscription sign-up
  - [ ] Test subscription cancellation
  - [ ] Verify access control works correctly

---

## Phase 9: Security & RLS Policies

**Status**: 🔴 Not Started  
**Estimated Time**: 4-6 hours

### Tasks

- [ ] **Supabase RLS Policies**
  - [ ] Create RLS policy for `users` table:
    - [ ] Users can only SELECT their own record (`id = auth.uid()`)
    - [ ] Users can only UPDATE their own record
    - [ ] Users cannot DELETE records
  - [ ] Create RLS policy for `audits` table:
    - [ ] Users can only SELECT their own audits (`userId = auth.uid()`)
    - [ ] Users can only INSERT audits with their own `userId`
    - [ ] Users can only UPDATE their own audits
    - [ ] Users cannot DELETE audits
  - [ ] Test RLS policies:
    - [ ] Verify users cannot access other users' data
    - [ ] Verify users can access their own data
- [ ] **API Route Security**
  - [ ] Verify all API routes check authentication
  - [ ] Verify webhook signature validation
  - [ ] Verify cron job secret protection
  - [ ] Add rate limiting where appropriate
- [ ] **Input Validation**
  - [ ] Validate all user inputs (Zod schemas)
  - [ ] Sanitize text inputs
  - [ ] Validate file uploads (if implemented)
- [ ] **Environment Variable Security**
  - [ ] Ensure all secrets are server-side only
  - [ ] Verify no secrets in client-side code
  - [ ] Document which variables are public vs private

---

## Phase 10: Testing & Quality Assurance

**Status**: 🔴 Not Started  
**Estimated Time**: 8-10 hours

### Tasks

- [ ] **Unit Tests**
  - [ ] Test database queries
  - [ ] Test server actions
  - [ ] Test utility functions
  - [ ] Test OpenAI integration (mocked)
- [ ] **Integration Tests**
  - [ ] Test complete user flow:
    - [ ] Sign up → Free score → Submit audit → Payment → Report generation
  - [ ] Test webhook handling
  - [ ] Test cron job processing
- [ ] **E2E Testing (Manual)**
  - [ ] Test full funnel as new user
  - [ ] Test payment flows (test mode)
  - [ ] Test report generation
  - [ ] Test upsell purchases
  - [ ] Test subscription management
- [ ] **Error Scenarios**
  - [ ] Test with invalid inputs
  - [ ] Test with missing data
  - [ ] Test API failures
  - [ ] Test network errors
  - [ ] Verify graceful error handling
- [ ] **Performance Testing**
  - [ ] Test page load times
  - [ ] Test database query performance
  - [ ] Test AI generation time
  - [ ] Optimize slow queries
- [ ] **Cross-Browser Testing**
  - [ ] Chrome
  - [ ] Firefox
  - [ ] Safari
  - [ ] Edge
- [ ] **Mobile Testing**
  - [ ] iOS Safari
  - [ ] Android Chrome
  - [ ] Responsive design verification

---

## Phase 11: Deployment & Production

**Status**: 🔴 Not Started  
**Estimated Time**: 4-6 hours

### Tasks

- [ ] **Vercel Deployment Setup**
  - [ ] Connect GitHub repository to Vercel
  - [ ] Configure build settings
  - [ ] Add all environment variables
  - [ ] Set up production domain
- [ ] **Database Migration**
  - [ ] Run migrations on production database
  - [ ] Verify tables are created
  - [ ] Test database connection
- [ ] **Stripe Production Setup**
  - [ ] Switch to production API keys
  - [ ] Configure production webhook endpoint
  - [ ] Test webhook in production
  - [ ] Set up production products and prices
- [ ] **Clerk Production Setup**
  - [ ] Configure production Clerk instance
  - [ ] Set production redirect URLs
  - [ ] Test authentication flow
- [ ] **Cron Job Configuration**
  - [ ] Verify Vercel cron is configured
  - [ ] Test cron job in production
  - [ ] Monitor cron job execution
- [ ] **Monitoring Setup**
  - [ ] Set up error tracking (Sentry, etc.)
  - [ ] Set up analytics (Vercel Analytics, etc.)
  - [ ] Set up uptime monitoring
- [ ] **Performance Optimization**
  - [ ] Optimize images
  - [ ] Enable caching where appropriate
  - [ ] Optimize bundle size
  - [ ] Enable compression

---

## Phase 12: Monitoring & Maintenance

**Status**: 🔴 Not Started  
**Estimated Time**: Ongoing

### Tasks

- [ ] **Error Monitoring**
  - [ ] Set up error alerts
  - [ ] Monitor API failures
  - [ ] Monitor payment failures
  - [ ] Monitor AI generation failures
- [ ] **Performance Monitoring**
  - [ ] Track page load times
  - [ ] Monitor database query performance
  - [ ] Track AI generation times
  - [ ] Monitor cron job execution
- [ ] **User Analytics**
  - [ ] Track funnel conversion rates
  - [ ] Track payment completion rates
  - [ ] Track user engagement
  - [ ] Identify drop-off points
- [ ] **Regular Maintenance**
  - [ ] Update dependencies regularly
  - [ ] Review and optimize database queries
  - [ ] Monitor Stripe webhook reliability
  - [ ] Review and improve AI prompts
- [ ] **Backup & Recovery**
  - [ ] Set up database backups
  - [ ] Document recovery procedures
  - [ ] Test backup restoration

---

## 📊 Progress Tracking

### Overall Progress: 0% Complete

**Phase Status:**
- Phase 0: 🟡 50% (Repository setup done, needs cleanup)
- Phase 1: 🔴 0%
- Phase 2: 🟡 30% (Clerk installed, needs user sync)
- Phase 3: 🔴 0%
- Phase 4: 🟡 20% (Stripe installed, needs implementation)
- Phase 5: 🔴 0%
- Phase 6: 🔴 0%
- Phase 7: 🟡 10% (UI components exist, needs pages)
- Phase 8: 🔴 0%
- Phase 9: 🔴 0%
- Phase 10: 🔴 0%
- Phase 11: 🔴 0%
- Phase 12: 🔴 0%

---

## 🎯 Next Steps (Priority Order)

1. **Phase 0**: Complete project setup and cleanup
2. **Phase 1**: Implement database schema per PRD
3. **Phase 2**: Complete user sync mechanism
4. **Phase 3**: Build free score feature (MVP entry point)
5. **Phase 4**: Implement payment integration
6. **Phase 5**: Build paid audit submission
7. **Phase 6**: Implement AI processing
8. **Phase 7**: Build all UI pages
9. **Phase 9**: Add security and RLS policies
10. **Phase 8**: Add upsells
11. **Phase 10**: Testing
12. **Phase 11**: Deploy to production

---

## 📝 Notes

- This roadmap is a living document and should be updated as development progresses
- Estimated times are rough estimates and may vary
- Some phases can be worked on in parallel (e.g., UI and backend)
- Focus on MVP first, then iterate with improvements
- Regular testing throughout development is recommended

---

**Last Updated**: [Current Date]  
**Next Review**: After Phase 3 completion

