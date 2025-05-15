### `users`
Stores registered users.

| Column         | Type     | Details                            |
|----------------|----------|-------------------------------------|
| id             | UUID     | Primary key (auto-generated)       |
| email_address  | string   | Unique, required                   |
| password_digest| string   | Securely hashed password           |
| created_at     | datetime | Auto-generated                     |
| updated_at     | datetime | Auto-generated                     |

---

### `password_reset_tokens`
Tracks password reset attempts securely.

| Column        | Type     | Details                              |
|---------------|----------|---------------------------------------|
| id            | UUID     | Primary key (auto-generated)         |
| user_id       | UUID     | Foreign key to users (required)      |
| token_digest  | string   | Hashed token (unique, required)      |
| expires_at    | datetime | Expiration timestamp (required)      |
| used_at       | datetime | Timestamp when token was used        |
| revoked_at    | datetime | Timestamp when token was revoked     |
| user_agent    | string   | Browser/device info                  |
| ip_address    | string   | Request origin IP                    |
| created_at    | datetime | Auto-generated                       |
| updated_at    | datetime | Auto-generated                       |

---

### `sessions`
Manages login sessions and access token lifecycles.

| Column        | Type     | Details                              |
|---------------|----------|---------------------------------------|
| id            | UUID     | Primary key (auto-generated)         |
| user_id       | UUID     | Foreign key to users (required)      |
| jti           | string   | Unique token identifier (required)   |
| ip_address    | string   | IP of session origin                 |
| user_agent    | string   | Client device info                   |
| expires_at    | datetime | Expiration timestamp (required)      |
| revoked_at    | datetime | Timestamp when session was revoked   |
| created_at    | datetime | Auto-generated                       |
| updated_at    | datetime | Auto-generated                       |

---

### Extensions

- `pgcrypto`: Used for generating UUIDs via `gen_random_uuid()`

---

This schema supports a secure authentication flow with reset tokens and tokenized sessions.
