# Code Quality & Security Playbook
## Proactive Repository Monitoring with SonarQube



---

## Initial Setup

### Phase 1: Tool Installation
**Install SonarQube Server**
```bash
# Docker installation (recommended for quick start)
docker run -d --name sonarqube \
  -p 9000:9000 \
  -e SONAR_ES_BOOTSTRAP_CHECKS_DISABLE=true \
  sonarqube:latest
```

**Install Additional Tools**
- **OWASP Dependency-Check**: For vulnerability scanning
- **ESLint/Prettier**: For JavaScript/TypeScript
- **Checkstyle/PMD**: For Java
- **Pylint/Bandit**: For Python
- **RuboCop**: For Ruby

### Phase 2: Project Configuration

**Create sonar-project.properties**
```properties
sonar.projectKey=your-project-key
sonar.projectName=Your Project Name
sonar.projectVersion=1.0
sonar.sources=src
sonar.tests=tests
sonar.language=java
sonar.sourceEncoding=UTF-8
sonar.exclusions=**/node_modules/**,**/vendor/**,**/*.test.js
```

---

## Quality Gates Configuration

### Define Quality Gate Thresholds

**Critical Thresholds (Must Pass)**
```yaml
quality_gate:
  conditions:
    # Security
    - metric: vulnerabilities
      operator: GREATER_THAN
      error: 0
    
    # Reliability
    - metric: bugs
      operator: GREATER_THAN
      error: 0
    
    # Coverage
    - metric: coverage
      operator: LESS_THAN
      error: 80
    
    # Duplications
    - metric: duplicated_lines_density
      operator: GREATER_THAN
      error: 3
    
    # Maintainability
    - metric: code_smells
      operator: GREATER_THAN
      error: 10
    
    # Security Hotspots
    - metric: security_hotspots_reviewed
      operator: LESS_THAN
      error: 100
```

**Warning Thresholds**
```yaml
warnings:
  - metric: complexity
    threshold: 15
  - metric: cognitive_complexity
    threshold: 15
  - metric: comment_lines_density
    threshold: 20
```

---

## Custom Rules by Domain

### 1. Security Rules

**Rule: No Hardcoded Credentials**
```xml
<!-- Custom rule template -->
<rule>
  <key>no-hardcoded-credentials</key>
  <name>No Hardcoded Credentials</name>
  <severity>BLOCKER</severity>
  <description>
    Credentials should not be hardcoded in source code.
    Use environment variables or secret management systems.
  </description>
  <tag>security</tag>
  <tag>credentials</tag>
</rule>
```

**Detection Pattern (Regex)**
```regex
(password|passwd|pwd|secret|api[_-]?key|token)\s*[=:]\s*["'][^"']{8,}["']
```

**Rule: SQL Injection Prevention**
```java
// BAD - Flagged by rule
String query = "SELECT * FROM users WHERE id = " + userId;

// GOOD - Passes rule
PreparedStatement stmt = conn.prepareStatement("SELECT * FROM users WHERE id = ?");
stmt.setInt(1, userId);
```

**Rule: Insecure Cryptography**
```python
# BAD - Flagged by rule
from Crypto.Cipher import DES  # Weak algorithm

# GOOD - Passes rule
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes
cipher = Cipher(algorithms.AES(key), modes.GCM(iv))
```

### 2. Code Quality Rules

**Rule: Maximum Method Complexity**
```yaml
rule:
  name: Maximum Cyclomatic Complexity
  threshold: 10
  scope: method
  severity: MAJOR
  
  rationale: |
    Methods with high cyclomatic complexity are difficult to test
    and maintain. Break down complex methods into smaller units.
```

**Rule: No Magic Numbers**
```javascript
// BAD - Flagged by rule
if (user.age > 18) {
  // What does 18 mean?
}

// GOOD - Passes rule
const MINIMUM_AGE = 18;
if (user.age > MINIMUM_AGE) {
  // Clear intent
}
```

