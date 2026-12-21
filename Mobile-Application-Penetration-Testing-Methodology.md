# Mobile Application Penetration Testing Methodology

## 1. Testing Approaches

Mobile application penetration testing can be performed using three different approaches depending on the level of knowledge and access provided to the penetration tester.

| Testing Type | Knowledge Level | Best For | Weaknesses |
|---|---|---|---|
| **Black-Box** | No knowledge | Simulating real-world attacks | Limited visibility into code flaws |
| **White-Box** | Full access | Deep security analysis | Time-consuming and requires source code |
| **Gray-Box** | Partial knowledge | Realistic attack simulations | Requires some internal access |


## 2. Threat Modeling

Threat modeling is the process of identifying potential threats, analyzing security risks, and understanding how an attacker could compromise a mobile application.

### 2.1 Risk Assessment

Threat modeling helps identify and evaluate security risks.

- **Risk Identification:** Identify potential threats and vulnerabilities.
- **Risk Level:** Determine the severity of each identified risk.

### 2.2 Key Elements of Threat Modeling

| Element | Description |
|---|---|
| Assets | Identify valuable resources that need protection. |
| Communication | Identify how application components communicate and exchange data. |
| Trust Boundaries | Identify boundaries between components with different levels of trust. |

### 2.3 Examples of Threats to Investigate

During threat modeling, consider the following security questions:

- **Authentication:** Can the login mechanism be bypassed?
- **Session Management:** Is the logout mechanism properly implemented?
- **Access Control:** Can users access resources they are not authorized to access?
- **Data Protection:** Is sensitive information adequately protected?

### 2.4 Threat Modeling Objectives

- Identify critical application assets.
- Understand communication between components.
- Identify trust boundaries.
- Discover potential attack scenarios.
- Evaluate the associated risk levels.
- Prioritize security weaknesses based on their impact.

# Static vs Dynamic Analysis

| Criteria | Static Analysis (SAST) | Dynamic Analysis (DAST) |
|---|---|---|
| **Definition** | Analyzes the application without running it. | Analyzes the application while running it. |
| **Execution Required?** | No | Yes |
| **Analysis Target** | Source code / Application files | Running application |
| **General Understanding** | Provides a general idea about the application. | Observes application behavior during execution. |
| **Finds Hardcoded Secrets?** | Yes | No |
| **Finds Runtime Issues?** | No | Yes |
| **Finds API Weaknesses?** | Limited | Yes |
| **Identifies Insecure Code Patterns?** | Yes | Limited |
| **Example Vulnerabilities** | Hardcoded credentials, insecure code patterns. | Unencrypted credentials, insecure data storage, runtime issues. |
| **Main Advantage** | Identifies issues without executing the application. | Identifies vulnerabilities during execution. |
| **Main Limitation** | Cannot directly identify runtime vulnerabilities. | Requires a running application and testing environment. |
---
