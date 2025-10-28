# LIBRAPHOR POD Marketing Platform

## 📋 Project Overview

This repository contains the comprehensive documentation and specifications for the **LIBRAPHOR POD Marketing Platform** - a fully automated, self-maintaining marketing system designed to grow the Libraphor print-on-demand printer network.

## 🎯 Project Goals

- **Primary Goal**: Recruit 500+ registered printers within 6 months
- **Target Conversion Rate**: 15%+ (invited → registered)
- **Email Deliverability**: 95%+ (bounce rate <5%)
- **Engagement Targets**: 25%+ open rate, 8%+ click rate
- **Global Coverage**: 50+ countries across all continents

## 📚 Documentation Structure

### Specifications (`/docs/specifications/`)

1. **01_Complete_Project_Specification.pdf** (58 pages, 624 KB)
   - Executive summary and business requirements
   - System architecture and technology stack
   - Database schema (PostgreSQL + Prisma)
   - API specifications (REST endpoints)
   - Worker services (BullMQ + Redis)
   - UI/UX requirements

2. **02_Extended_Technical_Documentation.pdf** (185 pages, 2.2 MB)
   - Detailed implementation guides
   - Code examples and templates
   - Integration patterns
   - Security and compliance requirements
   - Testing strategies
   - Deployment architecture

3. **03_Implementation_Guide.pdf** (114 pages, 1.6 MB)
   - Step-by-step development roadmap
   - Component specifications
   - Data flow diagrams
   - Sample data and templates
   - Success metrics and KPIs
   - Timeline and deliverables

**Total Documentation**: 357 pages, 4.4 MB

### Reports (`/docs/reports/`)

- **investigation_report.md** - Detailed investigation of project status
- **filesystem_search_results.txt** - Comprehensive filesystem search results

## 🏗️ System Architecture

### Technology Stack

- **Frontend**: Next.js 14 (App Router), React 18, Tailwind CSS, Shadcn UI
- **Backend**: Node.js 20, Next.js API Routes, Prisma ORM
- **Database**: PostgreSQL 15+
- **Queue System**: BullMQ + Redis 7
- **Email Provider**: SendGrid (primary), Mailgun (backup)
- **Scheduler**: node-cron
- **Analytics**: Mixpanel
- **Testing**: Jest (unit), Cypress (E2E)

### Key Features

#### 1. Lead Management
- CSV bulk import (up to 10,000 rows)
- Email validation (RFC 5322 compliance)
- Automatic deduplication
- Lead enrichment via Clearbit API
- Manual lead creation and bulk updates
- Filtered CSV exports

#### 2. Campaign Management
- Multi-template campaigns (1-10 templates per campaign)
- Advanced audience filtering (status, country, region, rating)
- Flexible scheduling with cron expressions
- Configurable throttle limits
- Pause/resume capabilities
- A/B testing support

#### 3. Email Automation
- Handlebars template system with variables
- Intelligent throttling (default 20 emails/min)
- Exponential backoff retry logic (max 3 attempts)
- Bounce and unsubscribe suppression
- Unique tracking links for analytics
- GDPR-compliant unsubscribe mechanism

#### 4. Lifecycle Automation
- Auto-status updates:
  - `New` → `Invited` (after first email)
  - `Invited` → `Registered` (after signup)
  - `Registered` → `Verified` (after 3+ successful orders)
- Multi-stage nurture sequences:
  - Day 0: Introduction email
  - Day 3: Follow-up (if no registration)
  - Day 7: Incentive offer
  - Day 14: Feedback request
- Premium badge assignment for verified printers

#### 5. Analytics & Reporting
- Real-time dashboard with KPIs
- Campaign performance metrics (open rate, click rate, conversion rate)
- Geographic heatmaps (leads by country/region)
- Template performance leaderboards
- Individual lead journey tracking
- Mixpanel event tracking
- PDF/CSV report exports

#### 6. Feedback Loop
- 5-star rating collection system
- Optional comment submission (XSS sanitized)
- Average rating display in admin UI
- Automatic verification workflow triggers

## 🔄 Data Flow

```
1. CSV Upload → Parse → Validate → Deduplicate → Enrich → Store as Leads
2. Cron Trigger (Bi-Weekly) → Filter Leads → Create Campaign → Enqueue Emails
3. Worker Processes Queue → Render Template → Send via SendGrid → Log Status
4. Webhook Receives Events → Update Lead Status → Track Analytics
5. Feedback Loop → Rating Collection → Auto-Verify Printers → Badge Assignment
6. Admin Exports Data → CSV Download → Performance Reports
```

## 📊 Database Schema

### Core Models

- **Lead** - Printer contact information and status
- **Template** - Email templates with Handlebars variables
- **Campaign** - Marketing campaign configuration
- **CampaignLead** - Junction table for campaign-lead relationships
- **MailQueue** - Email queue for throttling and retries
- **MailLog** - Delivery event tracking
- **Feedback** - Printer ratings and comments
- **SendSummary** - Denormalized metrics for quick queries
- **Suppression** - Bounced/unsubscribed email list
- **MarketingSettings** - Global configuration

### Status Enums

