```mermaid
graph TD

subgraph " "
    Start((START))
    End((END))

    A[Frame Inspection]
    B[PID Autotune]
    C[E-Step]
    D[XYZ Step]
    E[Acceleration]
    F[Speed]

    subgraph " "
        G[Bed Calibration]
        H[Z-Offset]
        I[Max Flow]
        J[Shaping Input]
        K[Pressure Advance]
        L[Temperature]
        M[Retraction]
        N[Skew]
        O[Flow]
    end

    Start --> A

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    B --> G
    C --> G
    D --> G
    E --> G
    F --> G
    G --> H
    H --> I
    I --> J
    I -- Environment unchanged --> K
    J --> K
    K --> L
    L --> M
    M --> N
    M --> O

    N --> End
    O --> End

end
```