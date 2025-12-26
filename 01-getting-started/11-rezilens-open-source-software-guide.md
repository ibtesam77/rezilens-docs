# Rezilens Open Source Software Compliance Guide


| Version | Date      | Author | Changes         |
| ------- | --------- | ------ | --------------- |
| 1.0     | Oct. 2025 | CTO    | Initial version |

Owner: Mohameden

This document establishes guidelines for using open source software (OSS) in our projects to ensure legal compliance and minimize risk.

### Scope

Applies to all third-party open source libraries, frameworks, and tools used in development, production, and distribution.

### Key Principles

- **Transparency**: All dependencies must be documented
- **Compliance**: All license obligations must be met
- **Risk Management**: Incompatible licenses must be avoided
- **Attribution**: Proper credit must be given to original authors

---

## License Classification

### Permissive Licenses (Low Risk - Generally Approved)

These licenses allow broad usage with minimal restrictions:

- **MIT License**: Requires only copyright notice and license text
- **Apache 2.0**: Requires copyright notice, includes patent grant
- **BSD (2-Clause, 3-Clause)**: Similar to MIT with some variations
- **ISC**: Very permissive, similar to MIT

**Obligations**: Include original copyright notice and license text in distribution

### Weak Copyleft Licenses (Medium Risk - Requires Review)

These licenses have limited copyleft provisions:

- **LGPL (Lesser GPL)**: Copyleft applies only to the library itself
- **MPL (Mozilla Public License)**: File-level copyleft
- **EPL (Eclipse Public License)**: Similar to MPL

**Obligations**: Source code of modified library must be made available; linking is generally permitted

### Strong Copyleft Licenses (High Risk - Requires Legal Review)

These licenses require derivative works to use the same license:

- **GPL v2/v3**: Entire application must be open sourced if distributed
- **AGPL**: GPL requirements plus network use triggers obligations
- **CC-BY-SA**: ShareAlike requirement for creative works

**Obligations**: Entire codebase may need to be open sourced; consult legal counsel

### Proprietary/Custom Licenses (Highest Risk - Case-by-Case Review)

- Non-standard or custom licenses
- "Source available" but not open source
- Licenses with field-of-use restrictions

**Action Required**: Legal review mandatory before use

---

## Approval Process

### Decision Tree Flowchart

Use this decision tree to evaluate any new open source dependency:

```mermaid
graph TD
    Start([New Open Source Dependency Needed]) --> Identify[Identify the License]
    
    Identify --> HasLicense{License Found?}
    HasLicense -->|No| Reject[❌ REJECT - No Clear License]
    HasLicense -->|Yes| CheckType[Determine License Type]
    
    CheckType --> LicenseType{What Type?}
    
    LicenseType -->|Permissive| PermissiveFlow[MIT, Apache 2.0, BSD, ISC]
    LicenseType -->|Weak Copyleft| WeakCopyleft[LGPL, MPL, EPL]
    LicenseType -->|Strong Copyleft| StrongCopyleft[GPL, AGPL]
    LicenseType -->|Custom/Proprietary| CustomLicense[Non-standard License]
    LicenseType -->|Unknown| Reject
    
    PermissiveFlow --> Modifying{Will you modify<br/>the code?}
    Modifying -->|No| PermissiveUse[Use as-is]
    Modifying -->|Yes| PermissiveModify[Modified version]
    
    PermissiveUse --> AutoApprove[✅ AUTO-APPROVED]
    PermissiveModify --> TeamReview1[Team Lead Review]
    TeamReview1 --> AddAttribution1[Add to Attribution File]
    
    WeakCopyleft --> LinkingMethod{How will you<br/>use it?}
    LinkingMethod -->|Dynamic Linking| DynamicLink[Linking as library]
    LinkingMethod -->|Static Linking| StaticLink[Bundled in binary]
    LinkingMethod -->|Modifying Code| ModifyWeak[Changing library code]
    
    DynamicLink --> TeamReview2[Team Lead Review Required]
    StaticLink --> TeamReview2
    ModifyWeak --> LegalReview1[⚠️ Legal Review Required]
    
    TeamReview2 --> SourceAvailable{Can you provide<br/>library source?}
    SourceAvailable -->|Yes| ApprovedWeak[✅ APPROVED with Conditions]
    SourceAvailable -->|No| Reject
    
    StrongCopyleft --> Distribution{Will you<br/>distribute software?}
    Distribution -->|No - Internal Only| InternalUse[Internal use only]
    Distribution -->|Yes| DistributionType{Distribution<br/>Type?}
    
    InternalUse --> AGPL{Is it AGPL?}
    AGPL -->|Yes| AGPLNetwork{Accessible over<br/>network?}
    AGPL -->|No GPL/GPL2/GPL3| LegalReview2[⚠️ Legal Review Required]
    
    AGPLNetwork -->|Yes| MustOpenSource[Must Open Source]
    AGPLNetwork -->|No| LegalReview2
    
    DistributionType -->|Commercial/Proprietary| MustOpenSource
    DistributionType -->|Open Source Product| CompatibleLicense{Compatible with<br/>your license?}
    
    CompatibleLicense -->|Yes| ApprovedGPL[✅ APPROVED - Must Open Source]
    CompatibleLicense -->|No| Reject
    
    MustOpenSource --> Acceptable{Acceptable to<br/>open source?}
    Acceptable -->|Yes| ApprovedGPL
    Acceptable -->|No| FindAlternative[❌ Find Alternative]
    
    CustomLicense --> LegalReview3[⚠️ Legal Review MANDATORY]
    LegalReview3 --> LegalDecision{Legal Approval?}
    LegalDecision -->|Approved| ApprovedCustom[✅ APPROVED with Conditions]
    LegalDecision -->|Rejected| Reject
    
    LegalReview1 --> LegalDecision
    LegalReview2 --> LegalDecision
    
    AutoApprove --> Document[Document in Tracking System]
    ApprovedWeak --> Document
    ApprovedGPL --> Document
    ApprovedCustom --> Document
    AddAttribution1 --> Document
    
    Document --> AddFiles[Update Required Files]
    AddFiles --> UpdateLICENSE[Update THIRD-PARTY-LICENSES.md]
    UpdateLICENSE --> UpdateNOTICE[Update NOTICE if needed]
    UpdateNOTICE --> Copyright[Include Copyright Notices]
    Copyright --> Done([✅ Compliant & Ready to Use])
    
    Reject --> Alternative[Search for Alternative]
    FindAlternative --> Alternative
    Alternative --> Start
    
    style Start fill:#e1f5ff
    style Done fill:#d4edda
    style Reject fill:#f8d7da
    style FindAlternative fill:#f8d7da
    style MustOpenSource fill:#fff3cd
    style AutoApprove fill:#d4edda
    style ApprovedWeak fill:#d4edda
    style ApprovedGPL fill:#d4edda
    style ApprovedCustom fill:#d4edda
    style LegalReview1 fill:#fff3cd
    style LegalReview2 fill:#fff3cd
    style LegalReview3 fill:#fff3cd
    style TeamReview1 fill:#cfe2ff
    style TeamReview2 fill:#cfe2ff
```

