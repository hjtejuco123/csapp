# Instructor's Guide and Answer Key
## Customer Segmentation Dashboard - Case Study

**Confidential - For Instructor Use Only**

This guide provides sample answers, grading criteria, and teaching notes for the Customer Segmentation Dashboard case study.

---

## Part 1: Understanding the Architecture

### Answer 1.1: Authentication Flow

**Complete Authentication Flow:**

1. **Login Process:**
   - User navigates to `login.php`
   - If already logged in (`$_SESSION['logged_in']` exists), redirect to `index.php` (line 52-54)
   - User submits username/password via POST
   - Credentials compared to hardcoded values: admin/password (line 12)
   - If valid: `$_SESSION['logged_in'] = true` set, redirect to `index.php` (line 13-15)
   - If invalid: Error message displayed (line 17)

2. **Session Validation:**
   - Every protected page starts with `session_start()` (index.php:2)
   - Checks if `$_SESSION['logged_in']` exists (index.php:3)
   - If not set, redirects to `login.php` (index.php:4-5)

3. **Logout Process:**
   - User clicks logout button
   - AJAX request to `logout.php`
   - `session_destroy()` called
   - JSON response sent: `{"success": true}`
   - Client-side redirect to `login.php`

**Security Measures Currently Implemented:**
- Session-based authentication
- `htmlspecialchars()` on error message output (login.php:35)
- Session check before page access
- JSON response on logout (prevents CSRF in logout)

**THREE Major Security Vulnerabilities:**

1. **Hardcoded Credentials** (login.php:5-6)
   - Credentials stored in plain text in source code
   - No password hashing
   - No salt
   - Single set of credentials for all users

2. **No CSRF Protection**
   - Login form lacks CSRF token
   - POST requests not validated for origin
   - Vulnerable to cross-site request forgery

3. **Weak Session Management**
   - No session regeneration after login (session fixation vulnerability)
   - No session timeout
   - No secure/httponly cookie flags
   - Session ID predictable (default PHP session handling)

**Additional Vulnerabilities:**
4. No brute force protection (unlimited login attempts)
5. No logging of authentication attempts
6. No password complexity requirements
7. Username enumeration possible (different errors for username vs password)

**Proposed Improvements:**

```php
// 1. Password Hashing
$hashed_password = password_hash('password', PASSWORD_BCRYPT);

// 2. Database-based users
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50) UNIQUE,
    password_hash VARCHAR(255),
    failed_attempts INT DEFAULT 0,
    locked_until DATETIME NULL
);

// 3. Session Security
session_start([
    'cookie_lifetime' => 0,
    'cookie_secure' => true,
    'cookie_httponly' => true,
    'cookie_samesite' => 'Strict',
    'use_strict_mode' => true
]);

// 4. Session Regeneration
if (password_verify($password, $user['password_hash'])) {
    session_regenerate_id(true);
    $_SESSION['logged_in'] = true;
    $_SESSION['user_id'] = $user['id'];
    $_SESSION['last_activity'] = time();
}

// 5. CSRF Token
$_SESSION['csrf_token'] = bin2hex(random_bytes(32));
```

**Grading Criteria (10 points):**
- Flow description: 2 points
- Session storage identification: 1 point
- Security measures listed: 2 points
- Three vulnerabilities identified: 3 points (1 each)
- Improvements proposed: 2 points

---

### Answer 1.2: Database Architecture

**Entity-Relationship Diagram:**

```
┌─────────────────────┐
│     CUSTOMERS       │
├─────────────────────┤
│ customer_id (PK)    │
│ age                 │
│ gender              │
│ income              │
│ purchase_amount     │
│ region              │
└──────────┬──────────┘
           │
           │ 1:1
           │
┌──────────┴──────────────────────┐
│  SEGMENTATION_RESULTS           │
├─────────────────────────────────┤
│ customer_id (PK, FK)            │
│ cluster_label                   │
└──────────┬──────────────────────┘
           │
           │ N:1
           │
┌──────────┴──────────────┐
│  CLUSTER_METADATA       │
├─────────────────────────┤
│ cluster_id (PK)         │
│ cluster_name            │
│ description             │
│ avg_age                 │
│ avg_income              │
│ avg_purchase_amount     │
│ customer_count          │
│ age_min                 │
│ age_max                 │
│ income_min              │
│ income_max              │
│ purchase_min            │
│ purchase_max            │
│ dominant_gender         │
│ dominant_region         │
│ business_recommendation │
│ last_updated            │
└─────────────────────────┘
```

