# Codebase Structure Overview

## Project Type
This is a **single-page authentication application** - a self-contained HTML file with embedded CSS and JavaScript that provides complete user authentication functionality including login, registration, and password reset features.

## Technology Stack
- **Language**: HTML5, CSS3, JavaScript (ES6+)
- **Frameworks**: None (vanilla JavaScript)
- **Build Tools**: None
- **Dependencies**: None (uses browser native APIs)
- **Storage**: localStorage for client-side data persistence
- **Security**: Web Crypto API for SHA-256 password hashing

## Directory Structure
```
testClaude/
├── index.html          # Complete authentication app (~1,500 lines)
└── STRUCTURE.md        # This file
```

## Key Files

### index.html
- **Purpose**: Complete authentication system with login, registration, password reset, and dashboard
- **Size**: ~50KB (1,479 lines)
- **Structure**:
  - **CSS (Lines 7-508)**: Embedded styles with custom design system
  - **HTML (Lines 510-700)**: Four view containers (login, register, reset, dashboard)
  - **JavaScript (Lines 702-1476)**: Application logic, state management, and event handlers
- **Usage**: Open directly in a browser or serve via any static file server

## Application Architecture

### Overview
The application is a **single-page application (SPA)** that uses state-based view management to switch between different screens without page reloads.

### Four Main Views

1. **Login View** (index.html:514-539)
   - Username and password input fields
   - Form validation with error messages
   - Links to registration and password reset
   - Loading states during authentication

2. **Register View** (index.html:542-596)
   - Username, password, confirm password fields
   - Security question selection (5 options)
   - Security answer input for password recovery
   - Real-time password strength meter
   - Comprehensive validation (username uniqueness, password requirements)

3. **Password Reset View** (index.html:599-667)
   - Three-step progressive flow:
     - Step 1: Enter username
     - Step 2: Answer security question (3 attempts max, 5min lockout)
     - Step 3: Set new password
   - Visual progress indicator
   - Attempt counter and lockout mechanism

4. **Dashboard View** (index.html:670-679)
   - Welcome header with username display
   - Logout button
   - Protected content area displaying original "Otherpay is creative" and "Hello"
   - Only accessible after successful authentication

### Data Architecture

#### localStorage Schema

**Users Database** (`otherpay_users`):
```javascript
[
  {
    id: "uuid-string",                    // Unique user identifier
    username: "john_doe",                 // 3-20 characters, alphanumeric + underscore
    passwordHash: "sha256-hash",          // SHA-256 hashed password
    createdAt: "2026-01-12T10:30:00Z",   // ISO 8601 timestamp
    securityQuestion: "What is...",       // Selected security question
    securityAnswer: "hashed-answer"       // SHA-256 hashed answer (lowercase)
  }
]
```

**Session** (`otherpay_session`):
```javascript
{
  userId: "user-uuid",                    // Reference to user ID
  username: "john_doe",                   // Username for display
  token: "session-token",                 // Unique session identifier
  expiresAt: "2026-01-12T12:30:00Z",     // 2 hours from creation
  lastActivity: "2026-01-12T10:45:00Z"   // Updated on user interaction
}
```

**Reset Lockout** (`otherpay_reset_lockout`):
```javascript
{
  until: 1736685000000  // Timestamp when lockout expires (5 min duration)
}
```

### Core Functions

#### Utility Functions (index.html:730-746)
- `hashString(str)`: SHA-256 hashing via Web Crypto API
- `generateUUID()`: UUID generation for IDs and tokens
- `generateToken()`: Session token creation

#### localStorage Management (index.html:750-790)
- `getUsers()`: Retrieve all users with error handling
- `saveUsers(users)`: Persist users to localStorage
- `findUser(username)`: Case-insensitive user lookup
- `addUser(userData)`: Add new user to database
- `updateUser(username, updates)`: Update existing user

#### Session Management (index.html:794-903)
- `createSession(user)`: Create authenticated session
- `getSession()`: Retrieve current session
- `isSessionValid(session)`: Validate session expiry and activity
- `updateLastActivity()`: Extend session on user interaction
- `clearSession()`: Logout and cleanup
- `startSessionMonitoring()`: Auto-check session every 60 seconds
- `checkSessionWarning()`: Show warning 5 minutes before timeout

#### Validation (index.html:907-967)
- `validateUsername(username)`: Check username requirements
- `validatePassword(password)`: Enforce password complexity
- `getPasswordStrength(password)`: Calculate strength (weak/medium/strong)
- `updatePasswordStrength()`: Update UI password strength meter