- **LeadStatus**: `New`, `Invited`, `Registered`, `Verified`, `Bounced`
- **CampaignStatus**: `Draft`, `Scheduled`, `Running`, `Paused`, `Completed`, `Archived`
- **QueueStatus**: `Pending`, `InProgress`, `Sent`, `Failed`
- **LogStatus**: `Sent`, `Delivered`, `Bounced`, `Open`, `Click`, `Unsubscribe`, `SpamReport`

## 🔌 API Endpoints

### Lead Management
- `GET /api/marketing/leads` - List leads with pagination and filters
- `POST /api/marketing/leads` - Create single lead
- `GET /api/marketing/leads/:id` - Get lead details
- `PUT /api/marketing/leads/:id` - Update lead
- `DELETE /api/marketing/leads/:id` - Delete lead (GDPR)
- `POST /api/marketing/leads/upload-csv` - Bulk CSV import
- `GET /api/marketing/leads/export` - Export filtered leads

### Template Management
- `GET /api/marketing/templates` - List templates
- `POST /api/marketing/templates` - Create template
- `GET /api/marketing/templates/:id` - Get template
- `PUT /api/marketing/templates/:id` - Update template
- `POST /api/marketing/templates/preview` - Preview with sample data

### Campaign Management
- `GET /api/marketing/campaigns` - List campaigns
- `POST /api/marketing/campaigns` - Create campaign
- `GET /api/marketing/campaigns/:id` - Get campaign details
- `POST /api/marketing/campaigns/:id/start` - Start campaign
- `POST /api/marketing/campaigns/:id/stop` - Pause campaign
- `GET /api/marketing/campaigns/:id/report` - Performance report

### Mail Operations
- `GET /api/marketing/mail/queue` - View queue status
- `POST /api/marketing/mail/resend/:id` - Retry failed email
- `GET /api/marketing/mail/logs` - Delivery logs

### Analytics
- `GET /api/marketing/stats` - Global metrics
- `GET /api/marketing/regions` - Geographic coverage

### Webhooks
- `POST /api/webhooks/sendgrid` - SendGrid event webhooks

## 🔐 Security & Compliance

### Security Features
- Role-based access control (Admin, Marketing User, Viewer)
- Rate limiting (100 req/min per IP)
- Webhook signature verification (HMAC-SHA256)
- XSS and SQL injection prevention
- Encrypted secrets management

### Compliance
- **GDPR**: Opt-out mechanism, data deletion on request
- **CAN-SPAM**: Unsubscribe link in all emails
- **Audit Logging**: All admin actions tracked

## 📈 Performance Requirements

- **CSV Processing**: <30 seconds for 1,000 rows
- **Queue Processing**: 10,000 emails in <5 minutes
- **API Response Time**: <200ms (95th percentile)
- **Concurrent Users**: Support 100 concurrent admin users
- **Database Scale**: Handle 1M+ leads
- **Email Capacity**: 50,000 emails/day
- **Uptime**: 99.5% for web UI

## 🚀 Deployment Architecture

### Production Environment
- **Web App**: Abacus.AI hosting (Next.js)
- **Worker Services**: PM2 process or separate container
- **Database**: Neon/Supabase PostgreSQL (serverless)
- **Redis**: Upstash Redis (serverless)
- **Email**: SendGrid (99.95% SLA)
- **CDN**: Cloudflare (static assets)
- **Monitoring**: Sentry (errors), Mixpanel (analytics)

### Development Environment
- Docker Compose setup with:
  - Next.js dev server
  - PostgreSQL 15
  - Redis 7
  - Worker process
  - Scheduler service

## 📅 Project Timeline

### Phase 1: Foundation (Weeks 1-2)
- Database schema implementation
- Basic CRUD APIs for leads and templates
- CSV import functionality

### Phase 2: Core Features (Weeks 3-4)
- Campaign management system
- Email queue and worker implementation
- Template rendering engine

### Phase 3: Automation (Weeks 5-6)
- Scheduler implementation
- Webhook handler
- Lifecycle automation

### Phase 4: UI/UX (Weeks 7-8)
- Admin dashboard
- Lead management interface
- Campaign builder
- Analytics dashboard

### Phase 5: Testing & Launch (Weeks 9-10)
- Unit and integration testing
- E2E testing with Cypress
- Performance optimization
- Production deployment

## 📝 Development Status

**Current Status**: Documentation Complete ✅

The comprehensive technical specifications have been completed and are ready for implementation. The next step is to begin development following the detailed specifications provided in the documentation.

### What's Been Completed
- ✅ Complete system architecture design
- ✅ Database schema with all models and relationships
- ✅ API endpoint specifications
- ✅ Worker service designs
- ✅ UI/UX requirements and wireframes
- ✅ Security and compliance requirements
- ✅ Testing strategy
- ✅ Deployment architecture

### Next Steps
1. Set up development environment
2. Initialize Next.js project with required dependencies
3. Implement database schema with Prisma
4. Build core API endpoints
5. Develop worker services
6. Create admin UI components
7. Implement testing suite
8. Deploy to production

## 🤝 Contributing

This project is currently in the specification phase. Once development begins, contribution guidelines will be added.

## 📄 License

[License information to be added]

## 📞 Contact

For questions or clarifications about the specifications, please contact the project team.

---

**Documentation Created**: October 26, 2025  
**Last Updated**: October 28, 2025  
**Total Specification Pages**: 357  
**Prepared by**: DeepAgent (Abacus.AI)