**Primary and Foreign Keys:**

1. **customers table:**
   - PK: `customer_id` (auto-increment)
   - FK: None

2. **segmentation_results table:**
   - PK: `customer_id`
   - FK: `customer_id` → customers.customer_id
   - FK: `cluster_label` → cluster_metadata.cluster_id (implicit, not enforced)

3. **cluster_metadata table:**
   - PK: `cluster_id`
   - FK: None

**Purpose of cluster_metadata:**
- Stores aggregate statistics for each cluster
- Enables rich visualization without recalculating stats
- Contains business intelligence (cluster names, descriptions, recommendations)
- Acts as a denormalized cache for performance
- Related to segmentation_results through cluster_label/cluster_id

**Security Implications of db.php:**

1. **Empty Password** (line 6)
   - Root user with no password = major security risk
   - Anyone with database access can read all data

2. **Hardcoded Credentials**
   - Database credentials in source code
   - If code is exposed (e.g., .git folder public), credentials leaked
   - Should use environment variables

3. **Root User**
   - Using root account violates principle of least privilege
   - Should create dedicated user with minimal permissions

4. **No Connection Encryption**
   - PDO connection doesn't use SSL
   - Data transmitted in plaintext

**Three Database Improvements:**

1. **Add Foreign Key Constraints:**
```sql
ALTER TABLE segmentation_results
ADD CONSTRAINT fk_customer
FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
ON DELETE CASCADE;

ALTER TABLE segmentation_results
ADD CONSTRAINT fk_cluster
FOREIGN KEY (cluster_label) REFERENCES cluster_metadata(cluster_id)
ON DELETE SET NULL;
```

2. **Add Indexes for Performance:**
```sql
CREATE INDEX idx_customer_age ON customers(age);
CREATE INDEX idx_customer_income ON customers(income);
CREATE INDEX idx_customer_region ON customers(region);
CREATE INDEX idx_segmentation_cluster ON segmentation_results(cluster_label);
```

3. **Add Audit Trail:**
```sql
CREATE TABLE audit_log (
    id INT AUTO_INCREMENT PRIMARY KEY,
    table_name VARCHAR(50),
    action VARCHAR(10),
    record_id INT,
    user_id INT,
    timestamp DATETIME DEFAULT CURRENT_TIMESTAMP,
    old_values JSON,
    new_values JSON
);
```

**Grading Criteria (15 points):**
- ERD diagram: 4 points (1 per table, 1 for relationships)
- PK/FK identification: 3 points
- cluster_metadata purpose: 2 points
- Security implications: 3 points
- Three improvements: 3 points

---

### Answer 1.3: Request-Response Cycle

**Complete Step-by-Step Flow for "By Age Group":**

1. **Client-Side (Browser):**
   - User selects "By Age Group" from dropdown (index.php:112)
   - User clicks "Show Results" button (index.php:117)
   - Browser submits POST request to `index.php`
   - Form data: `segmentation_type=age_group`

2. **Server-Side Processing:**
   - PHP receives POST request (index.php:11)
   - Session validated (index.php:3) - if not logged in, redirect to login
   - Database connection loaded via `require_once 'db.php'` (index.php:8)
   - Input sanitized: `filter_input(INPUT_POST, 'segmentation_type', FILTER_SANITIZE_STRING)` (index.php:12)
   - Switch statement routes to 'age_group' case (index.php:23)

3. **SQL Query Execution:**
   ```sql
   SELECT
       CASE
           WHEN age BETWEEN 18 AND 25 THEN '18-25'
           WHEN age BETWEEN 26 AND 40 THEN '26-40'
           WHEN age BETWEEN 41 AND 60 THEN '41-60'
           ELSE '61+'
       END AS age_group,
       COUNT(*) AS total_customers,
       ROUND(AVG(income), 2) AS avg_income,
       ROUND(AVG(purchase_amount), 2) AS avg_purchase_amount
   FROM customers
   GROUP BY age_group
   ORDER BY age_group
   ```
   - PDO executes query (index.php:63)
   - Results fetched as associative array (index.php:64)