#### Authentication (index.html:1024-1130)
- `login(username, password)`: Authenticate user
- `register(...)`: Create new account with validation
- `logout()`: Clear session and return to login
- `showDashboard()`: Display protected content

#### Password Reset (index.html:1134-1293)
- `checkResetLockout()`: Verify lockout status
- `setResetLockout()`: Implement 5-minute lockout
- `resetStep1(username)`: Validate username and show question
- `resetStep2(answer)`: Verify security answer (3 attempts)
- `resetStep3(newPassword, confirmPassword)`: Update password
- `resetPasswordFlow()`: Reset flow to initial state

### State Management

**Global State Object** (index.html:717-725):
```javascript
appState = {
  currentView: 'login',              // Active view identifier
  currentUser: null,                 // Logged in username
  isAuthenticated: false,            // Authentication status
  resetUser: null,                   // User during password reset
  resetAttempts: 3,                  // Remaining reset attempts
  sessionCheckInterval: null,        // Session monitoring timer
  warningShown: false                // Session warning displayed flag
}
```

### Security Features

1. **Password Hashing**
   - SHA-256 hashing via Web Crypto API (index.html:730-736)
   - Passwords never stored in plaintext
   - Security answers also hashed for recovery

2. **Session Management**
   - Token-based sessions with 2-hour expiry
   - 30-minute inactivity timeout
   - Automatic session validation every 60 seconds
   - Warning modal 5 minutes before timeout

3. **Password Reset Protection**
   - 3 attempt limit on security question
   - 5-minute lockout after failed attempts
   - Attempt counter visible to user

4. **Input Validation**
   - Username: 3-20 chars, alphanumeric + underscore
   - Password: Min 8 chars, requires uppercase, lowercase, number, special char
   - Real-time validation with visual feedback

5. **Cross-Tab Synchronization**
   - localStorage events sync logout across browser tabs (index.html:1428-1435)

### CSS Design System (index.html:15-26)

**Color Palette**:
```css
--primary-color: #4A90E2      /* Primary actions, links */
--primary-hover: #357ABD      /* Button hover state */
--success-color: #5CB85C      /* Success messages */
--error-color: #D9534F        /* Errors, validation */
--warning-color: #F0AD4E      /* Warnings, medium strength */
--text-color: #333            /* Primary text */
--text-light: #666            /* Secondary text */
--border-color: #DDD          /* Input borders */
--background-color: #F5F5F5   /* Page background */
--card-background: #FFFFFF    /* Form containers */
```

**Typography**:
- System font stack (San Francisco, Segoe UI, Roboto)
- Base size: 16px
- Responsive sizing on mobile

**Components**:
- Centered card layout (max-width 400px)
- Toast notifications (auto-dismiss after 3 seconds)
- Modal dialogs for session warnings
- Password strength meter (weak/medium/strong)
- Progress indicators for multi-step flows
- Loading spinners on buttons

### Responsive Design (index.html:462-490)

**Mobile First Approach**:
- Base styles for mobile (320px+)
- Tablet adjustments (768px+)
- Desktop optimizations (1024px+)

**Mobile Optimizations**:
- Reduced padding (24px vs 32px)
- Full-width toast notifications
- Stacked dashboard header
- Touch-friendly button sizes (44px height)

### User Experience Features

1. **Real-time Validation**
   - Inline error messages below form fields
   - Border color changes (red=invalid, green=valid)
   - Password strength visual feedback

2. **Loading States**
   - Button disabled during operations
   - Spinning loader animation
   - Prevents duplicate submissions

3. **Smooth Transitions**
   - Fade-in animations between views (0.3s)
   - Slide-in toast notifications
   - Visual progress indicators

4. **Keyboard Support**
   - Enter key submits forms
   - Tab navigation between fields
   - Focus management on view changes

5. **Activity Tracking**
   - Monitors mouse, keyboard, scroll, touch events
   - Extends session on user interaction
   - Prevents premature timeout

### Event Listeners (index.html:1295-1435)

**Form Submissions**:
- Login form (index.html:1298-1308)
- Register form (index.html:1311-1324)
- Reset password steps 1-3 (index.html:1347-1379)

**Navigation**:
- View switching links (index.html:1382-1402)
- Logout button (index.html:1405)

**Real-time Updates**:
- Password strength meters (index.html:1327-1344)
- Session warning modal buttons (index.html:1408-1416)

**Activity Tracking**:
- Mouse, keyboard, scroll, touch events (index.html:1419-1425)
- Storage events for cross-tab sync (index.html:1428-1435)

