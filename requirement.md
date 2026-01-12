# Apartment Issue Register with WhatsApp Integration

## Project Overview
A comprehensive issue management system for a 220-flat apartment building that enables residents to report and track maintenance issues via web interface and WhatsApp, with automated notifications and admin dashboard for building management.

## Core Requirements

### WhatsApp Integration
- **Bi-directional Communication:**
  - Residents can submit issues via WhatsApp messages
  - Automated notifications sent to residents on issue updates (received, assigned, in-progress, resolved)
  - Admin notifications for new issues
  - Support for text messages and image attachments

### Issue Categories (Initial + Extensible)
- Plumbing (leaks, blockages, water pressure)
- Electrical (power outage, wiring, switches)
- Cleaning (common areas, garbage disposal)
- Security (access control, CCTV, suspicious activity)
- Noise Complaints
- Elevator/Lift Issues
- Structural (cracks, paint, doors, windows)
- Other (with free text for future categories)

### User Roles & Permissions

#### 1. Residents (220 users)
- Submit issues (via web or WhatsApp)
- View own issues and status
- Add comments/updates to their issues
- Upload photos/evidence
- Receive WhatsApp notifications
- View flat number must be validated

#### 2. Building Manager/Admin
- View all issues across all flats
- Assign issues to maintenance staff
- Update issue status
- Generate summary reports
- Manage user accounts
- Configure issue categories
- Access analytics dashboard
- Broadcast announcements via WhatsApp

#### 3. Maintenance Staff
- View assigned issues
- Update progress/status
- Add work notes
- Upload completion photos
- Request parts/resources

## Technical Architecture

### Frontend (Web Application)
- **Framework:** React.js with TypeScript
- **UI Library:** Material-UI or Tailwind CSS
- **Features:**
  - Responsive design (mobile-first)
  - Issue submission form with validation
  - Dashboard with filters (status, category, date, flat)
  - Real-time updates (WebSocket)
  - Image upload and preview
  - Summary charts and reports
  - Search functionality

### Backend (API Server)
- **Framework:** Node.js + Express.js
- **Language:** TypeScript
- **Authentication:** JWT tokens
- **Features:**
  - RESTful API endpoints
  - WhatsApp webhook handler
  - File upload handling (images)
  - Role-based access control (RBAC)
  - Rate limiting
  - Logging and audit trails

### Database
- **Primary Option:** PostgreSQL
  - Better for production scalability
  - Support for complex queries
  - ACID compliance
- **Alternative:** SQLite (for quick local development)

#### Schema Design:
```
users (id, flat_number, name, phone, whatsapp_number, role, created_at)
issues (id, flat_number, reporter_id, category, title, description, status, priority, assigned_to, created_at, updated_at, resolved_at)
issue_attachments (id, issue_id, file_path, file_type, uploaded_at)
issue_comments (id, issue_id, user_id, comment, created_at)
categories (id, name, description, active)
notifications (id, user_id, issue_id, type, sent_at, read_at)
```

### WhatsApp Integration
- **Service:** Twilio WhatsApp API or WhatsApp Business API
- **Features:**
  - Webhook receiver for incoming messages
  - Message parser (extract flat number, issue description)
  - Image/media handler
  - Template messages for notifications
  - Conversation state management
  - Commands: SUBMIT, STATUS, HELP

#### WhatsApp Message Flow:
1. **Issue Submission:**
   - User sends: "Flat 205: Water leaking from bathroom ceiling"
   - Bot responds: "✅ Issue received! Reference: #ISS-001. Category: Plumbing. We'll notify you of updates."

2. **Status Update:**
   - User sends: "STATUS #ISS-001"
   - Bot responds: "Issue #ISS-001: In Progress. Assigned to: John (Maintenance). Last update: Plumber scheduled for today 3 PM."

3. **Notifications:**
   - "🔔 Your issue #ISS-001 (Water leak) has been assigned to maintenance team. Expected resolution: Today"
   - "✅ Issue #ISS-001 has been resolved. Please confirm if fixed or reopen."

### File Storage
- **Local Development:** Local filesystem
- **Production:** AWS S3 or Azure Blob Storage
- Support for: JPG, PNG, PDF (max 5MB per file)

## Key Features

### Issue Management
1. **Create Issue:**
   - Web form with fields: flat number, category, title, description, priority, photos
   - WhatsApp message parsing
   - Auto-generate unique issue ID
   - Timestamp and status tracking

2. **Issue Tracking:**
   - Status: New → Acknowledged → Assigned → In Progress → Resolved → Closed
   - Priority: Low, Medium, High, Urgent
   - SLA tracking (time to acknowledge, time to resolve)

3. **Assignment:**
   - Auto-assign based on category
   - Manual assignment by admin
   - Workload balancing

4. **Updates & Comments:**
   - Timeline view of all activities
   - Internal notes (staff only)
   - Public updates (visible to reporter)

### Dashboard & Reports
1. **Admin Dashboard:**
   - Total issues (open, in-progress, resolved)
   - Issues by category (pie chart)
   - Issues by flat/building (heatmap)
   - Response time metrics
   - Top reporters
   - Trend analysis (weekly/monthly)

2. **Resident Dashboard:**
   - My issues list
   - Quick submit button
   - Status overview

3. **Reports:**
   - Export to CSV/Excel
   - Date range filtering
   - Custom filters
   - Scheduled reports (weekly summary)

