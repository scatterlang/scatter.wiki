# Privacy Annotations

Scatter enforces data privacy at compile time. The `@privacy` annotation controls where data can flow, and the compiler rejects programs that violate privacy constraints.

## Privacy Levels

### @privacy:secret

Data marked `@privacy:secret` never leaves the local node. The compiler rejects any attempt to transmit it over the network:

```scatter
@privacy:secret
type Credentials struct {
    username string
    password string
}

@scopes:device
func processLocally(creds Credentials) {
    # OK: stays on the device
    print("Processing locally")
}

@scopes:cloud
func sendToCloud(creds Credentials) {
    distribute store(creds)  # COMPILE ERROR: cannot transmit secret type
}
```

Use `@privacy:secret` for data that must never cross a process or network boundary: private keys, passwords, personal identifiable information, medical records.

### @privacy:confidential

Data marked `@privacy:confidential` can be transmitted but is automatically encrypted in transit:

```scatter
@privacy:confidential
type MedicalRecord struct {
    patientId string
    diagnosis string
}

func transmit(record MedicalRecord) {
    # Automatically encrypted when sent over the network
    distribute processRecord(record)
}
```

Use `@privacy:confidential` for data that needs to move between nodes but should be protected during transmission.

### @privacy:public

No restrictions on transmission:

```scatter
@privacy:public
type PublicStats struct {
    viewCount int
}
```

Data with no `@privacy` annotation defaults to public.

## Transitive Privacy Propagation

Privacy is transitive. If a struct contains a `@privacy:secret` field, the entire struct becomes secret:

```scatter
@privacy:secret
type SSN struct {
    value string
}

# PersonRecord is implicitly @privacy:secret because it contains SSN
type PersonRecord struct {
    name string
    ssn  SSN
}

func sendPerson(p PersonRecord) {
    distribute store(p)  # COMPILE ERROR: PersonRecord is secret (contains SSN)
}
```

This propagation extends through arrays and optionals:

```
privacy(T) = secret  =>  privacy([]T) = secret
privacy(T) = secret  =>  privacy(?T) = secret
privacy(T) = secret  =>  privacy(struct { ..., f: T, ... }) = secret
```

## Combining Privacy with Scopes

Privacy annotations work together with scope annotations to create powerful data flow controls:

```scatter
@privacy:secret
type UserProfile struct {
    preferences []string
    history     []string
}

# Cloud function for ML inference
@scopes:cloud
@gpu
@parallel
func infer(features []float) []float {
    return runModel(features)
}

# Device function extracts non-secret features
@scopes:device
func extractFeatures(profile UserProfile) []float {
    return vectorize(profile.preferences)
}

@scopes:device
func recommend(profile UserProfile) []string {
    # Extract features locally — profile is secret, stays on device
    features := extractFeatures(profile)

    # Send only features (not secret) to cloud
    predictions := distribute infer(features)

    # Decode predictions locally
    return decodeRecommendations(predictions)
}
```

In this pattern:
- `UserProfile` never leaves the device (compiler enforced)
- Only numeric feature vectors are transmitted
- The model runs on a cloud GPU
- Results are decoded back on the device

## Privacy on Fields

Individual struct fields can carry privacy annotations:

```scatter
type User struct {
    name  string
    @privacy:secret
    password string
}
```

When any field is secret, the entire struct is treated as secret for serialization purposes.

## Security Guarantees Summary

| Feature | Guarantee |
|---------|-----------|
| `@privacy:secret` | Compile-time: data never serialized or transmitted |
| `@privacy:confidential` | Runtime: data encrypted in transit |
| `@privacy:public` | No restrictions |
| Transitive propagation | Structs containing secret fields are automatically secret |

## See also

- [[Ownership]] — Cryptographic data signatures
- [[Distribution]] — Scope-based code routing
- [[Type-System]] — Privacy as part of the type system