**Rule: Maximum Class Length**
```yaml
rule:
  name: Maximum Class Length
  threshold: 300
  unit: lines
  severity: MAJOR
  exceptions:
    - "*Controller.java"  # Controllers may be longer
    - "*Config.java"      # Config files may be longer
```

### 3. Naming Convention Rules

**Rule: Class Naming**
```yaml
patterns:
  class_name:
    pattern: "^[A-Z][a-zA-Z0-9]*$"
    examples:
      good:
        - UserService
        - ProductController
        - DataRepository
      bad:
        - userService
        - product_controller
        - dataRepo
```

**Rule: Method Naming**
```yaml
patterns:
  method_name:
    pattern: "^[a-z][a-zA-Z0-9]*$"
    boolean_prefix: "^(is|has|should|can|will)[A-Z]"
    examples:
      good:
        - getUserById
        - isActive
        - hasPermission
      bad:
        - GetUser
        - active
        - checkPermission  # Use 'hasPermission'
```

**Rule: Constant Naming**
```yaml
patterns:
  constant_name:
    pattern: "^[A-Z][A-Z0-9_]*$"
    examples:
      good:
        - MAX_RETRY_COUNT
        - API_BASE_URL
        - DEFAULT_TIMEOUT
      bad:
        - maxRetryCount
        - ApiBaseUrl
```

### 4. Testing Rules

**Rule: Minimum Test Coverage**
```yaml
coverage_rules:
  overall:
    minimum: 80%
    target: 90%
  
  by_type:
    unit_tests: 85%
    integration_tests: 70%
  
  exclusions:
    - "**/*Config.java"
    - "**/*DTO.java"
    - "**/models/**"
```

**Rule: Test Naming Convention**
```yaml
test_naming:
  pattern: "^test[A-Z].*|^should[A-Z].*|.*_should_.*"
  
  examples:
    good:
      - testUserCreation
      - shouldReturnErrorWhenInvalidEmail
      - user_creation_should_validate_email
    bad:
      - test1
      - userTest
      - checkUser
```

**Rule: No Empty Tests**
```java
// BAD - Flagged by rule
@Test
public void testSomething() {
  // Empty test body
}

// GOOD - Passes rule
@Test
public void shouldReturnTrueWhenUserIsActive() {
  User user = new User(true);
  assertTrue(user.isActive());
}
```

### 5. Documentation Rules

**Rule: Public API Documentation**
```yaml
documentation_rules:
  public_methods:
    require_javadoc: true
    required_tags:
      - "@param"
      - "@return"
      - "@throws"
  
  classes:
    require_description: true
    min_length: 20
```

**Example**
```java
// BAD - Flagged by rule
public User getUser(int id) {
  return repository.findById(id);
}

// GOOD - Passes rule
/**
 * Retrieves a user by their unique identifier.
 * 
 * @param id the unique identifier of the user
 * @return the User object if found
 * @throws UserNotFoundException if no user exists with the given id
 */
public User getUser(int id) throws UserNotFoundException {
  return repository.findById(id)
    .orElseThrow(() -> new UserNotFoundException(id));
}
```

### 6. Error Handling Rules

**Rule: No Generic Exception Catching**
```java
// BAD - Flagged by rule
try {
  processData();
} catch (Exception e) {
  // Too generic
}

// GOOD - Passes rule
try {
  processData();
} catch (IOException e) {
  logger.error("Failed to read file", e);
  throw new DataProcessingException("Cannot process data", e);
} catch (ValidationException e) {
  logger.warn("Invalid data format", e);
  return ValidationResult.invalid(e.getMessage());
}
```

**Rule: No Swallowed Exceptions**
```python
# BAD - Flagged by rule
try:
    risky_operation()
except Exception:
    pass  # Exception swallowed

# GOOD - Passes rule
try:
    risky_operation()
except SpecificException as e:
    logger.error(f"Operation failed: {e}")
    raise
```

### 7. Performance Rules

**Rule: String Concatenation in Loops**
```java
// BAD - Flagged by rule
String result = "";
for (String item : items) {
  result += item;  // Inefficient
}

// GOOD - Passes rule
StringBuilder result = new StringBuilder();
for (String item : items) {
  result.append(item);
}
```

