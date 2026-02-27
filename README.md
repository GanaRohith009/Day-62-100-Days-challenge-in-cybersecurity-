# Day-62-100-Days-challenge-in-cybersecurity-
## 📅 Day 62: Brute Force Attacks & Prevention Strategies

### 🔍 Overview
Today's study focused on the mechanics of **Brute Force Attacks** and the defensive measures required to mitigate them. Brute force is an exhaustive search technique where an attacker uses automation to guess credentials.

### ⚔️ Attack Methodologies
| Attack Type | Description |
| :--- | :--- |
| **Simple Brute Force** | Iterating through all possible character combinations ($26^n$). |
| **Dictionary Attack** | Utilizing pre-defined lists of common words and leaked passwords. |
| **Credential Stuffing** | Injecting stolen username/password pairs from third-party breaches. |

### 🛡️ Defensive Mechanisms
* **Increased Entropy:** Utilizing complex, long passwords to exponentially increase the computational cost of an attack.
* **Account Lockout:** Implementing a threshold (e.g., 5 failed attempts) to trigger a temporary or permanent account lock.
* **Multi-Factor Authentication (MFA):** Adding a physical/biometric layer that renders a guessed password useless on its own.
* **Rate Limiting & Monitoring:** Using server-side logic to identify and block suspicious IP behavior in real-time.

### 📈 Visual Progress
![Brute Force Summary Table](path_to_your_image.jpg)

---
*Part of the 100 Days of Cybersecurity Challenge.*
