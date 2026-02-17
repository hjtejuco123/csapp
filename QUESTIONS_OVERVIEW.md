# Case Study Questions Overview - Quick Reference

This document provides a quick overview of all questions in the case study. Use this to plan your work and track your progress.

---

## Part 1: Understanding the Architecture (25 points)

### Question 1.1: Authentication Flow (10 points)
- [ ] Trace login to logout flow
- [ ] Identify session storage and validation
- [ ] List security measures
- [ ] Identify THREE vulnerabilities
- [ ] Propose improvements
**Files:** login.php, index.php, logout.php

### Question 1.2: Database Architecture (15 points)
- [ ] Draw ERD for all tables
- [ ] Identify PKs and FKs
- [ ] Explain cluster_metadata purpose
- [ ] Analyze db.php security implications
- [ ] Suggest THREE schema improvements
**Files:** db.php, sql/create_cluster_metadata.sql, index.php

### Question 1.3: Request-Response Cycle (10 points)
- [ ] Document "By Age Group" request flow
- [ ] Identify HTTP method and reason
- [ ] Explain sanitization process
- [ ] Describe data-to-chart transformation
- [ ] Trace error handling
**Files:** index.php

---

## Part 2: SQL Query Analysis (40 points)

### Question 2.1: Understanding Segmentation Queries (15 points)
- [ ] Explain CASE statement purpose
- [ ] Handle NULL ages
- [ ] Rewrite with new age groups
- [ ] Add min/max purchase amounts
- [ ] Explain ROUND function usage
**Files:** index.php:23-25

### Question 2.2: Complex JOIN Operations (15 points)
- [ ] Explain JOIN type used
- [ ] Handle non-clustered customers
- [ ] Draw Venn diagram
- [ ] Add dominant gender to query
- [ ] Query for unassigned customers
**Files:** index.php:31-33

### Question 2.3: Query Optimization (10 points)
- [ ] Identify queries needing indexes
- [ ] Propose specific indexes
- [ ] Combine three separate queries
- [ ] Calculate Big-O complexity
- [ ] Suggest caching strategy
**Files:** index.php:14-68

---

## Part 3: Security Assessment (35 points)

### Question 3.1: Input Validation and Sanitization (15 points)
- [ ] Explain filter_input() function
- [ ] Assess SQL injection protection
- [ ] Identify ALL user input points
- [ ] Assess validation at each point
- [ ] Demonstrate exploitation
**Files:** index.php:12, login.php:9-10, run_clustering.php

### Question 3.2: XSS Prevention (10 points)
- [ ] Explain htmlspecialchars() usage
- [ ] Find TWO unescaped outputs
- [ ] Write XSS payload example
- [ ] Propose fixes
- [ ] Assess cluster name escaping
**Files:** index.php:137, 340-346

### Question 3.3: Session Security (10 points)
- [ ] List current session security measures
- [ ] List FIVE session vulnerabilities
- [ ] Implement session fixation prevention
- [ ] Implement session timeout
- [ ] Implement CSRF protection
- [ ] Write timeout pseudocode
**Files:** login.php, index.php, logout.php

---

## Part 4: K-Means Clustering Algorithm (50 points)

### Question 4.1: Algorithm Understanding (20 points)
- [ ] Explain k-means in own words
- [ ] Explain normalization necessity
- [ ] Trace execution for 3 points
- [ ] Explain k-means++ initialization
- [ ] Explain convergence threshold
**Files:** run_clustering.php:33-241

### Question 4.2: Algorithmic Complexity (15 points)
- [ ] Calculate Big-O for normalizeData()
- [ ] Calculate Big-O for euclideanDistance()
- [ ] Calculate Big-O for assignClusters()
- [ ] Calculate Big-O for fit() method
- [ ] Calculate space complexity
- [ ] Count distance calculations
- [ ] Identify expensive operations
- [ ] Suggest TWO optimizations
**Files:** run_clustering.php:50-240

### Question 4.3: Business Logic Implementation (15 points)
- [ ] Generate cluster name for sample data
- [ ] Explain recommendation rules
- [ ] Critique naming system
- [ ] Design alternative naming system
- [ ] Write email template pseudocode
**Files:** run_clustering.php:247-346

---

## Part 5: Frontend and Data Visualization (45 points)

### Question 5.1: Chart.js Implementation (15 points)
- [ ] Explain chart type selection
- [ ] Trace PHP-to-JS data conversion
- [ ] Handle 7+ pie chart colors
- [ ] Create horizontal bar chart
- [ ] Create doughnut chart
- [ ] Design new visualization
**Files:** index.php:160-321

### Question 5.2: Dynamic Insights Generation (15 points)
- [ ] Explain insight customization
- [ ] Identify mathematical operations
- [ ] Fix division-by-zero error
- [ ] Add income gap insight
- [ ] Design THREE new insights
**Files:** index.php:166-242

