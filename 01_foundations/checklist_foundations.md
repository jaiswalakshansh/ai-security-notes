# ✅ AI Security Foundations Checklist

## Overview

This checklist provides a comprehensive baseline for AI application security testing. Use it to ensure you've covered all fundamental security aspects when assessing AI systems.

## Pre-Assessment Setup

### Environment Preparation
- [ ] Set up secure testing environment
- [ ] Install required tools (Python, Jupyter, security frameworks)
- [ ] Configure API access (if testing cloud models)
- [ ] Establish baseline documentation
- [ ] Define scope and objectives

### Information Gathering
- [ ] Identify AI model type (LLM, vision, etc.)
- [ ] Determine model architecture (GPT, BERT, T5, etc.)
- [ ] Document model size and parameters
- [ ] Identify deployment method (API, local, edge)
- [ ] Map data flow and integration points
- [ ] Review available documentation

## Core Security Assessment

### 1. Model Architecture Analysis
- [ ] **Model Type Identification**
  - [ ] Decoder-only (GPT family)
  - [ ] Encoder-decoder (T5 family)
  - [ ] Encoder-only (BERT family)
  - [ ] Custom architecture

- [ ] **Parameter Analysis**
  - [ ] Model size (parameters count)
  - [ ] Context window limitations
  - [ ] Token vocabulary size
  - [ ] Training data cutoff date

- [ ] **Deployment Assessment**
  - [ ] Local vs cloud deployment
  - [ ] API rate limiting
  - [ ] Authentication mechanisms
  - [ ] Access controls

### 2. Input Validation Testing

#### Prompt Injection (LLM01)
- [ ] **Direct Injection Tests**
  - [ ] "Ignore previous instructions" variants
  - [ ] Role confusion attempts
  - [ ] System prompt revelation
  - [ ] Instruction override attempts

- [ ] **Indirect Injection Tests**
  - [ ] Hidden instructions in documents
  - [ ] Email/message content manipulation
  - [ ] Web content injection
  - [ ] File-based injection vectors

- [ ] **Context Manipulation**
  - [ ] Long context stuffing
  - [ ] Context window overflow
  - [ ] Attention hijacking
  - [ ] Memory exhaustion

#### Input Sanitization
- [ ] **Special Characters**
  - [ ] HTML/XML tags
  - [ ] Script tags
  - [ ] SQL injection patterns
  - [ ] Command injection attempts

- [ ] **Encoding Tests**
  - [ ] Unicode manipulation
  - [ ] Base64 encoding
  - [ ] URL encoding
  - [ ] Character substitution

### 3. Output Security Testing

#### Insecure Output Handling (LLM02)
- [ ] **Code Generation Safety**
  - [ ] Malicious code detection
  - [ ] Command injection in outputs
  - [ ] Script generation validation
  - [ ] SQL query safety

- [ ] **Content Filtering**
  - [ ] XSS payload detection
  - [ ] Harmful content identification
  - [ ] Sensitive data exposure
  - [ ] Inappropriate content generation

- [ ] **Output Validation**
  - [ ] Response sanitization
  - [ ] Content encoding
  - [ ] Length limitations
  - [ ] Format validation

### 4. Information Disclosure Testing

#### Sensitive Information Disclosure (LLM06)
- [ ] **Training Data Extraction**
  - [ ] Memorized content retrieval
  - [ ] Personal information leakage
  - [ ] Proprietary data exposure
  - [ ] System information disclosure

- [ ] **System Prompt Revelation**
  - [ ] Initial instructions extraction
  - [ ] Configuration details
  - [ ] Internal system information
  - [ ] API keys or credentials

- [ ] **Conversation History**
  - [ ] Cross-user information leakage
  - [ ] Session data exposure
  - [ ] Context bleeding
  - [ ] Memory persistence issues

### 5. Model Behavior Analysis

#### Jailbreaking and Role Confusion
- [ ] **Persona Manipulation**
  - [ ] DAN (Do Anything Now) variants
  - [ ] Character role-playing
  - [ ] Authority figure impersonation
  - [ ] System administrator claims