**Rule: Database N+1 Query Detection**
```python
# BAD - Flagged by rule (if detectable via static analysis)
users = User.objects.all()
for user in users:
    user.profile  # Triggers additional query per user

# GOOD - Passes rule
users = User.objects.select_related('profile').all()
for user in users:
    user.profile  # No additional query
```

---

## CI/CD Integration

### GitHub Actions Workflow

```yaml
name: Code Quality Check

on:
  pull_request:
    branches: [ main, develop ]
  push:
    branches: [ main ]

jobs:
  sonarqube:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
      with:
        fetch-depth: 0  # Full history for better analysis
    
    - name: Set up JDK 17
      uses: actions/setup-java@v3
      with:
        java-version: '17'
        distribution: 'temurin'
    
    - name: Cache SonarQube packages
      uses: actions/cache@v3
      with:
        path: ~/.sonar/cache
        key: ${{ runner.os }}-sonar
    
    - name: Run Tests with Coverage
      run: |
        mvn clean verify
    
    - name: SonarQube Scan
      env:
        SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
        SONAR_HOST_URL: ${{ secrets.SONAR_HOST_URL }}
      run: |
        mvn sonar:sonar \
          -Dsonar.projectKey=your-project \
          -Dsonar.qualitygate.wait=true
    
    - name: Dependency Check
      run: |
        mvn org.owasp:dependency-check-maven:check
    
    - name: Upload Reports
      if: always()
      uses: actions/upload-artifact@v3
      with:
        name: quality-reports
        path: |
          target/sonar
          target/dependency-check-report.html
```

### GitLab CI Configuration

```yaml
stages:
  - test
  - quality
  - security

variables:
  SONAR_USER_HOME: "${CI_PROJECT_DIR}/.sonar"
  GIT_DEPTH: "0"

test:
  stage: test
  script:
    - mvn clean verify
  artifacts:
    paths:
      - target/
    reports:
      junit: target/surefire-reports/TEST-*.xml

sonarqube-check:
  stage: quality
  image: maven:3.8-openjdk-17
  cache:
    key: "${CI_JOB_NAME}"
    paths:
      - .sonar/cache
  script:
    - mvn sonar:sonar
      -Dsonar.qualitygate.wait=true
      -Dsonar.projectKey=${CI_PROJECT_NAME}
  only:
    - merge_requests
    - main

dependency-check:
  stage: security
  script:
    - mvn org.owasp:dependency-check-maven:check
  artifacts:
    paths:
      - target/dependency-check-report.html
    expire_in: 1 week
```

### Pre-commit Hooks

**Install pre-commit framework**
```bash
pip install pre-commit
```

**Create .pre-commit-config.yaml**
```yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.4.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: check-added-large-files
        args: ['--maxkb=1000']
      - id: detect-private-key
  
  - repo: https://github.com/psf/black
    rev: 23.3.0
    hooks:
      - id: black
  
  - repo: https://github.com/pycqa/pylint
    rev: v3.0.0a6
    hooks:
      - id: pylint
        args: ['--max-line-length=120']
  
  - repo: local
    hooks:
      - id: sonar-scanner
        name: SonarQube Local Scan
        entry: sonar-scanner
        language: system
        pass_filenames: false
```

---

## Team Workflows

### Developer Workflow

**Step 1: Before Coding**
```bash
# Pull latest quality rules
git pull origin main

# Update pre-commit hooks
pre-commit install
pre-commit autoupdate
```

**Step 2: During Development**
```bash
# Run local analysis frequently
mvn sonar:sonar -Dsonar.host.url=http://localhost:9000

# Check coverage
mvn jacoco:report
open target/site/jacoco/index.html
```

**Step 3: Before Committing**
```bash
# Pre-commit hooks run automatically
git commit -m "Your message"

# If hooks fail, fix issues and retry
```

**Step 4: Pull Request**
- CI pipeline runs automatically
- Review SonarQube report in PR comments
- Address all blocker and critical issues
- Aim for zero new issues

### Code Review Checklist

