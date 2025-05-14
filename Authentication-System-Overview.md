# Authentication System Overview

This authentication system combines **JWT** for authentication with **sessions** for tracking user login states and managing session invalidation.

### Key Features:
- **JWT Authentication**: Used to verify user identity for API requests.
- **Sessions for Security**: Sessions are used to track active logins and provide mechanisms for session invalidation (logout, reset password, security concerns).
- **Token Expiry**: Sessions allow server-side management of JWT tokens to track their validity.
