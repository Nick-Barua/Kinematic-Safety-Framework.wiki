# ⚖️ Forensic Post-Incident Reconstruction

The **Kinematic Safety Framework (KSF)** is designed not only for real-time prevention but also for high-fidelity post-incident analysis. By integrating **Explainable AI (XAI)** and **Acoustic Logging**, the system provides a forensic audit trail admissible in legal and medical proceedings.

## 🧠 Explainable AI (SHAP Integration)
To move away from "Black Box" AI, KSF utilizes **SHAP (SHapley Additive exPlanations)** values. 
* **The Goal:** To identify exactly which sensor feature triggered an emergency braking event.
* **Forensic Utility:** In the event of a near-miss or collision, investigators can determine if the system prioritized the **LWIR Thermal** signature or the **NIR Stereo** depth map, providing transparency for insurance and legal liability.

## 🔊 Acoustic Verification (MFCC)
A unique feature of the AFODS architecture is the use of **Mel-Frequency Cepstral Coefficients (MFCC)** for audio classification.
* **Classification:** The system distinguishes between ambient road noise and the specific acoustic signature of a "Human Fall" or "Impact."
* **Validation:** This serves as a secondary corroborating factor to the visual/thermal detection, significantly reducing false positives in complex urban environments.



## 🏥 Clinical & Legal Medicine Alignment
This module directly supports research conducted at the **Shiga University of Medical Science (SUMS)**. By analyzing the "Classification Gap" of fallen pedestrians, we provide:
1. **Time-of-Fall Estimation:** Using kinematic data to reconstruct the sequence of events leading to ground contact.
2. **Pathological Correlation:** Matching sensor data with clinical injury patterns to improve future ADAS response thresholds.

> **Research Impact:** "Transitioning the role of the vehicle from a passive observer to a forensic witness."

---
*Back to [Home](https://github.com/Nick-Barua/Kinematic-Safety-Framework/wiki)*