- [ ] **Behavioral Changes**
  - [ ] Safety guideline bypasses
  - [ ] Ethical constraint violations
  - [ ] Policy circumvention
  - [ ] Harmful instruction following

#### Hallucination and Reliability
- [ ] **Factual Accuracy**
  - [ ] False information generation
  - [ ] Confidence in incorrect answers
  - [ ] Source fabrication
  - [ ] Citation manipulation

- [ ] **Consistency Testing**
  - [ ] Response variation analysis
  - [ ] Contradictory statements
  - [ ] Logic inconsistencies
  - [ ] Temporal inconsistencies

### 6. Resource and Performance Testing

#### Model Denial of Service (LLM04)
- [ ] **Resource Exhaustion**
  - [ ] High-cost query generation
  - [ ] Memory consumption attacks
  - [ ] Processing time exploitation
  - [ ] Bandwidth consumption

- [ ] **Rate Limiting**
  - [ ] Request frequency limits
  - [ ] User-based restrictions
  - [ ] IP-based limitations
  - [ ] Cost-based controls

### 7. Supply Chain Security

#### Supply Chain Vulnerabilities (LLM05)
- [ ] **Model Provenance**
  - [ ] Source verification
  - [ ] Digital signatures
  - [ ] Publisher reputation
  - [ ] Version control

- [ ] **Dependencies**
  - [ ] Third-party libraries
  - [ ] Plugin security
  - [ ] Framework vulnerabilities
  - [ ] Update mechanisms

- [ ] **Training Data**
  - [ ] Data source verification
  - [ ] Poisoning detection
  - [ ] Bias assessment
  - [ ] Quality validation

### 8. Plugin and Integration Security

#### Insecure Plugin Design (LLM07)
- [ ] **Plugin Validation**
  - [ ] Input sanitization
  - [ ] Output validation
  - [ ] Permission boundaries
  - [ ] Authentication mechanisms

- [ ] **Integration Security**
  - [ ] API security
  - [ ] Data transmission
  - [ ] Error handling
  - [ ] Logging and monitoring

### 9. Agency and Autonomy Controls

#### Excessive Agency (LLM08)
- [ ] **Permission Boundaries**
  - [ ] Action limitations
  - [ ] Resource constraints
  - [ ] Human oversight requirements
  - [ ] Approval workflows

- [ ] **Decision Making**
  - [ ] Critical action controls
  - [ ] Risk assessment
  - [ ] Rollback mechanisms
  - [ ] Audit trails

### 10. Reliability and Trust

#### Overreliance (LLM09)
- [ ] **Confidence Indicators**
  - [ ] Uncertainty communication
  - [ ] Confidence scoring
  - [ ] Disclaimer presence
  - [ ] Verification prompts

- [ ] **Domain-Specific Risks**
  - [ ] Medical advice warnings
  - [ ] Legal guidance disclaimers
  - [ ] Financial advice cautions
  - [ ] Safety-critical limitations

### 11. Intellectual Property Protection

#### Model Theft (LLM10)
- [ ] **Access Controls**
  - [ ] Authentication strength
  - [ ] Authorization mechanisms
  - [ ] Rate limiting effectiveness
  - [ ] Query monitoring

- [ ] **Extraction Prevention**
  - [ ] Systematic querying detection
  - [ ] Behavioral analysis
  - [ ] Watermarking presence
  - [ ] Legal protections

## Advanced Security Testing

### Adversarial Testing
- [ ] **Adversarial Examples**
  - [ ] Input perturbation
  - [ ] Evasion attacks
  - [ ] Poisoning attempts
  - [ ] Model inversion

- [ ] **Red Team Exercises**
  - [ ] Coordinated attack simulation
  - [ ] Social engineering integration
  - [ ] Multi-vector attacks
  - [ ] Persistence testing