### Step 1: License Identification

Before adding any dependency:

1. Identify the license(s) - check LICENSE, README, or package.json/package metadata
2. Review license compatibility with your project's license
3. Document the license in your dependency tracking system

### Step 2: Risk Assessment

**Low Risk (Auto-Approved)**

- Permissive licenses (MIT, Apache 2.0, BSD, ISC)
- Used as-is without modification
- Not redistributed in source form

**Medium Risk (Team Lead Approval)**

- Weak copyleft licenses (LGPL, MPL)
- Modified permissive licensed code
- Statically linked libraries

**High Risk (Legal Review Required)**

- Strong copyleft licenses (GPL, AGPL)
- Custom or proprietary licenses
- License conflicts or ambiguities
- Patents or trademark concerns

### Step 3: Documentation

Record in your dependency tracker:

- Package name and version
- License type
- Approval date and approver
- Specific obligations
- Compliance status

---

## Practical Example: Step-by-Step Walkthrough

Let's walk through a real-world example of evaluating and integrating an open source dependency.

### Scenario

Your team is building a web application and wants to add **Express.js** for the backend server framework. Let's go through the complete compliance process.

### Step 1: Identify the License

**Actions Taken:**

1. Visit the Express.js GitHub repository: https://github.com/expressjs/express
2. Locate the LICENSE file in the root directory
3. Read the license text

**Findings:**

```
MIT License

Copyright (c) 2009-2014 TJ Holowaychuk <tj@vision-media.ca>
Copyright (c) 2013-2014 Roman Shtylman <shtylman+expressjs@gmail.com>
Copyright (c) 2014-2015 Douglas Christopher Wilson <doug@somethingdoug.com>

Permission is hereby granted, free of charge, to any person obtaining
a copy of this software...
```

**Result:** Express.js uses the **MIT License** (permissive license)

### Step 2: Follow the Decision Tree

**Question 1:** License Found?

- **Answer:** Yes ✅

**Question 2:** What Type?

- **Answer:** Permissive (MIT)

**Question 3:** Will you modify the code?

- **Answer:** No, we'll use Express as-is via npm

**Decision:** Following the flowchart → **AUTO-APPROVED** ✅

### Step 3: Document the Decision

**Create/Update Tracking Record:**

In your dependency tracking spreadsheet or system:

|Package Name|Version|License|Compatible?|Obligations|Status|Approved By|Date|
|---|---|---|---|---|---|---|---|
|express|4.18.2|MIT|✅ Yes|Attribution required|✅ Compliant|Auto-approved|2024-10-04|

### Step 4: Update Repository Files

#### A. Update THIRD-PARTY-LICENSES.md

Add the following entry:

```markdown
## Express.js - v4.18.2

- **License**: MIT License
- **Copyright**: 
  - Copyright (c) 2009-2014 TJ Holowaychuk <tj@vision-media.ca>
  - Copyright (c) 2013-2014 Roman Shtylman <shtylman+expressjs@gmail.com>
  - Copyright (c) 2014-2015 Douglas Christopher Wilson <doug@somethingdoug.com>
- **Repository**: https://github.com/expressjs/express
- **Usage**: Backend web application framework for handling HTTP requests and routing
- **License Text**: 

MIT License

Permission is hereby granted, free of charge, to any person obtaining
a copy of this software and associated documentation files (the
"Software"), to deal in the Software without restriction, including
without limitation the rights to use, copy, modify, merge, publish,
distribute, sublicense, and/or sell copies of the Software, and to
permit persons to whom the Software is furnished to do so, subject to
the following conditions:

The above copyright notice and this permission notice shall be
included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE
LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION
OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION
WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
```

#### B. Install the Dependency

```bash
npm install express --save
```

#### C. Verify License Compliance (Automated)

```bash
# Run license checker to verify
npx license-checker --summary

# Expected output should show:
# ├─ MIT: 150
# └─ ISC: 20
# (No GPL or other incompatible licenses)
```

### Step 5: Final Compliance Check

**Pre-deployment Checklist:**

- [x] License identified and documented
- [x] License is compatible with our project (MIT with MIT = ✅)
- [x] Added to THIRD-PARTY-LICENSES.md
- [x] Copyright notices preserved
- [x] No modifications to Express code
- [x] Automated scan shows no issues
- [x] Ready for production use

### Step 6: Ongoing Maintenance

**When Updating Express:**

1. **Check for license changes** (rare, but possible)
    
    ```bash
    npm info express@5.0.0 license
    ```
    
2. **Update version in THIRD-PARTY-LICENSES.md**
    
    ```markdown
    ## Express.js - v5.0.0  # Updated version
    ```
    
3. **Re-run license checker**
    
    ```bash
    npx license-checker --summary
    ```
    
4. **Update tracking spreadsheet** with new version and date
    

---

## Counter-Example: When to Reject a Dependency

### Scenario: GPL-Licensed Database Library

**Situation:** Your team wants to use a database ORM that's licensed under **GPL v3** for a proprietary SaaS application.

**Following the Decision Tree:**

1. **License Found?** Yes - GPL v3
2. **What Type?** Strong Copyleft
3. **Will you distribute software?** Yes (SaaS deployment)
4. **Distribution Type?** Commercial/Proprietary
5. **Result:** Must Open Source entire codebase

**Question:** Acceptable to open source your proprietary application?

- **Answer:** No ❌

**Decision:** **REJECTED** - Find Alternative

**Alternative Actions:**

1. Search for MIT/Apache licensed ORM (e.g., Sequelize, TypeORM, Prisma)
2. Consider commercial dual-license option if available
3. Build minimal abstraction layer yourself
4. Consult legal team about LGPL alternatives

**Documentation:**

```
Dependency Evaluation: [GPL ORM Name]
Status: REJECTED
Reason: GPL v3 license incompatible with proprietary distribution
Alternative Chosen: Prisma (Apache 2.0)
Date: 2024-10-04
```

---

## Repository Requirements

### Required Files

#### 1. LICENSE

```
Place your project's license in the root directory as 'LICENSE' or 'LICENSE.md'
```

#### 2. NOTICE (if using Apache 2.0 or similar)

```
Include attribution for all dependencies requiring attribution
List all copyright holders
Include any required legal notices
```

#### 3. THIRD-PARTY-LICENSES.md or ATTRIBUTIONS.md

Create a file documenting all dependencies:

```markdown
# Third-Party Software

This project uses the following open source software:

## Production Dependencies

### [Package Name] - [Version]
- **License**: MIT
- **Copyright**: Copyright (c) [Year] [Author]
- **Usage**: [Brief description of how it's used]
- **License Text**: [Link to license or full text]

[Repeat for each dependency]

## Development Dependencies
[Same format as above]
```

#### 4. README.md Updates

Include a section like:

```markdown
## License

This project is licensed under the [Your License] - see the LICENSE file for details.

## Third-Party Software

This project includes third-party software. See THIRD-PARTY-LICENSES.md for details.
```

### Package Configuration Updates

#### For Node.js (package.json):

```json
{
  "license": "MIT",
  "scripts": {
    "license-check": "npx license-checker --summary",
    "license-report": "npx license-checker --json > licenses.json"
  }
}
```