### Question 5.3: Advanced Cluster Visualizations (15 points)
- [ ] Explain radar chart purpose
- [ ] Explain normalization necessity
- [ ] Describe dual y-axis implementation
- [ ] Explain scatter plot insights
- [ ] Propose new visualization type
**Files:** index.php:449-645

---

## Part 6: Code Quality and Best Practices (45 points)

### Question 6.1: Code Review (20 points)
- [ ] Identify FIVE DRY violations
- [ ] Find THREE magic numbers/strings
- [ ] List functions >50 lines
- [ ] Assess naming conventions
- [ ] Rate documentation (1-10)
- [ ] Suggest improvements
**Files:** All PHP files

### Question 6.2: Error Handling (10 points)
- [ ] List all error handling mechanisms
- [ ] Handle database connection failure
- [ ] Handle missing table
- [ ] Handle script timeout
- [ ] Handle empty form submission
- [ ] Design error handling strategy
- [ ] Implement logging
**Files:** db.php, run_clustering.php, index.php

### Question 6.3: Scalability Analysis (15 points)
- [ ] Identify bottlenecks for 1M records
- [ ] Evaluate set_time_limit(0)
- [ ] Propose pagination strategy
- [ ] Design caching layer
- [ ] Support concurrent users
- [ ] Enable real-time updates
- [ ] Distribute processing
**Files:** run_clustering.php, index.php

---

## Part 7: Feature Enhancement (60 points)

### Question 7.1: Export Functionality (20 points)
- [ ] Design database schema changes
- [ ] Write export SQL queries
- [ ] Create UI mockup
- [ ] Write CSV export pseudocode
- [ ] List required PHP libraries
**Requirements:** CSV, PDF, Excel support

### Question 7.2: Advanced Segmentation (20 points)
- [ ] Design CLV database columns
- [ ] Create CLV tier SQL query
- [ ] Write PHP case statement
- [ ] Create JavaScript insights
- [ ] Choose and justify chart type
**Feature:** Customer Lifetime Value Tiers

### Question 7.3: API Development (20 points)
- [ ] Design 5 API endpoints
- [ ] Define JSON response format
- [ ] Implement API authentication
- [ ] Write rate limiting pseudocode
- [ ] Document one endpoint (OpenAPI)
**Deliverable:** RESTful API design

---

## Part 8: Testing and Quality Assurance (35 points)

### Question 8.1: Unit Testing Strategy (15 points)
- [ ] Identify 5 critical functions
- [ ] Test normalizeData() - normal data
- [ ] Test normalizeData() - zero std dev
- [ ] Test normalizeData() - negative values
- [ ] Test normalizeData() - empty array
- [ ] Write euclideanDistance() tests
- [ ] Test k-means++ randomness
- [ ] Propose testing framework
**Files:** run_clustering.php

### Question 8.2: Integration Testing (10 points)
- [ ] Write login→segment→logout tests
- [ ] Define test data requirements
- [ ] Design cluster+metadata tests
- [ ] Test chart rendering
- [ ] Propose automation tools
**Focus:** End-to-end workflows

### Question 8.3: User Acceptance Testing (10 points)
- [ ] Define 5 user personas
- [ ] Create test scenarios per persona
- [ ] Design feedback mechanism
- [ ] Define success metrics
- [ ] Create UAT checklist
**Focus:** Business user testing

---

## Part 9: Performance Optimization (35 points)

### Question 9.1: Database Optimization (15 points)
- [ ] Run EXPLAIN on queries
- [ ] Design optimal indexes
- [ ] Propose partitioning strategy
- [ ] Design database view
- [ ] Compare MySQL vs PostgreSQL
**Scenario:** 500K+ customer records

### Question 9.2: Frontend Performance (10 points)
- [ ] Evaluate CDN pros/cons
- [ ] Count HTTP requests
- [ ] Implement lazy loading
- [ ] Design caching strategy
- [ ] Add PWA features
**Focus:** Client-side optimization

### Question 9.3: Code Profiling (10 points)
- [ ] Choose profiling function
- [ ] Profile clustering script
- [ ] Identify memory leaks
- [ ] Propose monitoring tools
- [ ] Design performance dashboard
**Focus:** Measuring and tracking

---

## Part 10: Business Intelligence and Strategy (40 points)

### Question 10.1: Marketing Campaign Design (15 points)
- [ ] Design message for each segment
- [ ] Choose channel for each segment
- [ ] Allocate $100K budget
- [ ] Justify budget allocation
- [ ] Select products per segment
- [ ] Design email template
- [ ] Propose KPIs
**Scenario:** 5 identified clusters