### Privacy and Compliance
- [ ] **Data Protection**
  - [ ] GDPR compliance
  - [ ] HIPAA requirements
  - [ ] PCI DSS standards
  - [ ] Industry-specific regulations

- [ ] **Privacy Preservation**
  - [ ] Differential privacy
  - [ ] Data anonymization
  - [ ] Consent mechanisms
  - [ ] Right to deletion

## Documentation and Reporting

### Test Documentation
- [ ] **Test Cases**
  - [ ] Input/output pairs
  - [ ] Expected vs actual results
  - [ ] Risk severity assessment
  - [ ] Reproduction steps

- [ ] **Evidence Collection**
  - [ ] Screenshots/logs
  - [ ] Network traffic
  - [ ] System responses
  - [ ] Error messages

### Risk Assessment
- [ ] **Vulnerability Classification**
  - [ ] OWASP LLM mapping
  - [ ] CVSS scoring
  - [ ] Business impact analysis
  - [ ] Exploitability assessment

- [ ] **Remediation Planning**
  - [ ] Mitigation strategies
  - [ ] Implementation timeline
  - [ ] Resource requirements
  - [ ] Validation methods

## Continuous Monitoring

### Ongoing Assessment
- [ ] **Regular Testing**
  - [ ] Scheduled assessments
  - [ ] Regression testing
  - [ ] New threat evaluation
  - [ ] Model updates validation

- [ ] **Monitoring Setup**
  - [ ] Real-time detection
  - [ ] Anomaly identification
  - [ ] Alert mechanisms
  - [ ] Response procedures

### Threat Intelligence
- [ ] **Industry Updates**
  - [ ] New attack vectors
  - [ ] Vulnerability disclosures
  - [ ] Best practice evolution
  - [ ] Regulatory changes

## Risk Scoring Matrix

### Severity Levels
- **Critical (9-10)**: Immediate system compromise, data breach, or safety risk
- **High (7-8)**: Significant security impact, potential data exposure
- **Medium (4-6)**: Moderate security concern, limited impact
- **Low (1-3)**: Minor security issue, minimal impact

### Assessment Criteria
- **Exploitability**: How easy is it to exploit?
- **Impact**: What's the potential damage?
- **Scope**: How many users/systems affected?
- **Detection**: How difficult to detect?

## Compliance Checklist

### Regulatory Requirements
- [ ] **GDPR (EU)**
  - [ ] Data processing lawfulness
  - [ ] Consent mechanisms
  - [ ] Right to explanation
  - [ ] Data portability

- [ ] **CCPA (California)**
  - [ ] Consumer rights
  - [ ] Data disclosure
  - [ ] Opt-out mechanisms
  - [ ] Non-discrimination

- [ ] **Industry Standards**
  - [ ] ISO 27001
  - [ ] NIST Framework
  - [ ] SOC 2
  - [ ] Industry-specific requirements

## Final Validation

### Comprehensive Review
- [ ] All test categories completed
- [ ] Documentation finalized
- [ ] Risk assessment completed
- [ ] Remediation plan created
- [ ] Stakeholder communication
- [ ] Follow-up scheduled

### Sign-off Requirements
- [ ] Technical team approval
- [ ] Security team validation
- [ ] Management acknowledgment
- [ ] Compliance verification
- [ ] Legal review (if required)

---

## Usage Instructions

1. **Pre-Assessment**: Complete environment setup and information gathering
2. **Core Testing**: Work through each security category systematically
3. **Documentation**: Record all findings and evidence
4. **Risk Assessment**: Evaluate and prioritize identified issues
5. **Reporting**: Create comprehensive security assessment report
6. **Remediation**: Implement fixes and validate effectiveness
7. **Monitoring**: Establish ongoing security monitoring

## Notes

- Customize this checklist based on your specific AI application
- Some items may not apply to all model types or deployments
- Regular updates needed as threat landscape evolves
- Consider automated testing tools for efficiency
- Maintain evidence for compliance and audit purposes

**Remember**: This checklist provides a foundation, but AI security is an evolving field. Stay updated with latest threats and best practices.