4. **HTML Generation:**
   - PHP renders HTML page with Bootstrap styling
   - Results displayed in table (index.php:124-142)
   - Data escaped with `htmlspecialchars()` (index.php:137)

5. **JavaScript Processing:**
   - PHP embeds data into JavaScript variables (index.php:162-164):
     ```javascript
     const labels = ["18-25", "26-40", "41-60", "61+"]
     const data = [1200, 2500, 1800, 500] // example
     ```
   - Switch statement generates age_group insights (index.php:189-196)
   - Insights injected into DOM (index.php:242)

6. **Chart Rendering:**
   - Chart type determined: LINE chart for age_group (index.php:246)
   - Chart.js renders main line chart (index.php:248-278)
   - Chart.js renders pie distribution chart (index.php:291-320)

7. **Response to Client:**
   - Browser receives complete HTML page
   - Charts rendered on canvas elements
   - User sees table + insights + 2 charts

**HTTP Method Used:**
- **POST** is used (index.php:11, form method="POST" at line 104)
- **Why POST?**
  - Semantic correctness: Requesting filtered data (not truly idempotent)
  - Security: Segmentation type not visible in URL
  - No browser caching of results
  - Prevents accidental re-submission via URL sharing
  - Note: GET would also work here since it's read-only, but POST is safer

**Error Handling for Failed Queries:**

```php
try {
    $stmt = $pdo->query($sql);
    $results = $stmt->fetchAll(PDO::FETCH_ASSOC);
} catch (PDOException $e) {
    die("Query execution failed: " . $e->getMessage());
}
```

**Error Flow:**
1. If SQL error occurs (syntax error, table missing, etc.)
2. PDO throws `PDOException` (because ERRMODE_EXCEPTION set in db.php:10)
3. Catch block executes (index.php:65-66)
4. `die()` terminates script immediately
5. User sees error message: "Query execution failed: [error details]"
6. Page rendering stops

**Problems with this approach:**
- Exposes technical details to users
- No logging
- Poor UX (no graceful degradation)
- Entire page fails instead of just that section

**Better error handling:**
```php
try {
    $stmt = $pdo->query($sql);
    $results = $stmt->fetchAll(PDO::FETCH_ASSOC);
} catch (PDOException $e) {
    error_log("Segmentation query failed: " . $e->getMessage());
    $results = [];
    $error_message = "Unable to load segmentation data. Please try again later.";
}
```

**Grading Criteria (10 points):**
- Step-by-step flow: 4 points
- HTTP method identification and justification: 2 points
- Sanitization explanation: 1 point
- Data transformation description: 2 points
- Error handling trace: 1 point

---

## Part 2: SQL Query Analysis

### Answer 2.1: Understanding Segmentation Queries

**1. Purpose of CASE Statement:**
- Creates derived column `age_group` by categorizing numeric `age` values
- Transforms continuous variable (age) into discrete categories
- Enables grouping by age ranges instead of individual ages
- Business logic: Creates meaningful segments for marketing

**2. Handling NULL Ages:**

Current query does NOT handle NULLs explicitly:
- If `age IS NULL`, all BETWEEN conditions fail
- Falls through to ELSE clause → categorized as '61+'
- This is INCORRECT - NULL ages should be filtered or labeled separately

**Better approach:**
```sql
SELECT
    CASE
        WHEN age IS NULL THEN 'Unknown'
        WHEN age < 18 THEN 'Under 18'
        WHEN age BETWEEN 18 AND 25 THEN '18-25'
        -- ... rest of cases
    END AS age_group,
    COUNT(*) AS total_customers,
    ROUND(AVG(income), 2) AS avg_income,
    ROUND(AVG(purchase_amount), 2) AS avg_purchase_amount
FROM customers
GROUP BY age_group
ORDER BY
    CASE age_group
        WHEN 'Unknown' THEN 0
        WHEN 'Under 18' THEN 1
        WHEN '18-25' THEN 2
        -- ... etc
    END
```