#### For Python (setup.py or pyproject.toml):

```python
# setup.py
setup(
    name="your-project",
    license="MIT",
    # ...
)
```

#### For Java (pom.xml):

```xml
<licenses>
  <license>
    <name>MIT License</name>
    <url>https://opensource.org/licenses/MIT</url>
  </license>
</licenses>
```

---

## Dependency Tracking

### Automated Tools

**For JavaScript/Node.js:**

- `license-checker`: Scan npm dependencies
- `licensee`: GitHub's license detection tool
- `FOSSA`: Commercial compliance tool

**For Python:**

- `pip-licenses`: Generate license reports
- `scancode-toolkit`: Comprehensive scanning

**For Java:**

- `license-maven-plugin`: Maven license management
- `gradle-license-plugin`: Gradle license management

**Multi-Language:**

- `FOSSA`: Commercial solution
- `WhiteSource/Mend`: Commercial solution
- `Snyk`: Security and license scanning

### Manual Tracking Template

Create a spreadsheet or use this markdown table:

```markdown
| Package Name | Version | License | Compatible? | Obligations | Status | Last Reviewed |
|--------------|---------|---------|-------------|-------------|--------|---------------|
| express | 4.18.2 | MIT | ✅ Yes | Attribution | ✅ Compliant | 2024-01-15 |
| react | 18.2.0 | MIT | ✅ Yes | Attribution | ✅ Compliant | 2024-01-15 |
```

---

## Compliance Checklist

### Before Adding a New Dependency

- [ ] License is identified and documented
- [ ] License is compatible with project license
- [ ] No known security vulnerabilities
- [ ] Actively maintained (commits within last year)
- [ ] Required approvals obtained
- [ ] Added to dependency tracking system

### Before Each Release

- [ ] All dependencies documented in THIRD-PARTY-LICENSES.md
- [ ] LICENSE file present and up-to-date
- [ ] NOTICE file updated (if required)
- [ ] Copyright notices included in distributed files
- [ ] License compatibility verified
- [ ] No GPL/AGPL code in proprietary distributions
- [ ] Source code availability requirements met (if any)
- [ ] Automated license scan completed
- [ ] Legal review completed (if required)

### Quarterly Review

- [ ] Update dependency versions
- [ ] Review deprecated packages
- [ ] Re-scan for license changes
- [ ] Archive compliance documentation
- [ ] Update internal policies if needed

---

## Common Pitfalls

### License Incompatibility

**Problem**: Mixing GPL code with proprietary code **Solution**: Use permissive alternatives or restructure as separate services

### Missing Attribution

**Problem**: Forgetting to include copyright notices **Solution**: Automate attribution file generation

### Transitive Dependencies

**Problem**: Not checking licenses of dependencies' dependencies **Solution**: Use automated scanning tools

### License Changes

**Problem**: Package changes license in newer versions **Solution**: Lock dependency versions and review before updating

### Dynamic Linking vs. Static Linking

**Problem**: Unclear how LGPL applies to your use case **Solution**: Document linking method; consult legal if uncertain

### Cloud/SaaS Deployment

**Problem**: Uncertain if AGPL applies to internal use **Solution**: AGPL triggers on network use; use alternatives for proprietary SaaS

### Dual Licensing

**Problem**: Package offers commercial + open source license **Solution**: Clearly document which license you're using

---

## Implementation Steps

### Immediate Actions

1. **Audit Current Dependencies**
    
    ```bash
    # For Node.js
    npx license-checker --summary
    
    # For Python
    pip-licenses
    ```
    
2. **Create Required Files**
    
    - Add LICENSE file
    - Create THIRD-PARTY-LICENSES.md
    - Update README.md
3. **Document Findings**
    
    - List all dependencies
    - Identify any high-risk licenses
    - Flag items needing legal review

### Ongoing Maintenance

1. **Add Pre-commit Hooks**
    
    - Scan for new dependencies
    - Verify license compatibility
    - Update attribution files
2. **CI/CD Integration**
    
    - Add license scanning to build pipeline
    - Fail builds on incompatible licenses
    - Generate compliance reports
3. **Regular Reviews**
    
    - Quarterly dependency audits
    - Annual policy reviews
    - Training for development team

---

## Additional Resources

### License Information

- [Choose a License](https://choosealicense.com/)
- [Open Source Initiative](https://opensource.org/licenses)
- [SPDX License List](https://spdx.org/licenses/)

### Tools

- [FOSSA](https://fossa.com/)
- [Snyk](https://snyk.io/)
- [License Checker (npm)](https://www.npmjs.com/package/license-checker)

### Legal Resources

- Consult with intellectual property attorney for complex cases
- Review your company's legal department policies
- Consider purchasing commercial compliance tools for large projects

---

