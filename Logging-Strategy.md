To ensure observability, traceability, and security, the application logs critical events and metadata at various stages of password reset flow.

---

### Metadata Logged on Every Request

- **IP Address** – The client's IP address
- **User Agent** – The client application's user agent string
- **Request ID** – A unique UUID for each request
- **Request URL** – The full path and query string
- **User ID** – If the request is authenticated, the current user ID

#### Request Password Reset
1. **Request Initiation**
   - A log entry is made when a password reset is initiated:
     ```
     [REQUEST_PASSWORD_RESET] Request initiated
     ```

2. **Token Generation Success**
   - When a valid user is found and a reset token is successfully created:
     ```
     [REQUEST_PASSWORD_RESET] Token generated for user_id={user.id}
     ```

3. **Token Generation Failure**
   - If the token fails to save due to validation errors:
     ```
     [REQUEST_PASSWORD_RESET] Token generation failed, errors=...

---
#### Change Password

1. **Password Reset Attempt**
   - Logs when a password reset process starts:
     ```
     [CHANGE_PASSWORD] Password reset attempt
     ```

2. **Password Reset Success**
   - Logs on successful password update with user and session IDs:
     ```
     [CHANGE_PASSWORD] Password reset successful for user_id={user.id}, session_id={session.id}
     ```

3. **Validation Failure**
   - Logs when password validation fails with error details:
     ```
     [CHANGE_PASSWORD] Validation failed for user_id={user.id}, errors=...
     ```

4. **Unexpected Error**
   - Logs unexpected exceptions with full error info:
     ```
     [CHANGE_PASSWORD] Unexpected error for user_id={user.id}, error={error_class}, message={error_message}
     ```

---

### 🚫 What Not to Log
- Email address
- Raw passwords
- Raw reset tokens
- Access tokens