### Notifications
- Issue created → Notify admin
- Issue assigned → Notify maintenance staff
- Status updated → Notify reporter
- Issue resolved → Request confirmation
- Issue reopened → Notify admin + assignee
- Escalation alerts (SLA breached)

### Security & Privacy
- Password hashing (bcrypt)
- Input validation and sanitization
- Rate limiting on API endpoints
- CORS configuration
- HTTPS enforcement
- Data encryption at rest
- Audit logs for sensitive operations
- GDPR compliance (data export/deletion)

## Development Phases

### Phase 1: MVP (Week 1-2)
- Basic web interface for issue submission
- Admin dashboard with issue list
- PostgreSQL database setup
- User authentication (residents + admin)
- Basic WhatsApp notification sending
- Issue status workflow

### Phase 2: WhatsApp Integration (Week 3)
- Twilio WhatsApp API setup
- Webhook receiver for incoming messages
- Message parser for issue submission
- Bi-directional communication
- Image attachment support via WhatsApp

### Phase 3: Advanced Features (Week 4)
- Analytics dashboard with charts
- Report generation
- Assignment logic
- Maintenance staff role
- SLA tracking
- Comment system

### Phase 4: Polish & Deploy (Week 5)
- UI/UX improvements
- Testing (unit, integration)
- Performance optimization
- Documentation
- Deployment to cloud (AWS/Azure/Heroku)
- User training materials

## Technology Stack Summary

**Frontend:**
- React.js 18+ with TypeScript
- Material-UI or Tailwind CSS
- React Router for navigation
- Axios for API calls
- React Query for data fetching
- Chart.js or Recharts for visualizations
- Socket.io-client for real-time updates

**Backend:**
- Node.js 18+ LTS
- Express.js 4.x
- TypeScript 5.x
- Twilio SDK (WhatsApp)
- Multer (file uploads)
- Bcrypt (password hashing)
- JWT (authentication)
- Winston (logging)

**Database:**
- PostgreSQL 15+ (production)
- Prisma or TypeORM (ORM)

**DevOps:**
- Docker for containerization
- GitHub Actions for CI/CD
- Environment variables for config
- PM2 for process management

**Testing:**
- Jest (unit tests)
- Supertest (API tests)
- React Testing Library (frontend tests)

## Deployment Options

### Option 1: Simple Hosting (Quick Start)
- **Frontend:** Vercel or Netlify (free tier)
- **Backend:** Heroku or Railway (free/cheap tier)
- **Database:** ElephantSQL or Supabase (managed PostgreSQL)
- **Storage:** Cloudinary (free tier for images)

### Option 2: Cloud Platform (Scalable)
- **AWS:** EC2 + RDS + S3 + CloudFront
- **Azure:** App Service + Azure Database + Blob Storage
- **Cost:** ~$20-50/month

### Option 3: Self-Hosted (Full Control)
- **Server:** DigitalOcean Droplet or Linode
- **Docker Compose setup**
- **Nginx reverse proxy**
- **Let's Encrypt SSL**
- **Cost:** ~$10-20/month

## Cost Estimation

### Initial Setup:
- Domain name: $10-15/year
- SSL certificate: Free (Let's Encrypt)
- Development time: 4-5 weeks

### Monthly Operating Costs:
- Hosting: $10-50 (depending on option)
- Twilio WhatsApp API: ~$0.005 per message (estimate $20-50/month for 220 residents)
- Database: $0-20 (depending on hosting)
- Storage: $0-10 (images)
- **Total: $30-130/month**

## Success Metrics

1. **Adoption Rate:** >70% of residents register within 3 months
2. **Issue Resolution:** Average <48 hours for non-urgent issues
3. **User Satisfaction:** >80% satisfaction rating
4. **WhatsApp Engagement:** >50% of issues submitted via WhatsApp
5. **Response Time:** Admin acknowledges issues <2 hours

## Future Enhancements (Post-MVP)

- Mobile app (React Native)
- Voice note support via WhatsApp
- Multi-language support
- Voting system for common area improvements
- Maintenance schedule calendar
- Vendor management
- Payment integration (for service charges)
- Resident directory
- Booking system (amenities like gym, party hall)
- Polls and surveys
- Emergency broadcast system
- Integration with building sensors (water leak detectors, fire alarms)

## Getting Started (Next Steps)

1. **Setup Development Environment:**
   - Install Node.js, PostgreSQL, Git
   - Create project structure
   - Initialize Git repository

2. **Create Twilio Account:**
   - Sign up for Twilio
   - Enable WhatsApp sandbox for testing
   - Get API credentials

3. **Database Design:**
   - Finalize schema
   - Create migration scripts
   - Seed initial data

4. **Start Coding:**
   - Backend API skeleton
   - Database models
   - Authentication system
   - First API endpoints

5. **Testing:**
   - Setup test environment
   - Test WhatsApp webhook locally (ngrok)
   - User acceptance testing

## Documentation Needed

- API documentation (Swagger/OpenAPI)
- User manual (residents)
- Admin guide
- WhatsApp command reference
- Deployment guide
- Database backup/restore procedures
- Troubleshooting guide

## Risk Mitigation

- **WhatsApp API Limits:** Implement rate limiting, queue messages
- **Data Privacy:** Ensure consent, secure storage, GDPR compliance
- **Scale:** Design for 220 users initially, but plan for growth
- **Downtime:** Setup monitoring, have backup communication channel
- **User Adoption:** Provide training, make UI intuitive, offer incentives
