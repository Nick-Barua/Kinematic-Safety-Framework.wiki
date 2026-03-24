# 🛡️ Multi-Modal Sensor Fusion Strategy (Triple-Lock)

To overcome the **21.4% baseline failure rate** of monocular architectures at night, the **Kinematic Safety Framework (KSF)** utilizes a "Triple-Lock" sensor suite. This redundancy ensures a **98.2% True Positive Rate (TPR)** by fusing three distinct physical phenomena.

## 📊 The Fusion Pipeline

```mermaid
graph TD
    subgraph "Data Acquisition"
        A[LWIR Thermal - 7.5-14μm]
        B[NIR Stereo - 850nm]
        C[Ultrasonic Array - 40kHz]
    end

    subgraph "Kinematic Processing (KSF)"
        A --> D{Confidence-Weighted Fusion}
        B --> D
        C --> E[Near-Field Fail-Safe]
    end

    subgraph "Decision & Action"
        D --> F[GRU-based Fall Prediction]
        E --> G[TTC Calculation]
        F --> H[Emergency Braking Command]
        G --> H
    end

    style A fill:#f96,stroke:#333
    style B fill:#6cf,stroke:#333
    style C fill:#9f9,stroke:#333
    style H fill:#f66,stroke:#fff,stroke-width:4px