# GenesisChain Architecture Documentation

This document provides comprehensive architectural diagrams explaining the GenesisChain system design, data flow, and component interactions.

## Table of Contents
- [System Architecture](#system-architecture)
- [Data Processing Pipeline](#data-processing-pipeline)
- [Component Interaction](#component-interaction)
- [Repository Structure](#repository-structure)
- [Blockchain Enrollment Flow](#blockchain-enrollment-flow)
- [File Format Structure](#file-format-structure)
- [Processing State Machine](#processing-state-machine)

---

## System Architecture

High-level overview of the GenesisChain DNA-to-Blockchain system:

```mermaid
graph TB
    subgraph "Input Layer"
        A[DNA Genome Data] --> B[Input Validation]
    end

    subgraph "Processing Layer"
        B --> C[Hash Generation<br/>SHA256]
        C --> D[Data Chunking<br/>Fixed-size chunks]
        D --> E[Compression<br/>gzip/LZMA]
        E --> F[Error Correction<br/>Reed-Solomon]
        F --> G[Proof-of-Work<br/>Hashcash]
    end

    subgraph "Storage Layer"
        G --> H[JSON Assembly]
        H --> I[DNA Digital Storage File]
    end

    subgraph "Blockchain Layer"
        I --> J[Blockchain Enrollment]
        J --> K[Immutable Ledger]
    end

    style A fill:#e1f5ff
    style I fill:#fff4e1
    style K fill:#e8f5e9
```

---

## Data Processing Pipeline

Detailed step-by-step processing flow with file inputs/outputs:

```mermaid
flowchart LR
    A[("Original File<br/>(any format)")] --> B["get_file_hash.py<br/>🔐 SHA256 Hashing"]
    B --> C{{"original_hash.txt"}}

    A --> D["chunk_data.py<br/>✂️ Data Chunking"]
    D --> E{{"chunked_data.json"}}

    E --> F["compress_data.py<br/>🗜️ Compression"]
    F --> G{{"compressed_data.json"}}

    G --> H["apply_error_correction.py<br/>🛡️ Error Correction"]
    H --> I{{"error_correction_data.json"}}

    I --> J["generate_proof_of_work.py<br/>⛏️ PoW Mining"]
    J --> K{{"proof_of_work.json"}}

    C --> L["create_dna_digital_storage_file.py<br/>📦 Assembly"]
    E --> L
    G --> L
    I --> L
    K --> L

    L --> M[("dna_digital_storage.json<br/>✅ Blockchain-Ready")]

    style A fill:#ffebee
    style M fill:#e8f5e9
    style B fill:#e3f2fd
    style D fill:#e3f2fd
    style F fill:#e3f2fd
    style H fill:#e3f2fd
    style J fill:#e3f2fd
    style L fill:#fff3e0
```

---

## Component Interaction

How Python modules interact within the GenesisChain ecosystem:

```mermaid
graph TD
    subgraph "Core Modules"
        A[get_file_hash.py]
        B[chunk_data.py]
        C[compress_data.py]
        D[apply_error_correction.py]
        E[generate_proof_of_work.py]
        F[create_dna_digital_storage_file.py]
    end

    subgraph "Standard Libraries"
        G[hashlib]
        H[gzip]
        I[base64]
        J[json]
    end

    subgraph "Data Files"
        K[(chunked_data.json)]
        L[(compressed_data.json)]
        M[(error_correction_data.json)]
        N[(proof_of_work.json)]
        O[(dna_digital_storage.json)]
    end

    A -->|uses| G
    B -->|uses| J
    B -->|outputs| K

    C -->|uses| H
    C -->|uses| I
    C -->|reads| K
    C -->|outputs| L

    D -->|reads| L
    D -->|outputs| M

    E -->|uses| G
    E -->|reads| L
    E -->|outputs| N

    F -->|uses| J
    F -->|reads| K
    F -->|reads| L
    F -->|reads| M
    F -->|reads| N
    F -->|outputs| O

    style F fill:#ffeb3b
    style O fill:#4caf50,color:#fff
```

---

## Repository Structure

Visual representation of the GenesisChain directory layout:

```mermaid
graph TD
    A[GenesisChain/] --> B[README.md]
    A --> C[ARCHITECTURE.md]
    A --> D[LICENSE]

    A --> E[files/]
    E --> E1[*.py - 6 Python scripts]
    E --> E2[readme.md]
    E --> E3[start_here/]
    E3 --> E4[setup_venv.sh]
    E3 --> E5[docker/]
    E5 --> E6[DockerFile]
    E5 --> E7[requirements.txt]
    E5 --> E8[readme.md]

    A --> F[mermaid/]
    F --> F1[verbose_mer.mmd]
    F --> F2[mindmap_chain.mmd]
    F --> F3[readme.md]

    A --> G[header/]
    G --> G1[readme.md]

    A --> H[bookmarks/]
    H --> H1[bookmarks.md]

    A --> I[.git/]

    style A fill:#2196f3,color:#fff
    style E fill:#4caf50,color:#fff
    style F fill:#ff9800,color:#fff
    style E3 fill:#9c27b0,color:#fff
    style E5 fill:#673ab7,color:#fff
```

---

## Blockchain Enrollment Flow

Detailed proof-of-work and blockchain integration process:

```mermaid
sequenceDiagram
    participant U as User
    participant H as Hasher
    participant P as PoW Generator
    participant B as Blockchain
    participant L as Ledger

    U->>H: Submit DNA data file
    H->>H: Calculate SHA256 hash
    H->>U: Return data hash

    U->>P: Request PoW with difficulty

    loop Mining Process
        P->>P: Increment nonce
        P->>P: Hash(data + nonce)
        P->>P: Check hash difficulty
    end

    P->>U: Return valid PoW (nonce, hash)

    U->>B: Submit DNA storage file + PoW
    B->>B: Verify PoW validity
    B->>B: Verify data integrity

    alt Valid
        B->>L: Enroll in blockchain
        L->>L: Create immutable record
        L->>U: Enrollment confirmed
    else Invalid
        B->>U: Rejection (invalid PoW)
    end
```

---

## File Format Structure

Hierarchical structure of the DNA Digital Storage JSON file:

```mermaid
graph TD
    A[dna_digital_storage.json] --> B[header]
    A --> C[data]
    A --> D[compression]
    A --> E[error_correction]
    A --> F[blockchain_enrollment]

    B --> B1[format_version: 1.0]
    B --> B2[metadata]
    B --> B3[original_data_hash]
    B --> B4[compression_algorithm]
    B --> B5[error_correction_algorithm]

    B2 --> B2A[creator]
    B2 --> B2B[date]
    B2 --> B2C[source]

    C --> C1[chunked_data: Array]
    C1 --> C1A[chunk_1]
    C1 --> C1B[chunk_2]
    C1 --> C1C[...]
    C1 --> C1D[chunk_N]

    D --> D1[compressed_data: Base64]

    E --> E1[error_correction_data: RS-encoded]

    F --> F1[proof_of_work]
    F1 --> F1A[nonce]
    F1 --> F1B[hash]
    F1 --> F1C[difficulty]
    F1 --> F1D[time_taken]

    style A fill:#ff5722,color:#fff
    style B fill:#2196f3,color:#fff
    style C fill:#4caf50,color:#fff
    style D fill:#ff9800,color:#fff
    style E fill:#e91e63,color:#fff
    style F fill:#ffeb3b
```

---

## Processing State Machine

State transitions during DNA data processing:

```mermaid
stateDiagram-v2
    [*] --> InputValidation: DNA file submitted

    InputValidation --> Hashing: File valid
    InputValidation --> Error: Invalid file

    Hashing --> Chunking: Hash generated
    Chunking --> Compressing: Data chunked
    Compressing --> ErrorCorrection: Data compressed
    ErrorCorrection --> ProofOfWork: EC applied

    ProofOfWork --> Mining: Start PoW
    Mining --> Mining: Increment nonce<br/>Check difficulty
    Mining --> Assembly: Valid hash found

    Assembly --> Complete: JSON assembled
    Complete --> [*]: Ready for blockchain

    Error --> [*]: Process aborted

    note right of Mining
        Iterative process until
        hash meets difficulty target
    end note

    note right of Complete
        File contains all 5 sections:
        - Header
        - Data
        - Compression
        - Error Correction
        - Blockchain Enrollment
    end note
```

---

## Algorithm Selection Matrix

Recommended algorithms for different use cases:

```mermaid
graph LR
    subgraph "Compression Options"
        A1[High Ratio] --> A2[LZMA/NASC]
        A3[Fast Speed] --> A4[gzip]
        A5[Random Access] --> A6[CRAM]
    end

    subgraph "Error Correction Options"
        B1[Burst Errors] --> B2[Reed-Solomon]
        B3[Low Overhead] --> B4[LDPC]
        B5[Unknown Error Rate] --> B6[Fountain Codes]
    end

    subgraph "Proof-of-Work Options"
        C1[Classic] --> C2[Hashcash]
        C3[ASIC-Resistant] --> C4[Ethash]
        C5[Hardware Fair] --> C6[ProgPoW]
    end

    style A1 fill:#e3f2fd
    style A3 fill:#e3f2fd
    style A5 fill:#e3f2fd
    style B1 fill:#f3e5f5
    style B3 fill:#f3e5f5
    style B5 fill:#f3e5f5
    style C1 fill:#fff3e0
    style C3 fill:#fff3e0
    style C5 fill:#fff3e0
```

---

## Deployment Diagram

Development and deployment workflow:

```mermaid
graph TB
    subgraph "Development Environment"
        A[Local Machine] --> B[Python 3.12]
        B --> C[Virtual Environment]
        C --> D[Install Dependencies]
    end

    subgraph "Docker Deployment"
        E[DockerFile] --> F[Python 3.12-slim]
        F --> G[Copy Source Files]
        G --> H[Install requirements.txt]
        H --> I[Container Ready]
    end

    subgraph "Git Workflow"
        J[Clone Repository] --> K[Feature Branch]
        K --> L[Development]
        L --> M[Commit Changes]
        M --> N[Push to Remote]
        N --> O[Pull Request]
    end

    D --> L
    I --> L

    style A fill:#e1f5ff
    style E fill:#e3f2fd
    style J fill:#f3e5f5
```

---

## Data Privacy & Security Model

Chain-of-custody and privacy guarantees:

```mermaid
graph TD
    A[Original DNA Data] --> B{Encryption}
    B -->|AES-256| C[Encrypted Data]

    C --> D[Hash Generation]
    D --> E[Hash stored on Blockchain]

    A --> F[Access Control]
    F --> G[Cryptographic Keys]
    G --> H[Multi-factor Auth]

    E --> I[Blockchain Ledger]
    I --> J[Immutable Record]

    J --> K[Audit Trail]
    K --> L[Chain-of-Custody]

    C --> M[Decentralized Storage]
    M --> N[IPFS/Similar]

    G --> O[Key Management]
    O --> P[Cold Storage]
    O --> Q[Access Control Lists]

    style A fill:#ffebee
    style C fill:#e8f5e9
    style E fill:#fff3e0
    style J fill:#e1f5ff

    style I fill:#2196f3,color:#fff
    style L fill:#4caf50,color:#fff
```

---

## Summary

These architectural diagrams provide comprehensive visual documentation of:

1. **System Architecture** - Overall system design and layers
2. **Data Processing Pipeline** - Step-by-step data transformation
3. **Component Interaction** - Module dependencies and data flow
4. **Repository Structure** - Project organization
5. **Blockchain Enrollment** - PoW and blockchain integration
6. **File Format** - JSON structure hierarchy
7. **State Machine** - Processing workflow states
8. **Algorithm Selection** - Recommendations for different scenarios
9. **Deployment** - Development and production workflows
10. **Security Model** - Privacy and chain-of-custody guarantees

For implementation details, see [README.md](README.md) and individual module documentation.
