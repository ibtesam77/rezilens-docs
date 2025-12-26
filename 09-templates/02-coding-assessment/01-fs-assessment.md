
## Project Requirements

### Core Application: E-Commerce Analytics Platform

Create a dashboard that helps e-commerce businesses analyze their sales, inventory, and customer data across multiple channels.

### Architecture Requirements

#### 1. Frontend Applications 

- **React Dashboard** - Main analytics interface
- **Vue.js Admin Panel** - Configuration and user management
- Both should consume the same GraphQL API
- Implement shared component design system

#### 2. Backend Services

- **GraphQL API Gateway** (Node.js/Express or Python/FastAPI)
- **REST APIs** for legacy system integration
- **Real-time subscriptions** for live data updates
- **Authentication & Authorization** system
- **File upload service** for data imports

#### 3. Database Layer

- **Primary Database**: PostgreSQL or MongoDB
- **Cache Layer**: Redis for session and query caching
- **Search Engine**: Elasticsearch (optional, bonus points)

#### 4. Additional Services

- **Background job processing** (Bull/Agenda or Celery)
- **Email service integration**
- **Third-party API integrations** (Stripe, Shopify, etc.)

---

## Design Requirements

### 1. Design System Creation

**Deliverable:  Figma Design System**

- Color palette with semantic naming
- Typography scale and guidelines
- Component library (minimum 15 components)
- Icons and illustration style guide
- Layout grid system
- Responsive breakpoint definitions
- Dark/Light theme variants
- Accessibility guidelines and color contrast ratios

### 2. UI/UX Design

**Deliverable: Application Mockups**

- User journey maps and user flows
- High-fidelity mockups for all major screens
- Interactive prototypes showing key user interactions
- Mobile-responsive designs
- Micro-interactions and animation specifications
- Error states and loading states
- Empty states and onboarding flows

### 3. Design Documentation

- Design principles and philosophy
- Component usage guidelines
- Implementation notes for developers
- Accessibility considerations

---

##  Technical Specifications

### Frontend Requirements

#### React Application

```typescript
// Required features and technologies:
- TypeScript implementation
- State management (Redux Toolkit/Zustand/Context)
- React Query/SWR for server state
- Form handling (React Hook Form/Formik)
- Charts library (Chart.js/D3.js/Recharts)
- Table with sorting, filtering, pagination
- Real-time updates with WebSocket/SSE
- Responsive design with CSS-in-JS or Tailwind
- Unit tests (Jest/React Testing Library)
- E2E tests (Cypress/Playwright)
```

#### Vue.js Application

```typescript
// Required features and technologies:
- Vue 3 Composition API with TypeScript
- State management (Pinia/Vuex)
- Vue Query or custom composables for API calls
- Form validation (VeeValidate or custom)
- Charts and data visualization
- Virtual scrolling for large datasets
- PWA features (service worker, offline support)
- Unit tests (Vitest/Vue Test Utils)
- Component documentation (Storybook)
```

### Backend Requirements

#### GraphQL API

```graphql
# Required schema elements:
type User {
  id: ID!
  email: String!
  role: UserRole!
  profile: UserProfile
  createdAt: DateTime!
}

type Analytics {
  salesData: [SalesMetric!]!
  customerMetrics: CustomerMetrics!
  inventoryStatus: [InventoryItem!]!
}

type Query {
  users(filter: UserFilter, pagination: Pagination): UserConnection!
  analytics(dateRange: DateRange!): Analytics!
  reports(type: ReportType!): [Report!]!
}

type Mutation {
  createUser(input: CreateUserInput!): User!
  updateAnalytics(input: AnalyticsInput!): Analytics!
  generateReport(input: ReportInput!): Report!
}

type Subscription {
  analyticsUpdated: Analytics!
  userStatusChanged(userId: ID!): User!
}
```

#### REST API Endpoints

```javascript
// Required endpoints:
POST   /api/auth/login
POST   /api/auth/register
GET    /api/users
POST   /api/users
PUT    /api/users/:id
DELETE /api/users/:id
POST   /api/upload
GET    /api/reports/export
POST   /api/integrations/webhook
GET    /api/analytics/dashboard
```

### Database Schema

```sql
-- Key tables (PostgreSQL example):
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  role user_role NOT NULL DEFAULT 'user',
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE analytics_data (
  id SERIAL PRIMARY KEY,
  user_id INTEGER REFERENCES users(id),
  metric_type VARCHAR(100) NOT NULL,
  value DECIMAL(12,2) NOT NULL,
  metadata JSONB,
  recorded_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE reports (
  id SERIAL PRIMARY KEY,
  title VARCHAR(255) NOT NULL,
  generated_by INTEGER REFERENCES users(id),
  file_path VARCHAR(500),
  status report_status DEFAULT 'pending',
  created_at TIMESTAMP DEFAULT NOW()
);
```

---

## 🧪 Testing Requirements

### Frontend Testing

