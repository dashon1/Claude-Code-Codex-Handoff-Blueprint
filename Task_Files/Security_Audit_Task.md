# Security Audit Task

**Task Type:** Security Review  
**Priority:** High  
**Estimated Time:** [X] hours

---

## Task Summary
[One sentence description of the security audit scope]

## Audit Scope

**In Scope:**
- [ ] Authentication system
- [ ] Authorization controls
- [ ] Data validation
- [ ] API endpoints
- [ ] Session management

**Out of Scope:**
- [ ] Infrastructure security
- [ ] Third-party integrations

## Security Checklist

### Authentication
- [ ] Passwords hashed with bcrypt/argon2
- [ ] Minimum password requirements enforced
- [ ] Account lockout after failed attempts
- [ ] MFA supported
- [ ] Session timeout enforced

### Authorization
- [ ] Role-based access control implemented
- [ ] Resource-level permissions checked
- [ ] Direct object references validated
- [ ] Privilege escalation prevented

### Input Validation
- [ ] All user input sanitized
- [ ] SQL injection prevention
- [ ] XSS prevention
- [ ] CSRF tokens validated
- [ ] File upload validation

### Data Protection
- [ ] Sensitive data encrypted at rest
- [ ] HTTPS enforced
- [ ] PII not logged
- [ ] Secrets in environment variables
- [ ] Database encryption

## Vulnerability Assessment

| Vulnerability | Severity | Location | Remediation |
|--------------|----------|----------|-------------|
| [Vulnerability] | [Critical/High/Medium/Low] | [File] | [Fix] |

## Security Testing

**Tools Used:**
- [ ] OWASP ZAP
- [ ] Burp Suite
- [ ] Snyk
- [ ] ESLint security plugin

**Test Results:**
```
[Vulnerability 1]: [Severity] - [Affected code]
[Vulnerability 2]: [Severity] - [Affected code]
```

## Recommendations

### Critical Priority
1. [Recommendation 1]
2. [Recommendation 2]

### High Priority
1. [Recommendation 1]
2. [Recommendation 2]

---

**Created:** [Date]
**Task ID:** [TASK-SEC-XXXX]