**3. Rewritten Query with New Age Groups:**

```sql
SELECT
    CASE
        WHEN age BETWEEN 0 AND 17 THEN '0-17'
        WHEN age BETWEEN 18 AND 25 THEN '18-25'
        WHEN age BETWEEN 26 AND 35 THEN '26-35'
        WHEN age BETWEEN 36 AND 50 THEN '36-50'
        WHEN age BETWEEN 51 AND 65 THEN '51-65'
        WHEN age >= 66 THEN '66+'
        ELSE 'Unknown'
    END AS age_group,
    COUNT(*) AS total_customers,
    ROUND(AVG(income), 2) AS avg_income,
    ROUND(AVG(purchase_amount), 2) AS avg_purchase_amount
FROM customers
WHERE age IS NOT NULL
GROUP BY age_group
ORDER BY
    CASE
        WHEN age BETWEEN 0 AND 17 THEN 1
        WHEN age BETWEEN 18 AND 25 THEN 2
        WHEN age BETWEEN 26 AND 35 THEN 3
        WHEN age BETWEEN 36 AND 50 THEN 4
        WHEN age BETWEEN 51 AND 65 THEN 5
        WHEN age >= 66 THEN 6
        ELSE 7
    END
```

**4. Modified Query with Min/Max Purchase:**

```sql
SELECT
    CASE
        WHEN age BETWEEN 18 AND 25 THEN '18-25'
        WHEN age BETWEEN 26 AND 40 THEN '26-40'
        WHEN age BETWEEN 41 AND 60 THEN '41-60'
        ELSE '61+'
    END AS age_group,
    COUNT(*) AS total_customers,
    ROUND(AVG(income), 2) AS avg_income,
    ROUND(AVG(purchase_amount), 2) AS avg_purchase_amount,
    ROUND(MIN(purchase_amount), 2) AS min_purchase,
    ROUND(MAX(purchase_amount), 2) AS max_purchase
FROM customers
GROUP BY age_group
ORDER BY age_group
```

**5. Why ROUND(AVG(income), 2)?**

- **Precision Control:** AVG() returns DECIMAL with many decimal places
- **Readability:** $52,347.8293847 → $52,347.83
- **Consistency:** All monetary values formatted the same way
- **Storage:** Reduces JSON size when data transmitted to frontend
- **Display:** Matches currency format (2 decimal places = cents)

Without ROUND():
```
avg_income: 52347.829384756283
```

With ROUND(AVG(income), 2):
```
avg_income: 52347.83
```

**Grading Criteria (15 points):**
- CASE statement purpose: 2 points
- NULL handling: 3 points
- Rewritten query: 4 points
- Min/max modification: 3 points
- ROUND explanation: 3 points

---

### Answer 2.2: Complex JOIN Operations

**1. Join Type and Reason:**

**Type:** INNER JOIN (implicitly, though written as just "JOIN")

