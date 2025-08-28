# What is Authentication?
`Authentication = Who are you`

(This is  a first step before authorization)

```mermaid
sequenceDiagram
  Client->>Server: Login Request
  Server-->>Client: User Identify Confirmed
  Server->>Auth: Authorization
```
> [!Note]
> Before you can access data or perform actions the system needs to know who you are

# Basic Authentication
`base64(username + password)`

# Bearer Token Authentication
`Bearer <access_token>`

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

# OAuth2 + JWTs
`Used in login with Google, GitHub, Facebook`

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