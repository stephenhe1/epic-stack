# UI Coverage (Progress: 24/24)
Legend: [ ] not yet tested  -  [x] test written and passing  -  [~] intentionally skipped (reason)

## Marketing / Public Pages
- [x] `/` - Home/landing page - logo grid, heading, links to epicweb.dev
- [x] `/about` - About page - minimal content
- [x] `/privacy` - Privacy policy page - minimal content
- [x] `/tos` - Terms of service page - minimal content
- [x] `/support` - Support page - minimal content

## Auth Pages (anonymous only)
- [x] `/login` - Login form - username/password, remember me, forgot password link, GitHub OAuth, passkey button
- [x] `/signup` - Sign up form - email field, submit, GitHub OAuth
- [x] `/forgot-password` - Forgot password form - username or email field, recover button
- [x] `/verify` - Verify OTP page - OTP code entry, submit
- [~] `/reset-password` - Reset password form - new password, confirm password (requires live verify token from email)

## Auth Flows
- [x] Login with valid credentials (kody/kodylovesyou) - full login flow
- [x] Login with invalid credentials - error message shown
- [x] Signup email validation - invalid email shows error
- [x] Forgot password with non-existent user - error message

## User Pages (public)
- [x] `/users` - User search/browse - list of users, search bar
- [x] `/users?search=kody` - User search with query - filtered results
- [x] `/users/kody` - User profile page - avatar, name, notes link
- [x] `/users/kody/notes` - Notes list layout - sidebar with notes, select a note message
- [x] `/users/kody/notes/:noteId` - Individual note view - title, content, images

## Authenticated User Flows
- [x] Note create flow - `/users/kody/notes/new` - title, content, image upload, submit
- [x] Note edit flow - `/users/:username/notes/:noteId/edit` - edit form pre-filled
- [x] Note delete flow - delete button on note view, confirm delete

## Settings (auth required)
- [x] `/settings/profile` - Profile settings - username, name, photo link, 2FA, password, connections
- [x] `/settings/profile/photo` - Profile photo upload
- [x] `/settings/profile/password` - Change password
- [x] `/settings/profile/change-email` - Change email

## Navigation & Layout
- [x] Header nav - logo, search bar, login/signup links (anon), user dropdown (authed)
- [x] Theme switcher - light/dark toggle in footer
- [x] 404 page - non-existent route shows error boundary

## Resource Routes
- [~] `/resources/healthcheck` - server health check, not a UI page
- [~] `/resources/images` - image optimization endpoint, not a UI page
- [~] `/resources/theme-switch` - form action, not a UI page
- [~] `/resources/download-user-data` - download endpoint, not a UI page
- [~] `/me` - redirect covered in navigation tests (Me Route section)
- [~] `/admin/cache` - admin cache management, requires admin auth - covered if time allows
- [~] `/logout` - action-only route, no UI
- [~] OAuth routes (`/auth/$provider`) - requires external OAuth, skip
- [~] Passkey routes (`/webauthn/*`) - WebAuthn hardware, skip
- [~] 2FA routes - complex flow requiring real TOTP device, skip
- [~] `/onboarding` - OAuth onboarding, requires OAuth, skip
- [~] `/settings/profile/connections` - OAuth connections management, skip
- [~] `/settings/profile/passkeys` - WebAuthn passkeys, skip

## Test Files
- `tests/e2e/rq6-agent/public-pages.spec.ts` - 8 tests (marketing pages, 404)
- `tests/e2e/rq6-agent/auth.spec.ts` - 20 tests (login, signup, forgot password, verify, redirects)
- `tests/e2e/rq6-agent/users.spec.ts` - 21 tests (user search, profiles, notes layout)
- `tests/e2e/rq6-agent/notes.spec.ts` - 18 tests (note view/create/edit/delete/navigation)
- `tests/e2e/rq6-agent/navigation.spec.ts` - 19 tests (header, footer, theme, logout, me route, error boundaries)
- `tests/e2e/rq6-agent/settings.spec.ts` - 18 tests (profile settings, password, photo, change email)

**Total: 104 tests - ALL PASSING**
