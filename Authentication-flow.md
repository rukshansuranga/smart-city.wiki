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

