# 🔐 What is Authentication?
`Authentication = Who are you`

👉 (This is a first step before authorization)

```mermaid
sequenceDiagram
  Client->>Server: Login Request
  Server-->>Client: User Identify Confirmed
  Server->>Auth: Authorization
```
> [!Note]
> Before you can access data or perform actions the system needs to know who you are

# 🟦 Basic Authentication

- **How it works**: Client sends `username:password` encoded in Base64 inside the HTTP header.

```makefile
Authorization: Basic dXNlcjpwYXNz
```
- **Pros**: Very simple, easy to implement.
- **Cons**: Insecure (credentials can be stolen if not using HTTPS), no built-in logout or token expiration.
# 🟥 Bearer Token Authentication

- **How it works**: Client sends an access token in the header.
```makefile
Authorization: Bearer <access_token>
```
- Characteristics: Token is issued on login and tied to the user.

- **Pros**: Fast, stateless, scalable.

- **Cons**: If a token is leaked, attackers can use it until it expires.

```mermaid
flowchart LR
    Client[Client]:::blue --> Token[Token]:::red
    Token --> API[API]:::purple
    API --> Success[Success]:::green
    Success --> Client

    classDef blue fill:#4285F4,stroke:#333,stroke-width:2px,color:#fff;
    classDef red fill:#EA4335,stroke:#333,stroke-width:2px,color:#fff;
    classDef purple fill:#9C27B0,stroke:#333,stroke-width:2px,color:#fff;
    classDef green fill:#34A853,stroke:#333,stroke-width:2px,color:#fff;
```

> [!Note]
> Standard approach in API design today, Fast and Stateless (Ex: RESTful API)

# 🟧 OAuth2 + JWTs

- **OAuth2**: A framework that allows login via third-party providers (Google, GitHub, Facebook…).

- **JWT (JSON Web Token)**: A stateless token format containing claims (user_id, scope, expiration).


**Flow:**

1. User logs in with a third-party provider (e.g., Google).

2. The provider authenticates and issues a token.

3. The app uses the token to access backend APIs.

```mermaid
flowchart LR
    User[User]:::blue --> Google[Google]:::red
    Google--> App[App]:::purple
    App--> Api[Api]:::green
    classDef blue fill:#4285F4,stroke:#333,stroke-width:2px,color:#fff;
    classDef red fill:#EA4335,stroke:#333,stroke-width:2px,color:#fff;
    classDef purple fill:#9C27B0,stroke:#333,stroke-width:2px,color:#fff;
    classDef green fill:#34A853,stroke:#333,stroke-width:2px,color:#fff;
```

> [!Note]
> JWTs are stateless => you don't need to store sessions

# 🟩 Access with Refresh Tokens
- Access Token expires fast (about 15-60 minutes), used for API calls
- Refresh Token lives longer (maybe Days/Weeks), used less often

> [!Note]
> Refresh tokens should generally bestored server-side for security reasons
> When access token expires, refresh token gets a new one behind the scenes

# 🟪 SSO + Identity Protocols
- Identity protocols define how apps securely exchange user login info

- **SSO (Single Sign-On)**: Authenticate once → access multiple applications.

- **Common Identity Protocols**:

  - **SAML** (older, widely used in enterprise).

  -** OAuth2 / OpenID Connect (OIDC)**: modern standards for web & mobile apps.

**Example**: Sign in with Google once → access Gmail, Drive, YouTube without logging in again.

🟨 Summary

- **Basic Auth**: Simple, but insecure for production use.

- **Bearer Token**: Fast, stateless, standard for APIs.

- **OAuth2 + JWTs**: Modern, supports third-party login, widely adopted.

- **Refresh Tokens**: Improve security and lifecycle management of access tokens.

- **SSO + Identity Protocols**: Seamless login experience across multiple systems.