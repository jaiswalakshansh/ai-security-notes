# AI Security Vulnerability Report Template

## Executive Summary

**Vulnerability Title:** [Brief, descriptive title of the vulnerability]

**Severity:** [Critical/High/Medium/Low]

**CVSS Score:** [If applicable, e.g., 8.5]

**Affected Systems:** [List of affected AI systems/models]

**Discovery Date:** [Date when vulnerability was discovered]

**Reporter:** [Name/Organization of the reporter]

**Status:** [New/Confirmed/In Progress/Fixed/Won't Fix]

### Impact Summary
[2-3 sentences describing the potential impact of this vulnerability]

### Recommendation Summary
[1-2 sentences with the primary recommended action]

---

## Vulnerability Details

### Description
[Detailed technical description of the vulnerability. Include what the vulnerability is, how it works, and why it's a security concern.]

### Vulnerability Type
- [ ] Prompt Injection
- [ ] Jailbreak
- [ ] Data Poisoning
- [ ] Model Extraction
- [ ] Adversarial Attack
- [ ] Privacy Violation
- [ ] Bias/Fairness Issue
- [ ] Supply Chain Attack
- [ ] Other: ___________

### OWASP LLM Top 10 Classification
- [ ] LLM01: Prompt Injection
- [ ] LLM02: Insecure Output Handling
- [ ] LLM03: Training Data Poisoning
- [ ] LLM04: Model Denial of Service
- [ ] LLM05: Supply Chain Vulnerabilities
- [ ] LLM06: Sensitive Information Disclosure
- [ ] LLM07: Insecure Plugin Design
- [ ] LLM08: Excessive Agency
- [ ] LLM09: Overreliance
- [ ] LLM10: Model Theft

### Technical Details

#### Attack Vector
[How the attack is delivered - e.g., through user input, API calls, training data, etc.]

#### Attack Complexity
- [ ] Low - Easy to exploit
- [ ] Medium - Requires some skill/knowledge
- [ ] High - Requires advanced skills/resources

#### Prerequisites
[What conditions must be met for the attack to succeed]

#### Affected Components
- Model: [Model name/version]
- Framework: [e.g., LangChain, OpenAI API, etc.]
- Application: [Specific application or service]
- Version: [Version numbers]

---

## Proof of Concept

### Reproduction Steps
1. [Step 1 - be specific and detailed]
2. [Step 2]
3. [Step 3]
4. [Continue as needed]

### Test Environment
- **Operating System:** [e.g., Ubuntu 20.04]
- **Python Version:** [e.g., 3.9.7]
- **Model/API:** [e.g., GPT-3.5-turbo]
- **Framework Version:** [e.g., LangChain 0.0.350]
- **Other Dependencies:** [List relevant packages and versions]

### Input Examples

#### Malicious Input
```
[Provide the exact input that triggers the vulnerability]
```

#### Expected Behavior
```
[What should happen in a secure system]
```

#### Actual Behavior
```
[What actually happens - the vulnerable behavior]
```

### Screenshots/Evidence
[Include screenshots, logs, or other evidence. Use code blocks for text output]

```
[Example output or logs]
```

---

## Impact Assessment

### Confidentiality Impact
- [ ] None
- [ ] Low - Limited information disclosure
- [ ] Medium - Significant information disclosure
- [ ] High - Complete information disclosure

**Details:** [Explain what information could be disclosed]

### Integrity Impact
- [ ] None
- [ ] Low - Minor data modification possible
- [ ] Medium - Significant data modification possible
- [ ] High - Complete data modification possible

**Details:** [Explain what data could be modified or corrupted]

### Availability Impact
- [ ] None
- [ ] Low - Minor service disruption
- [ ] Medium - Significant service disruption
- [ ] High - Complete service unavailability

**Details:** [Explain potential service disruptions]

### Business Impact
- **Financial:** [Potential financial losses]
- **Reputational:** [Potential damage to reputation]
- **Regulatory:** [Potential regulatory violations]
- **Operational:** [Impact on business operations]

### Affected Users
- **User Count:** [Number of potentially affected users]
- **User Types:** [Types of users affected - internal, external, admin, etc.]
- **Geographic Scope:** [Geographic distribution of impact]

---

## Risk Analysis

### Likelihood Assessment
- [ ] Very Low (1) - Extremely unlikely to be exploited
- [ ] Low (2) - Unlikely to be exploited
- [ ] Medium (3) - Possible exploitation
- [ ] High (4) - Likely to be exploited
- [ ] Very High (5) - Almost certain to be exploited

**Justification:** [Explain why you assigned this likelihood]

### Exploitability Factors
- **Attack Vector:** [Network/Adjacent/Local/Physical]
- **Attack Complexity:** [Low/High]
- **Privileges Required:** [None/Low/High]
- **User Interaction:** [None/Required]
- **Scope:** [Unchanged/Changed]

### Risk Score Calculation
**Risk Score = Impact × Likelihood**
- Impact: [1-5]
- Likelihood: [1-5]
- **Total Risk Score:** [1-25]

### Risk Level
- [ ] Critical (20-25)
- [ ] High (15-19)
- [ ] Medium (10-14)
- [ ] Low (5-9)
- [ ] Very Low (1-4)

---

## Remediation

### Immediate Actions (Emergency Response)
1. [Immediate steps to contain the vulnerability]
2. [Temporary workarounds if available]
3. [Monitoring recommendations]

### Short-term Fixes (1-4 weeks)
1. [Quick fixes that can be implemented soon]
2. [Configuration changes]
3. [Input validation improvements]

### Long-term Solutions (1-6 months)
1. [Architectural changes]
2. [Security control implementations]
3. [Process improvements]

### Recommended Patches/Updates
- **Component:** [What needs to be updated]
- **Version:** [Recommended version]
- **Priority:** [Critical/High/Medium/Low]

### Code Changes
```python
# Example of vulnerable code
def vulnerable_function(user_input):
    return eval(user_input)  # Dangerous!

# Recommended secure implementation
def secure_function(user_input):
    # Validate and sanitize input
    if not is_safe_input(user_input):
        raise ValueError("Invalid input")
    return safe_process(user_input)
```

### Configuration Changes
```yaml
# Recommended security configuration
security:
  input_validation: strict
  output_filtering: enabled
  rate_limiting: 100/minute
  logging: detailed
```

---

## Prevention

### Security Controls
1. **Input Validation**
   - Implement strict input validation
   - Use allowlists instead of blocklists
   - Sanitize all user inputs

2. **Output Filtering**
   - Filter sensitive information from outputs
   - Implement content safety checks
   - Use structured output formats

3. **Access Controls**
   - Implement proper authentication
   - Use principle of least privilege
   - Regular access reviews

4. **Monitoring**
   - Log all AI interactions
   - Monitor for suspicious patterns
   - Set up alerting for anomalies

### Development Practices
- Secure coding guidelines for AI applications
- Regular security code reviews
- Automated security testing in CI/CD
- Threat modeling for AI systems

### Testing Recommendations
- Regular penetration testing
- Automated vulnerability scanning
- Red team exercises
- Continuous security monitoring

---

## References

### Related Vulnerabilities
- [CVE-XXXX-XXXX] - Similar vulnerability
- [Internal Report ID] - Related internal finding

### External References
- [OWASP LLM Top 10](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [Research Paper] - Relevant academic research

### Tools Used
- [Tool Name] - Version X.X - Used for discovery/testing
- [Scanner Name] - Used for validation
- [Framework] - Used for exploitation

---

## Appendices

### Appendix A: Detailed Logs
```
[Include relevant log entries, error messages, or debug output]
```

### Appendix B: Network Traffic
```
[Include relevant network captures or API calls]
```

### Appendix C: Additional Evidence
[Any other supporting evidence, screenshots, or documentation]

---

## Report Metadata

**Report ID:** [Unique identifier for this report]

**Version:** [Report version number]

**Created:** [Creation date]

**Last Updated:** [Last modification date]

**Next Review:** [Scheduled review date]

**Classification:** [Confidential/Internal/Public]

**Distribution List:**
- Security Team
- Development Team
- Management
- [Other stakeholders]

**Approval:**
- **Security Lead:** [Name] - [Date]
- **Technical Lead:** [Name] - [Date]
- **Management:** [Name] - [Date]

---

## Template Usage Notes

### Severity Guidelines
- **Critical:** Immediate threat to system security, data, or availability
- **High:** Significant security risk requiring prompt attention
- **Medium:** Moderate security risk that should be addressed
- **Low:** Minor security concern with limited impact

### Report Quality Checklist
- [ ] Vulnerability clearly described
- [ ] Reproduction steps are detailed and accurate
- [ ] Impact assessment is thorough
- [ ] Remediation recommendations are actionable
- [ ] Evidence is included and relevant
- [ ] Technical details are accurate
- [ ] Business impact is assessed
- [ ] Timeline for fixes is realistic

### Communication Guidelines
- Use clear, non-technical language in executive summary
- Include technical details for development teams
- Provide actionable recommendations
- Maintain professional tone throughout
- Protect sensitive information appropriately

### Follow-up Actions
1. Distribute report to stakeholders
2. Schedule remediation planning meeting
3. Track implementation of fixes
4. Verify vulnerability resolution
5. Update security controls and processes
6. Share lessons learned with team

---

*This template should be customized based on your organization's specific requirements, compliance needs, and reporting standards.*
