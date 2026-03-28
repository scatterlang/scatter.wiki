# Ownership

Scatter's ownership system provides cryptographic proof of data provenance. Unlike Rust's ownership (which is about memory management), Scatter's ownership is about **identity** — proving who created, modified, or authorized access to a piece of data.

## The Owned[T] Type

`Owned[T]` wraps any value with an Ed25519 digital signature. The signature proves that a specific identity created or approved the data:

```scatter
@owned
type Document struct {
    content string
    author  string
}

func create(content string, key PrivateKey) Owned[Document] {
    doc := Document{content: content, author: "Alice"}
    return own(doc, key)  # Signs the document with the private key
}

func read(doc Owned[Document]) {
    # Verifies the signature before unwrapping
    data := unwrap(doc)
    print(data.content)
}
```

## Key Generation

Scatter uses Ed25519 for all cryptographic operations:

```scatter
import stdlib/crypto/keys

func main() {
    # Generate a new key pair
    identity := generateKeyPair()

    publicKey := identity.publicKey    # Share this
    privateKey := identity.privateKey  # Keep secret!
}
```

## Signing and Verification

The core operations for working with owned data:

```scatter
# Create owned data — signs with private key
func createOwned(userId string, key PrivateKey) Owned[UserData] {
    data := UserData{userId: userId, content: "important"}
    return own(data, key)
}

# Read owned data — verifies signature
func readOwned(owned Owned[UserData]) {
    data := unwrap(owned)
    print(data.userId)
}
```

### Direct Signing

You can also sign and verify arbitrary messages without the `Owned[T]` wrapper:

```scatter
func signMessage(msg string, key PrivateKey) Signature {
    return sign(msg, key)
}

func verifyMessage(msg string, sig Signature, key PublicKey) bool {
    return verify(msg, sig, key)
}
```

## Delegation

Delegation tokens grant temporary, scoped access to owned data:

```scatter
func shareAccess(
    doc Owned[Document],
    recipient PublicKey,
    duration float
) DelegationToken {
    # Create a time-limited access token
    return delegate(doc, recipient, "read", duration)
}

func accessWithToken(
    doc Owned[Document],
    token DelegationToken
) Document {
    # Verify the token and unwrap
    return unwrapWithToken(doc, token)
}
```

Delegation tokens have the following properties:
- **Time-limited** — Tokens expire after the specified duration
- **Scoped** — Tokens grant specific permissions (e.g., "read", "write")
- **Revocable** — The owner can invalidate tokens before expiry
- **Cryptographically signed** — Tokens cannot be forged

## Validating Tokens

Always validate delegation tokens before using them:

```scatter
func processWithToken(data Owned[Data], token DelegationToken) {
    if !isValidToken(token) {
        print("Invalid or expired token")
        return
    }
    # Proceed with validated token
    content := unwrapWithToken(data, token)
    process(content)
}
```

## Built-in Crypto Types

| Type | Description |
|------|-------------|
| `PrivateKey` | Ed25519 private key |
| `PublicKey` | Ed25519 public key |
| `Identity` | Key pair wrapper (contains both keys) |
| `Signature` | Digital signature |
| `DelegationToken` | Time-limited, scoped access grant |

## Combining Ownership with Privacy

Ownership and privacy annotations complement each other:

```scatter
@privacy:confidential
@owned
type PatientRecord struct {
    id   string
    data string
}
```

This means:
- The data has a cryptographic owner (verified via signature)
- The data is encrypted when transmitted between nodes
- Both constraints are enforced simultaneously

## Capability Requirements

Functions can require ownership proof to execute:

```scatter
@requires:owner
func ownerOnly(doc Owned[Document]) {
    # Only the data owner can call this function
    content := unwrap(doc)
    modify(content)
}

@requires:admin
func adminOperation() {
    # Only nodes with admin capability can run this
}
```

## See also

- [[Privacy-Annotations]] — Compile-time privacy enforcement
- [[Distribution]] — Secure distributed execution
- [[Type-System]] — Owned[T] as a generic type
