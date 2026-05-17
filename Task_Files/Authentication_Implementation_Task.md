# Authentication Implementation Task

**Task Type:** Security/Auth Feature  
**Priority:** Critical  
**Estimated Time:** [X] hours

---

## Task Summary
[One sentence description of the authentication feature]

## Auth Method

- [ ] Email/Password
- [ ] OAuth 2.0 (Google, GitHub, etc.)
- [ ] SSO (SAML, OIDC)
- [ ] API Key
- [ ] JWT

## User Flow

### Registration
```
Step 1: User enters email/password
    → Validate email format
    → Validate password strength (min 8 chars, 1 upper, 1 lower, 1 number)
    
Step 2: Create user record
    → Hash password with bcrypt (cost 12)
    → Generate verification token
    → Send verification email
    
Step 3: Email verification
    → User clicks link
    → Mark email as verified
    → Redirect to dashboard
```

### Login
```
Step 1: User enters credentials
    → Find user by email
    → Compare password with bcrypt
    → Generate JWT (access + refresh)
    
Step 2: Return tokens
    → Access token: 15 minutes expiry
    → Refresh token: 7 days expiry
    → Set secure httpOnly cookie for refresh
```

### Logout
```
Step 1: Clear tokens
    → Remove access token from client
    → Invalidate refresh token
    
Step 2: Update last login
    → Record logout timestamp
```

## Token Structure

**Access Token Payload:**
```json
{
  "sub": "user-uuid",
  "email": "user@example.com",
  "role": "user",
  "iat": 1234567890,
  "exp": 1234567890
}
```

**Refresh Token Payload:**
```json
{
  "sub": "user-uuid",
  "type": "refresh",
  "iat": 1234567890,
  "exp": 1234567890
}
```

## Security Requirements

- [ ] Passwords hashed with bcrypt (cost factor 12)
- [ ] JWT signed with RS256
- [ ] Tokens stored in httpOnly cookies
- [ ] Rate limiting on auth endpoints
- [ ] Account lockout after 5 failed attempts
- [ ] Session timeout after 30 minutes inactivity

## API Endpoints

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| /api/auth/register | POST | No | Register new user |
| /api/auth/login | POST | No | Login user |
| /api/auth/logout | POST | Yes | Logout user |
| /api/auth/refresh | POST | No | Refresh access token |
| /api/auth/forgot-password | POST | No | Send reset email |
| /api/auth/reset-password | POST | No | Reset password |
| /api/auth/verify-email | GET | No | Verify email |

## Testing Requirements

- [ ] Unit tests for password hashing
- [ ] Unit tests for token generation
- [ ] Integration tests for auth flow
- [ ] E2E tests for login/register
- [ ] Security tests for injection

---

**Created:** [Date]
**Task ID:** [TASK-AUTH-XXXX]