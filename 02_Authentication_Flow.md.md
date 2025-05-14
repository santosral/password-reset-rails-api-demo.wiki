# Authentication Flow Documentation

## 1. Signup Flow

### Description:
The user submits their credentials to create a new account. If successful, a JWT token is generated for authentication.

### Steps:
1. **Client Request**: The client sends a `POST` request to `/auth/signup` with the user's `email`, `password`, `password_confirmation`.

2. **Server Process**:
   - The server validates the incoming data.
   - A new `User` record is created using the `SignUpUser` service.
   - A JWT token is generated using the `CreateJwt` service.
   - A new session is created with the generated token and an expiration time.

3. **Response**: 
   - The server responds with a success message and the JWT token.
   - **Response example**:
     ```json
     {
       "jwt": "your_jwt_token_here"
     }
     ```

---

## 2. Login Flow

### Description:
The user logs into the system by submitting their credentials. Upon successful authentication, a JWT token is returned for future use.

### Steps:
1. **Client Request**: The client sends a `POST` request to `/auth/login` with `email` and `password`.
   - **Request example**:
     ```json
     {
       "email": "user@example.com",
       "password": "securepassword123"
     }
     ```

2. **Server Process**:
   - The server searches for the user by email.
   - It authenticates the password using `has_secure_password`.
   - If the credentials are valid, a JWT token is generated.
   - A new session is created with the JWT token and expiration time.

3. **Response**:
   - The server responds with a success message and the JWT token.
   - **Response example**:
     ```json
     {
       "jwt": "your_jwt_token_here"
     }
     ```

---

## 3. Logout Flow

### Description:
The user logs out of the system by deleting the session associated with their JWT token, invalidating their authentication.

### Steps:
1. **Client Request**: The client sends a `DELETE` request to `/auth/logout` with the JWT token in the `Authorization` header.
   - **Request example**:
     ```http
     DELETE /auth/logout
     Authorization: Bearer your_jwt_token_here
     ```

2. **Server Process**:
   - The server locates the session associated with the JWT token.
   - It deletes the session from the database, effectively logging the user out.

3. **Response**:
   - The server responds with a success message, confirming the logout.
   - **Response example**:
     ```json
     {
       "message": "Logged out successfully"
     }
     ```

---

## 4. Password Reset Flow

### Description:
The user requests a password reset by submitting their email address. A reset token is generated and sent via email. The user then uses the token to reset their password.

### Steps:

#### Step 1: Forgot Password (Request Reset Token)

1. **Client Request**: The client sends a `POST` request to `/auth/password/forgot` with the user's email.
   - **Request example**:
     ```json
     {
       "email": "user@example.com"
     }
     ```

2. **Server Process**:
   - The server checks if the email exists in the database.
   - If the user exists, a reset token is generated and saved in the `reset_tokens` table.
   - The token is sent to the user's email with a link to reset the password.

3. **Response**:
   - The server responds with a success message, confirming that the reset instructions have been sent.
   - **Response example**:
     ```json
     {
       "message": "Password reset instructions sent to your email"
     }
     ```

---

#### Step 2: Reset Password (Use Reset Token)

1. **Client Request**: The client sends a `POST` request to `/auth/password/reset` with the reset token and new password.
   - **Request example**:
     ```json
     {
       "token": "your_reset_token_here",
       "password": "new_secure_password"
     }
     ```

2. **Server Process**:
   - The server validates the reset token.
   - If valid, the server updates the user's password.
   - The token is marked as "used" to prevent reuse.
   - The password is updated in the `User` model.

3. **Response**:
   - The server responds with a success message, confirming that the password has been successfully updated.
   - **Response example**:
     ```json
     {
       "message": "Password successfully updated"
     }
     ```

---

## Authentication Flow Diagrams

### 1. Signup Flow (Sequence Diagram)

```mermaid
sequenceDiagram
    Client->>API Server: POST /auth/signup (email, password)
    API Server->>DB: Create new user
    API Server->>API Server: Generate JWT
    API Server->>DB: Create session with token
    API Server-->>Client: JWT token
