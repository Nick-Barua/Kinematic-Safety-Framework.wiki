# 📉 Dynamic Risk Modeling (RASA)

The **Risk-Aware Safety Architecture (RASA)** provides the mathematical foundation for autonomous decision-making in high-latency and high-uncertainty environments, such as **Beyond Visual Line of Sight (BVLOS)** UAV operations.

## 📐 The Core Equation
The instantaneous risk $R(t)$ at any given time $t$ is defined by the weighted summation of sensor uncertainty and system latency:

$$R(t) = \alpha \cdot U_s(t) + \beta \cdot L_c(t)$$

### Variable Definitions:
* **$U_s(t)$ (Sensor Uncertainty):** A probabilistic metric derived from the multi-modal fusion layer (LWIR/NIR). It quantifies the entropy in the detection signal (e.g., due to fog, glare, or sensor degradation).
* **$L_c(t)$ (Communication Latency):** The round-trip time (RTT) or processing delay, particularly critical in SATCOM-linked UAVs or edge-computing ADAS.
* **$\alpha, \beta$ (Weighting Coefficients):** Environment-specific constants that prioritize either signal clarity or system responsiveness.

---

## 🛰️ Application in BVLOS UAV Flight
In BVLOS (Beyond Visual Line of Sight) operations, the operator cannot physically see the aircraft. The RASA model replaces the human "gut feeling" with a quantified safety metric.

1.  **Autonomous Fail-Safe:** If $R(t)$ exceeds a pre-defined safety threshold (determined by ISO 26262 ASIL standards), the UAV automatically initiates a "Return to Home" or "Emergency Loiter" command.
2.  **Latency Compensation:** If SATCOM latency $L_c$ increases due to atmospheric interference, the $\beta$ coefficient forces the system to increase its safety buffer zone, effectively "slowing down" the decision logic to maintain safety.



---

## 🚗 Application in Automotive Safety (AFODS)
While originally designed for UAVs, this model is a core pillar of the **AFODS** architecture:
* **Night/Rain Scenarios:** In heavy rain, $U_s(t)$ increases. The RASA engine detects this and triggers the **Ultrasonic** "Triple-Lock" early to compensate for reduced optical range.
* **Predictive Braking:** By calculating $R(t)$ in real-time, the vehicle can initiate proactive braking **0.3–0.8s** earlier than a standard reactive system, directly saving lives in "Invisible Pedestrian" cases.

> **Research Impact:** This formula bridges the gap between theoretical "Functional Safety" and the unpredictable reality of field operations.

---
*Back to [Home](https://github.com/Nick-Barua/Kinematic-Safety-Framework/wiki)*