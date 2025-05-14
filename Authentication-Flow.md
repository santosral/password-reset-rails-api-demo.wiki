1. **User Signup**
- **Request**: Client sends a `POST` request to `/auth/signup` with user details (email, password).
- **Process**:
  1. The user is created in the `users` table.
  2. A **JWT token** is generated using the `JwtService`.
  3. A **session** is created in the `sessions` table with the `user_id` and the generated JWT token.
  4. The client receives the JWT token in the response.

Transaction Handling:
- User creation, JWT generation, and session creation occur in a **transaction** to ensure consistency. If any operation fails, the transaction is rolled back.

2. User Login
- **Request**: Client sends a `POST` request to `/auth/login` with email and password.
- **Process**:
  1. The server validates the user credentials.
  2. If valid, a **JWT token** is generated.
  3. A **session** is created for the user in the `sessions` table.
  4. The JWT token is returned to the client.
  
Token Expiry:
- JWT tokens are set to expire (e.g., 15 minutes), but the session will track whether the token has been invalidated (e.g., user logs out).

3. User Logout (Session Invalidation)
- **Request**: Client sends a `DELETE` request to `/auth/logout` with the JWT token.
- **Process**:
  1. The server checks if the session exists for the JWT token in the `sessions` table.
  2. The session is **deleted**, invalidating the JWT token.
  3. The client is logged out and must authenticate again with a valid JWT token.