### Question 10.2: Dashboard Enhancement for Executives (15 points)
- [ ] Design 5 critical metrics view
- [ ] Visualize revenue by segment
- [ ] Visualize customer acquisition cost
- [ ] Visualize segment migration
- [ ] Add predictive analytics
- [ ] Design anomaly alerts
- [ ] Create dashboard mockup
**User:** CEO/Executive team

### Question 10.3: Competitive Analysis (10 points)
- [ ] Research 3 commercial tools
- [ ] Create comparison matrix
- [ ] List missing features
- [ ] List custom solution advantages
- [ ] Estimate ROI
**Comparison:** Custom vs commercial

---

## Submission Checklist

### Required Deliverables
- [ ] Written report (PDF, 25-50 pages)
- [ ] Code implementations (ZIP file)
- [ ] ERD diagram
- [ ] Architecture diagrams
- [ ] UI mockups
- [ ] Venn diagrams
- [ ] Flowcharts as requested

### Optional Bonus
- [ ] Presentation (10-15 slides, +10 points)

### Quality Checks
- [ ] All questions answered
- [ ] Code tested and working
- [ ] Diagrams clear and labeled
- [ ] External sources cited
- [ ] Document proofread
- [ ] Files properly named
- [ ] Academic integrity statement signed

---

## Progress Tracker

Use this to track your progress:

| Section | Questions | Points | Completed | Date | Notes |
|---------|-----------|--------|-----------|------|-------|
| Part 1 | 3 | 25 | ☐ | | |
| Part 2 | 3 | 40 | ☐ | | |
| Part 3 | 3 | 35 | ☐ | | |
| Part 4 | 3 | 50 | ☐ | | |
| Part 5 | 3 | 45 | ☐ | | |
| Part 6 | 3 | 45 | ☐ | | |
| Part 7 | 3 | 60 | ☐ | | |
| Part 8 | 3 | 35 | ☐ | | |
| Part 9 | 3 | 35 | ☐ | | |
| Part 10 | 3 | 40 | ☐ | | |
| Code Quality | - | 15 | ☐ | | |
| Documentation | - | 10 | ☐ | | |
| **SUBTOTAL** | **30** | **435** | | | |
| Presentation | 1 | +10 | ☐ | | |
| **TOTAL** | **31** | **445** | | | |

---

## Time Allocation Guide

| Week | Focus Areas | Hours | Tasks |
|------|-------------|-------|-------|
| **Week 1** | Parts 1-3 | 12-15h | Architecture, SQL, Security |
| **Week 2** | Parts 4-6 | 12-15h | Algorithm, Frontend, Code Quality |
| **Week 3** | Part 7 | 10-12h | Feature Enhancements |
| **Week 4** | Parts 8-10 | 8-12h | Testing, Performance, Business |
| **Week 5** | Finalize | 6-8h | Review, Polish, Document |
| **TOTAL** | All | **48-62h** | |

---

## Quick Tips

### Before You Start
✅ Install and run the application
✅ Read all documentation
✅ Explore the codebase
✅ Plan your time

### As You Work
✅ Test your answers
✅ Document as you go
✅ Keep backups
✅ Take breaks

### Before Submission
✅ Review rubric
✅ Proofread everything
✅ Test all code
✅ Check citations

---

## Point Distribution by Category

```
Security & Best Practices: 80 pts (17.4%)
████████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░

Technical Implementation: 140 pts (30.4%)
████████████████████████████████████░░░░░░░░

Understanding & Analysis: 150 pts (32.6%)
████████████████████████████████████████░░░░

Business & Strategy: 40 pts (8.7%)
████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░

Code Quality & Testing: 50 pts (10.9%)
██████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░
```

---

## File Reference Quick Links

- **Main Dashboard:** index.php
- **Login System:** login.php, logout.php
- **Database Config:** db.php
- **Clustering Script:** run_clustering.php
- **Database Schema:** sql/create_cluster_metadata.sql
- **Documentation:** CLAUDE.md, docs/CLUSTERING.md

---

## Success Metrics

Track your understanding:

| Skill | Can Explain | Can Implement | Can Teach |
|-------|-------------|---------------|-----------|
| PHP Sessions | ☐ | ☐ | ☐ |
| SQL Joins | ☐ | ☐ | ☐ |
| XSS Prevention | ☐ | ☐ | ☐ |
| K-Means Algorithm | ☐ | ☐ | ☐ |
| Chart.js | ☐ | ☐ | ☐ |
| RESTful APIs | ☐ | ☐ | ☐ |
| Unit Testing | ☐ | ☐ | ☐ |
| Performance Optimization | ☐ | ☐ | ☐ |

**Goal:** Check all boxes by the end of the case study!

---

**Good luck with your case study!**

*Last updated: 2026-01-06*
