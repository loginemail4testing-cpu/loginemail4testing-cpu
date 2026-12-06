```mermaid
flowchart TD
    A[Local request fixture and key] --> B[Reconstruct signature base]
    B --> C[Python engine]
    B --> D[Go engine]
    C --> E[Compare verification results]
    D --> E
    E --> F{Verification outcome}
    F -->|Valid| G[Evaluate coverage and application observations]
    F -->|Invalid or error| H[Record rejection or inconclusive result]
    G --> I[Validate digest and signature policy]
    I --> J[Generate report]
    H --> J
```
