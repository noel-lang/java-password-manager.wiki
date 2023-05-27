### API Overview

| Bezeichnung | Pfad | Payload |
|-------------|------|---------|

### Neues Passwort anlegen

```mermaid
sequenceDiagram
    participant User as User
    participant Client as Client
    participant Server as Server
    User->>Client: Enter service details and password
    Client->>Client: Encrypt password with derived key
    Client->>Server: Send username, service details and encrypted password
    Server->>Server: Store encrypted password and associated service details
    Server-->>Client: Acknowledge successful storage
    Client-->>User: Confirm successful password addition
```

### Encryption Key ableiten

```mermaid
sequenceDiagram
    participant User as User
    participant Client as Client
    User->>Client: Enter master password
    Client->>Client: Apply salt and hash function to master password
    Client->>Client: Use hashed password to derive encryption key
```

```js
async function deriveKey(password, salt, keyUsage) {
    // encode the password
    let enc = new TextEncoder();
    let passwordBuffer = enc.encode(password);
  
    // import the password as a key
    let passwordKey = await window.crypto.subtle.importKey(
        'raw',
        passwordBuffer,
        { name: 'PBKDF2' },
        false,
        ['deriveBits', 'deriveKey']
    );

    // derive an AES-GCM key
    let key = await window.crypto.subtle.deriveKey(
        {
            name: 'PBKDF2',
            salt: salt,
            iterations: 100000,
            hash: 'SHA-256'
        },
        passwordKey,
        { name: 'AES-GCM', length: 256 },
        true,
        keyUsage
    );

    return key;
}

// usage (example, the real salt comes from the server)
let salt = window.crypto.getRandomValues(new Uint8Array(16)); // generate a random salt
let password = 'your password';
let keyUsage = ['encrypt', 'decrypt'];
deriveKey(password, salt, keyUsage)
    .then(key => {
        console.log(key);
    })
    .catch(console.error);
```