**Explanation:**
- `JOIN` without qualifier defaults to INNER JOIN in MySQL
- Returns only rows where `customer_id` exists in BOTH tables
- Filters out:
  - Customers not yet clustered (in customers but not in segmentation_results)
  - Orphaned cluster assignments (in segmentation_results but not in customers - shouldn't happen)

**Why INNER JOIN is appropriate here:**
- We only want to analyze customers who have been clustered
- Unclustered customers have no cluster_label to group by
- Makes semantic sense: "show me cluster statistics" requires customers to be in clusters

**2. What Happens with Non-Clustered Customers:**

If there are customers in `customers` but not in `segmentation_results`:
- They are **excluded** from the results
- No row returned for them
- They don't affect any cluster statistics
- This is correct behavior (can't show cluster stats for non-clustered customers)

**To find non-clustered customers:**
```sql
SELECT c.*
FROM customers c
LEFT JOIN segmentation_results sr ON c.customer_id = sr.customer_id
WHERE sr.customer_id IS NULL
```

**3. Venn Diagram:**

```
        CUSTOMERS              SEGMENTATION_RESULTS
    ┌────────────────┐        ┌────────────────┐
    │                │        │                │
    │  Unclustered   │        │                │
    │  customers     │        │                │
    │  (excluded)    │        │                │
    │                │        │                │
    │          ┌─────┴────────┴─────┐          │
    │          │                    │          │
    └──────────┤  Clustered         ├──────────┘
               │  customers         │
               │  (RETURNED)        │
               │                    │
               └────────────────────┘

INNER JOIN returns only the overlapping region
```

**4. Modified Query with Dominant Gender:**

```sql
SELECT
    sr.cluster_label,
    COUNT(*) AS total_customers,
    ROUND(AVG(c.income), 2) AS avg_income,
    ROUND(AVG(c.purchase_amount), 2) AS avg_purchase_amount,
    MIN(c.age) AS min_age,
    MAX(c.age) AS max_age,
    -- Subquery method for dominant gender
    (SELECT gender
     FROM customers c2
     JOIN segmentation_results sr2 ON c2.customer_id = sr2.customer_id
     WHERE sr2.cluster_label = sr.cluster_label
     GROUP BY gender
     ORDER BY COUNT(*) DESC
     LIMIT 1
    ) AS dominant_gender
FROM segmentation_results sr
JOIN customers c ON sr.customer_id = c.customer_id
GROUP BY sr.cluster_label
ORDER BY sr.cluster_label
```

**Alternative using window functions (MySQL 8.0+):**
```sql
WITH gender_counts AS (
    SELECT
        sr.cluster_label,
        c.gender,
        COUNT(*) as gender_count,
        ROW_NUMBER() OVER (PARTITION BY sr.cluster_label ORDER BY COUNT(*) DESC) as rn
    FROM segmentation_results sr
    JOIN customers c ON sr.customer_id = c.customer_id
    GROUP BY sr.cluster_label, c.gender
)
SELECT
    sr.cluster_label,
    COUNT(*) AS total_customers,
    ROUND(AVG(c.income), 2) AS avg_income,
    ROUND(AVG(c.purchase_amount), 2) AS avg_purchase_amount,
    MIN(c.age) AS min_age,
    MAX(c.age) AS max_age,
    gc.gender AS dominant_gender
FROM segmentation_results sr
JOIN customers c ON sr.customer_id = c.customer_id
LEFT JOIN gender_counts gc ON sr.cluster_label = gc.cluster_label AND gc.rn = 1
GROUP BY sr.cluster_label, gc.gender
ORDER BY sr.cluster_label
```

**5. Query for Unassigned Customers:**

```sql
-- Method 1: LEFT JOIN with NULL check
SELECT c.*
FROM customers c
LEFT JOIN segmentation_results sr ON c.customer_id = sr.customer_id
WHERE sr.customer_id IS NULL

-- Method 2: NOT EXISTS
SELECT c.*
FROM customers c
WHERE NOT EXISTS (
    SELECT 1
    FROM segmentation_results sr
    WHERE sr.customer_id = c.customer_id
)

-- Method 3: NOT IN (avoid if NULLs possible)
SELECT c.*
FROM customers c
WHERE c.customer_id NOT IN (
    SELECT customer_id
    FROM segmentation_results
)
```

**Performance comparison:**
- Method 1 (LEFT JOIN): Usually fastest, uses indexes well
- Method 2 (NOT EXISTS): Good performance, semantically clear
- Method 3 (NOT IN): Slowest, avoid if NULLs present

**Grading Criteria (15 points):**
- JOIN type identification: 2 points
- JOIN purpose explanation: 2 points
- Non-clustered customer explanation: 2 points
- Venn diagram: 3 points
- Dominant gender query: 4 points
- Unassigned customers query: 2 points

---

[Content continues with remaining sections...]

## Teaching Notes

### Common Student Mistakes

1. **Question 1.1 (Authentication):**
   - Missing session regeneration vulnerability
   - Not recognizing hardcoded credentials as critical
   - Confusing authentication (who are you) with authorization (what can you do)

2. **Question 2.1 (CASE statements):**
   - Forgetting that NULL doesn't match any BETWEEN condition
   - Not handling edge cases (age = 0, negative ages)
   - Incorrect ORDER BY for text-based age groups

3. **Question 2.2 (JOINs):**
   - Confusing INNER vs LEFT JOIN behavior
   - Drawing incorrect Venn diagrams
   - Not testing queries before submission

4. **Security Questions:**
   - Listing XSS but not understanding htmlspecialchars() context
   - Missing SQL injection possibilities even with PDO
   - Not recognizing CSRF vulnerabilities

### Discussion Points for Class

1. **Why use sessions instead of tokens for this app?**
   - Sessions appropriate for traditional web apps
   - Tokens (JWT) better for APIs/mobile apps
   - Trade-offs: stateful vs stateless

2. **Is this k-means implementation production-ready?**
   - Pure PHP → portable, no dependencies
   - But: slower than numpy/scikit-learn
   - Consider: Python for batch, PHP for web interface
   - Hybrid approach: PHP calls Python script

3. **When to denormalize (cluster_metadata table)?**
   - Read-heavy workloads benefit from denormalization
   - Trade-off: consistency vs performance
   - Could use materialized views instead

### Extension Activities

1. **Add OAuth2 login** (Google, Facebook)
2. **Implement real-time clustering** with WebSockets
3. **Build mobile app** consuming this as API
4. **Add A/B testing framework** for marketing campaigns
5. **Machine learning**: Compare k-means vs hierarchical clustering

### Assessment Calibration

**Grade Distribution Guidelines:**
- A (90-100%): Comprehensive answers, working code, creative solutions
- B (80-89%): Good understanding, minor gaps, some working code
- C (70-79%): Basic understanding, significant gaps, minimal code
- D (60-69%): Incomplete understanding, many errors
- F (<60%): Did not demonstrate sufficient knowledge

**Red Flags for Academic Dishonesty:**
- Identical phrasing across multiple submissions
- Code that uses techniques not covered in class
- Perfect answers with no working code demonstrations
- Inconsistent quality between sections

---

## Sample Grading Sheet

| Student: _________________ | Score | Max | Notes |
|----------------------------|-------|-----|-------|
| **Part 1: Architecture** | | 90 | |
| 1.1 Authentication | | 10 | |
| 1.2 Database Architecture | | 15 | |
| 1.3 Request-Response | | 10 | |
| **Part 2: SQL** | | | |
| 2.1 Segmentation Queries | | 15 | |
| 2.2 JOIN Operations | | 15 | |
| 2.3 Query Optimization | | 10 | |
| **Part 3: Security** | | | |
| 3.1 Input Validation | | 15 | |
| 3.2 XSS Prevention | | 10 | |
| 3.3 Session Security | | 10 | |
| **Part 4: K-Means** | | | |
| 4.1 Algorithm Understanding | | 20 | |
| 4.2 Complexity Analysis | | 15 | |
| 4.3 Business Logic | | 15 | |
| **Part 5: Frontend** | | | |
| 5.1 Chart.js | | 15 | |
| 5.2 Insights Generation | | 15 | |
| 5.3 Advanced Visualizations | | 15 | |
| **Part 6: Code Quality** | | | |
| 6.1 Code Review | | 20 | |
| 6.2 Error Handling | | 10 | |
| 6.3 Scalability | | 15 | |
| **Part 7: Enhancements** | | | |
| 7.1 Export Functionality | | 20 | |
| 7.2 Advanced Segmentation | | 20 | |
| 7.3 API Development | | 20 | |
| **Part 8: Testing** | | | |
| 8.1 Unit Testing | | 15 | |
| 8.2 Integration Testing | | 10 | |
| 8.3 UAT | | 10 | |
| **Part 9: Performance** | | | |
| 9.1 Database Optimization | | 15 | |
| 9.2 Frontend Performance | | 10 | |
| 9.3 Code Profiling | | 10 | |
| **Part 10: Business Intelligence** | | | |
| 10.1 Marketing Campaigns | | 15 | |
| 10.2 Executive Dashboard | | 15 | |
| 10.3 Competitive Analysis | | 10 | |
| **Code Quality** | | 15 | |
| **Documentation** | | 10 | |
| **TOTAL** | | 460 | |
| **Bonus: Presentation** | | +10 | |
| **FINAL GRADE** | | | |

---

**END OF INSTRUCTOR GUIDE**