**Automated Checks**
- [ ] All quality gates passed
- [ ] No new security vulnerabilities
- [ ] Code coverage maintained or improved
- [ ] No new code smells introduced
- [ ] All tests passing

**Manual Review**
- [ ] Business logic correctness
- [ ] Error handling appropriateness
- [ ] Performance considerations
- [ ] Documentation clarity
- [ ] Test quality and coverage

### Issue Remediation Priority

**Priority 1: Blockers (Fix Immediately)**
- Security vulnerabilities
- Critical bugs
- Build-breaking issues

**Priority 2: Critical (Fix Within 24h)**
- Major bugs
- Security hotspots
- Significant performance issues

**Priority 3: Major (Fix Within Sprint)**
- Code smells affecting maintainability
- Missing test coverage
- Documentation gaps

**Priority 4: Minor (Address in Backlog)**
- Style violations
- Minor improvements
- Nice-to-have refactorings

---

## Monitoring & Reporting

### Daily Dashboard

**Key Metrics to Track**
```yaml
dashboard_metrics:
  health_score:
    - Overall quality gate status
    - Trend over last 30 days
  
  security:
    - Vulnerabilities count
    - Security hotspots reviewed
    - Dependency vulnerabilities
  
  reliability:
    - Bugs count by severity
    - Test success rate
    - Code coverage percentage
  
  maintainability:
    - Technical debt ratio
    - Code smells density
    - Duplication percentage
  
  velocity:
    - New issues introduced
    - Issues resolved
    - Average resolution time
```

### Weekly Report Template

```markdown
# Weekly Code Quality Report - Week XX, 2025

## Executive Summary
- Quality Gate Status: ✅ Passing / ❌ Failing
- Overall Health: [A/B/C/D/E]
- Technical Debt: [Hours/Days]

## Key Achievements
- Issues resolved: XX
- Coverage improved: +X%
- Vulnerabilities fixed: XX

## Areas of Concern
- New vulnerabilities: XX
- Declining coverage in: [modules]
- Aging issues: XX (>30 days old)

## Action Items
1. [Specific action with owner and due date]
2. [Specific action with owner and due date]

## Trends (vs. Previous Week)
- Quality Score: ↑/↓/→
- Coverage: ↑/↓/→
- Technical Debt: ↑/↓/→
```

### Alerting Configuration

**Set up alerts for:**
```yaml
alerts:
  email:
    - Quality gate failed
    - New blocker/critical issue
    - Coverage drops below threshold
  
  slack:
    - Daily summary
    - Pull request analysis complete
    - New security vulnerability
  
  dashboard:
    - Real-time quality gate status
    - Active issues by severity
    - Team comparison metrics
```

---

## Continuous Improvement

### Monthly Review Process

**Agenda**
1. Review quality trends
2. Discuss top recurring issues
3. Update rules and thresholds
4. Share best practices
5. Identify training needs

**Actions**
- Adjust quality gates based on team maturity
- Add custom rules for recurring issues
- Retire rules that are no longer relevant
- Update documentation and playbook

### Metrics for Success

**Leading Indicators**
- Increasing test coverage
- Decreasing cycle time for issue resolution
- Increasing pre-commit hook usage

**Lagging Indicators**
- Decreasing production bugs
- Decreasing security incidents
- Improving code review speed

---

## Appendix

### Tool Versions
- SonarQube: 10.x (LTS)
- SonarScanner: 5.x
- OWASP Dependency-Check: 8.x

### Useful Commands

```bash
# Run SonarQube analysis
mvn sonar:sonar

# Generate coverage report
mvn jacoco:report

# Check dependencies
mvn dependency-check:check

# Update dependencies
mvn versions:display-dependency-updates

# Export quality profile
curl -u admin:admin http://localhost:9000/api/qualityprofiles/export?language=java > profile.xml

# Import quality profile
curl -u admin:admin -F "backup=@profile.xml" http://localhost:9000/api/qualityprofiles/restore
```

### Resources
- [SonarQube Documentation](https://docs.sonarqube.org/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [Clean Code Principles](https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882)