- **Unit Tests**: Minimum 80% coverage for utilities and hooks
- **Component Tests**: All major components tested in isolation
- **Integration Tests**: Critical user workflows tested end-to-end
- **Accessibility Tests**: Automated a11y testing with axe-core

### Backend Testing

- **Integration Tests**: Database operations and API endpoints
- **GraphQL Tests**: Schema validation and resolver testing
- **Security Tests**: Authentication and authorization flows

---

## 📚 Documentation Requirements

### 1. Technical Documentation

```markdown
# Required documentation files:
- README.md with setup instructions
- ARCHITECTURE.md explaining system design
- API.md with endpoint documentation
- DEPLOYMENT.md with deployment guide
- CONTRIBUTING.md with development guidelines
```

### 2. Code Documentation

- Comprehensive JSDoc/TSDoc comments
- GraphQL schema documentation
- Database schema documentation with ERD
- Component prop documentation (Storybook)

### 3. Design Documentation

- Design system documentation in Figma
- Component usage guidelines
- Brand guidelines and asset library
- Accessibility audit report

---

## 🚀 Deliverables Checklist

### Phase 1: Planning & Design

- [ ] **Technical Design Document** (PDF/Markdown)
    
    - System architecture diagram
    - Database ERD
    - API design specifications
    - Technology stack justification
    - Security considerations
    - Performance optimization strategies
- [ ] **Figma Design System** (Complete file with access)
    
    - Color system and tokens
    - Typography system
    - Component library (15+ components)
    - Icon library
    - Layout templates
    - Design documentation
- [ ] **UI/UX Mockups** (Figma prototype)
    
    - Complete user flows
    - High-fidelity mockups
    - Interactive prototype
    - Mobile responsive designs

### Phase 2: Development

- [ ] **GitHub Repository** with:
    
    - Clean commit history with conventional commits
    - Proper branching strategy
    - Comprehensive README
- [ ] **Frontend Applications**
    
    - React application 
    - Vue.js application 
    - Shared component library
    - Responsive design implementation
    - Performance optimizations
- [ ] **Backend Services**
    
    - GraphQL API with full schema
    - REST API endpoints
    - Authentication system
    - Real-time features
    - File upload functionality
- [ ] **Database Implementation**
    
    - Schema with migrations
    - Seed data
    - Indexing strategy
    - Backup procedures

## 📊 Evaluation Criteria

### Technical Excellence (40%)

- **Code Quality** (10%): Clean, maintainable, well-organized code
- **Architecture** (10%): Scalable, modular system design
- **React Proficiency** (10%): Advanced patterns, hooks, performance
- **Vue.js Proficiency** (10%): Composition API, reactivity, ecosystem

### API & Data Management (25%)

- **GraphQL Implementation** (10%): Schema design, resolvers, subscriptions
- **REST API Design** (8%): RESTful principles, error handling
- **Database Design** (7%): Normalization, relationships, performance

### Design & UX (20%)

- **Design System** (10%): Consistency, scalability, documentation
- **UI Implementation** (5%): Pixel-perfect, responsive, accessible
- **UX Flow** (5%): Intuitive navigation, user-centered design

### Testing & Quality (10%)

- **Test Coverage** (5%): Comprehensive testing strategy
- **Code Quality** (5%): Linting, type safety, error handling

### Documentation & Communication (5%)

- **Technical Writing** (3%): Clear, comprehensive documentation
- **Design Communication** (2%): Well-documented design decisions

---

##  Bonus Points Opportunities

### Advanced Features

- [ ] **Micro-frontend Architecture**: Module federation implementation
- [ ] **Advanced Animations**: Framer Motion or Vue transitions
- [ ] **Offline Support**: PWA with offline-first approach
- [ ] **AI/ML Integration**: Recommendation engine or predictive analytics
- [ ] **Multi-tenant Architecture**: Organization-based data isolation

### Performance Optimizations 

- [ ] **Code Splitting**: Route and component-based splitting
- [ ] **Caching Strategy**: Multi-level caching implementation
- [ ] **Database Optimization**: Query optimization and indexing
- [ ] **CDN Integration**: Asset optimization and delivery
- [ ] **Bundle Analysis**: Size optimization and tree shaking

### Developer Experience 

- [ ] **GitHub Actions**: Automated testing and deployment
- [ ] **Error Monitoring**: Sentry or similar integration
- [ ] **Code Quality Gates**: Husky, lint-staged, quality checks

---



---

## Support & Resources

### Allowed Resources

- Official documentation for all technologies
- Stack Overflow and developer communities
- AI coding assistants (ChatGPT, Copilot, etc.)
- Open source libraries and packages

### Not Allowed

- Copying existing project codebases
- Using pre-built admin templates as the base
- Having others write significant portions of code

### Questions & Clarifications

For technical questions or clarification requests, please:

1. Document your assumptions in the project README
2. Email specific questions with context
3. Schedule a brief clarification call if needed

---
