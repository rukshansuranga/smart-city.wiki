## Mobile Application

this Smart City mobile app uses OAuth 2.0 Authorization Code Flow with PKCE for authentication with keycloak.

## Initial Login/Registration (`auth.tsx`)
* **Login Button**: Opens keycloak's login page using expo-auth-session
* **Registration Button**: Opens keycloak's registration page with kc_action=register
* uses **PKCE(Proof key for code exchange)** for enhanced security on mobile devices
* Redirect URI: smart-city://auth

## Token Exchange

After successful authentication, the app:

1. Receives an **authorization code** from keycloak
2. Exchanges it for tokens using keycloak's /protocol/openid-connect/token
3. Obtains
  * Access Token (for API calls)
  * Refresh Token (for token renewal)
  * ID Token (OpenID Connect identity)
  * Expires In (token validity duration)

## User Information Retrival

The app fetches user details from keycloak's /protocol/openid-connect/userinfo endpoint, which returns
```
{
  sub: string;                    // User ID (replaces old 'id')
  email: string;
  email_verified: boolean;
  preferred_username: string;     // Username
  given_name: string;             // First name
  family_name: string;            // Last name
  name: string;                   // Full name
  mobile?: string;                // Optional phone number
  councils: string[];             // Array of council names (custom claim)
}
```

## State Management (`authStore.ts`)

Uses **Zustan** with **expo-secure-store** for persistent, encrypted storage

* **Stored Data**: tokens, user info, councils, selected council
* **Persists across app restarts
* **Hydration**: Automatically reloads auth state on app launch

## Token Management (`tokenManager.ts`)

## Automatic Token Refresh

* Tokens expire after a certain duration (tracked in tokenExpireAt)
* **Buffer Strategy**: Token is considered expired 5 minutes before actual expiry
* refreshAccessToken() uses the refresh token to obtain new tokens
* validateAndRefreshTokens() automatically refreshed expired tokens
* if refresh fails (invalid/expired refresh token) user is logged out

## Token validation before API calls

The `fetchWrapper.ts` calls getValidAccessToken() which:
1. Checks if access token exists
2. Checks if token  is expired
3. Automatically refreshes if needed
4. Returns valid token or null

## API Integration (`fetchWrapper.ts`)

* **Authorization Header**: `Bearer <access_token>`
* **Council Header**: `x-council-id: <council_value>`
* **Auto Token Refresh**: Transparent to the caller

## Logout

* Clears all tokens from secure storage
* Resets auth state in Zustand store
* Redirect to login screen

Nextjs Portal

1. initial setup (Auth.ts)

User click login (NextAuth.js initiates OAuth flow with keycloak)

Keycloak redirect to : http://local.mahara.gov.lk:8080/realms/smartcity/protocol/openid-connect/auth

User authenticates with keycloak

keycloak redirect back: http://local.mahara.gov.lk:3000/api/auth/callback/keycloak

auth.ts processes the callback
  jwt() callback : decodes access token, extracts roles, councils, working council
  Validates council access against NEXT_PUBLIC_COUNCIL_ID
  Sets councilMismatch flag if user doesnt belong to the council
  Stores everything in JWT token

session() callback: Transfers data from JWT token to session object

2. Request Flow - (middleware.ts)

User tries to access a page (eg /dashboard)

middleware.ts runs BEFORE the page loads
  Check if page is in protectedRoutes {}
  If login page + authenticated -> redirected to /dashboard
  If public route (login, unauthorized, council-unauthorized) -> allow
  If protected route:
    check session exists
    check user's councils include NEXT_PUBLIC_COUNCIL_ID
    check councilsMismatch flog
    check user has required role

  Redirects to /login, /unauthorized, or /council-unauthorized if checks fail

  Page loads if all checks pass

3. Component Level - (PageProtection)

PageProtection component: (PageProtection.tsx)

  useSession() hook gets session from NextAuth
  
  useRolePermissions() hook checks permissions

  useEffect: If unauthorized -> router.push(/login)

  Render logic:
    status === "loading" -> Show Spinner

    status === "unauthorized" -> Show "Access Denied"

    status === "authenticated" -> Check permissions

      hasPermission(permission) checks if user role has permission

      If no permission -> Show "Access Denied" message

      If has permission -> Render children

4. Layout - (Layout.tsx)

RootLayout (Server Component)

  calls auth() to get session server-side

  Passes session to <SessionProvider>

  Renders NavBar and RoleBaseSidebar with session

5. Navigation - (NavBar.tsx and RoleBasedSidebar.tsx)

  NavBar
    useSession to get client-side session
  
    Displays user name, roles

    useCouncilStore to set council from session.workingCouncil

  RoleBasedSidebar

    Filters and navigation items based on user's roles

    users ROLE_PERMISSION{} to determine what user can see
  
6. Role and Permission System (RolePermissions.ts)
    
     ROLE_PERMISSIONS = {
       admin: ['dashboard', 'board', 'commplain', 'ticket', 'project', 'user', ....]

       manager: ['dashboard', 'board', 'commplain', 'ticket', 'project', 'user', ...]

       staff: ['board', 'complain', 'ticket', 'project' ]

       contractor: ['projectprogress']

       councillor: ['complain', 'project' ]
     }
  
  hasPermission(userRoles, permission):
    
    - Loops through user's roles

    - Checks if ANY role has the permission

    - Returns true/false


1. User visits http://local.mahara.gov.lk:3000/dashboard
   ↓
2. middleware.ts: No session → Redirect to /login
   ↓
3. User clicks "Sign In with Keycloak"
   ↓
4. Redirects to Keycloak login page
   ↓
5. User enters credentials in Keycloak
   ↓
6. Keycloak validates and redirects back with auth code
   ↓
7. auth.ts jwt() callback:
   - Exchanges code for access token
   - Decodes token
   - Extracts: roles, councils, working_coouncil
   - Validates council: Mahara in ["Mahara", "Gampaha"] ✓
   - Stores in JWT token
   ↓
8. auth.ts session() callback:
   - Transfers data to session object
   ↓
9. User has session, middleware redirects from /login → /dashboard
   ↓
10. middleware.ts for /dashboard:
    - Session exists ✓
    - User councils include "Mahara" ✓
    - councilMismatch = false ✓
    - User role "admin" in ["admin"] ✓
    - Allow access
   ↓
11. Dashboard page loads
    ↓
12. PageProtection component:
    - status = "authenticated" ✓
    - hasPermission("dashboard") checks "admin" role
    - ROLE_PERMISSIONS.admin includes "dashboard" ✓
    - Renders DashboardContent


session = {
  user: { name, email, id },
  expires: "2026-03-16...",
  roles: ["admin", "offline_access", ...],
  councils: ["Mahara", "Gampaha"],
  workingCouncil: "Mahara",
  councilMismatch: false,
  accessToken: "eyJ..."
}










