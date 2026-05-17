# SSO Integration Task

**Task Type:** Authentication  
**Priority:** High  
**Estimated Time:** [X] hours

---

## Task Summary
[One sentence description of the SSO integration]

## SSO Provider

**Provider:** [Okta/Azure AD/Google Workspace/Auth0]
**Protocol:** [SAML/OIDC/OAuth]

## SSO Flow

```
1. User clicks "Sign in with [Provider]"
2. Redirect to SSO provider login
3. User authenticates with provider
4. Provider redirects back with auth code/token
5. App validates token
6. User logged in
```

## Configuration

### Service Provider Settings
- Entity ID: [entity-id]
- ACS URL: [acs-url]
- SLO URL: [slo-url]

### Identity Provider Settings
- Client ID: [client-id]
- Client Secret: [secret]
- Discovery URL: [discovery-url]
- Scopes: openid profile email

## User Attributes

| Attribute | SAML/OIDC Claim | Usage |
|-----------|-----------------|-------|
| Email | email | Login identifier |
| Name | name/preferred_username | Display name |
| Groups | groups | Role mapping |
| Department | department | Organization |

## Role Mapping

| SSO Group | Application Role |
|-----------|-------------------|
| [group] | [role] |
| [group] | [role] |

## Implementation

### OIDC Flow
```typescript
async handleCallback(code: string) {
  const tokenSet = await this.oidcCallback(code);
  
  const user = await this.findOrCreateUser({
    email: tokenSet.claims.email,
    name: tokenSet.claims.name,
    groups: tokenSet.claims.groups
  });
  
  await this.updateLastLogin(user);
  return this.createSession(user);
}
```

---

**Created:** [Date]
**Task ID:** [TASK-SSO-XXXX]