### Initialization (index.html:1439-1475)

**Startup Sequence**:
1. Check localStorage availability
2. Display error if localStorage disabled
3. Validate existing session
4. Auto-login if session valid
5. Show login view if no valid session
6. Initialize empty users array if needed
7. Start session monitoring if authenticated

## Security Considerations

### ⚠️ Important Limitations

**This implementation is for DEMOS/PROTOTYPES ONLY:**

1. **localStorage Vulnerabilities**
   - Not secure for production (vulnerable to XSS attacks)
   - Data accessible via browser developer tools
   - No encryption at rest

2. **Client-Side Only**
   - All validation can be bypassed
   - No server-side verification
   - Anyone can modify localStorage data

3. **Limited Protection**
   - No rate limiting on login attempts
   - No CSRF protection
   - No protection against brute force attacks

4. **Password Security**
   - SHA-256 is fast, not ideal for password hashing
   - Should use bcrypt/scrypt/Argon2 in production
   - No salt added to hashes

### Production Recommendations

For a production application, you should:
- Use a proper backend (Node.js, Python, etc.)
- Implement JWT or session-based auth on server
- Use secure password hashing (bcrypt with salt)
- Add HTTPS/TLS encryption
- Implement rate limiting and CAPTCHA
- Use secure cookies instead of localStorage
- Add email verification
- Implement 2FA/MFA
- Add audit logging
- Use CSRF tokens

## Development Workflow

1. **Making Changes**:
   - Edit `index.html` directly
   - CSS is in `<style>` tag (lines 7-508)
   - HTML structure (lines 510-700)
   - JavaScript in `<script>` tag (lines 702-1476)

2. **Testing**:
   - Open `index.html` in browser
   - Use browser DevTools console
   - Check localStorage in Application tab
   - Test all flows manually

3. **Debugging**:
   - Check browser console for errors
   - Inspect localStorage data
   - Use console commands:
     ```javascript
     // View stored users
     JSON.parse(localStorage.getItem('otherpay_users'))

     // View current session
     JSON.parse(localStorage.getItem('otherpay_session'))

     // Clear all data (reset app)
     localStorage.clear()
     ```

## Testing Guide

### Manual Test Flows

1. **Registration**:
   - Create account with valid credentials
   - Test username validation (length, special chars)
   - Test password strength meter
   - Try duplicate username
   - Verify redirect to login after success

2. **Login**:
   - Login with registered credentials
   - Test invalid username/password
   - Verify session persistence on refresh
   - Check dashboard displays correctly

3. **Password Reset**:
   - Enter valid username
   - Answer security question correctly
   - Test incorrect answer (watch attempts counter)
   - Set new password
   - Login with new password

4. **Session Management**:
   - Stay logged in, refresh page (should stay logged in)
   - Open new tab (should be logged in automatically)
   - Logout from one tab (both tabs should logout)
   - Test inactivity timeout (wait 30 min)

5. **Responsive**:
   - Test on mobile viewport (375px)
   - Test on tablet (768px)
   - Test on desktop (1200px+)

## Deployment

**Option 1: Direct Open**
- Simply double-click `index.html` to open in browser
- Works immediately with `file://` protocol

**Option 2: Local Server**
```bash
# Python 3
python -m http.server 8000

# Node.js (with http-server)
npx http-server

# PHP
php -S localhost:8000
```

**Option 3: Static Hosting**
- Upload to GitHub Pages, Netlify, Vercel, etc.
- Just upload the single `index.html` file
- No build process required

## Future Enhancement Ideas

### Near Term:
- Profile page (edit username, change password)
- Remember me checkbox (extended session)
- Email field in registration
- Dark mode toggle
- Activity/login history

### Long Term:
- Backend API integration
- Real email-based password reset
- OAuth social login (Google, Facebook)
- Two-factor authentication (2FA)
- Biometric authentication (WebAuthn)
- Progressive Web App (PWA) features
- Internationalization (i18n)

## File Size & Performance

- **HTML File**: ~50KB (uncompressed)
- **Load Time**: < 100ms on modern browsers
- **No External Requests**: Everything embedded
- **Offline Capable**: Works without internet after initial load

## Browser Compatibility

**Minimum Requirements**:
- Chrome 67+ (2018)
- Firefox 60+ (2018)
- Safari 11.1+ (2018)
- Edge 79+ (2020)

**Required Browser APIs**:
- Web Crypto API (for SHA-256 hashing)
- localStorage
- ES6+ JavaScript features
- CSS3 features (flexbox, animations)
