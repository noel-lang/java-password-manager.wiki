```mermaid
sequenceDiagram
    participant User as User
    participant Client as Client
    participant Server as Server
    User->>Client: Enter username and password
    Client->>Client: Generate salt
    Client->>Client: Append salt to password & hash
    Client->>Server: Send username, hashed password, salt to security questions
    Server->>Server: Store username, hashed password, salt
    Server-->>Client: Acknowledge successful registration
    Client-->>User: Confirm successful registration
```