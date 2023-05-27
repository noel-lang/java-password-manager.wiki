sequenceDiagram
    participant User as User
    participant Client as Client
    participant Server as Server
    User->>Client: Enter username and password
    Client->>Server: Send username to fetch associated salt
    Server-->>Client: Return associated salt
    Client->>Client: Append salt to entered password & hash
    Client->>Server: Send username and hashed password
    Server->>Server: Compare received hashed password with stored hashed password
    Server-->>Client: Authentication result
    Client-->>User: Display authentication result