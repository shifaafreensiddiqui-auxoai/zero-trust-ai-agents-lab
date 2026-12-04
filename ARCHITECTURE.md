# High-Level Architecture: Zero-Trust AI Agents

This document describes the high-level architecture deployed in this lab to secure AI Agents using a Zero-Trust model on Google Cloud.

## Architecture Overview

The architecture implements a centralized Zero-Trust Policy Enforcement Point (PEP) at the network edge to secure communications between the AI Agent (Reasoning Engine) and its external tools (MCP Servers running on Cloud Run).

### Components

1. **AI Agent (Reasoning Engine)**
   - The core AI application (e.g., `hello-world-agent`) deployed on Vertex AI Reasoning Engine.
   - Operates with a specific **Agent Runtime Workload Identity**.

2. **Agent Gateway (Cloud Load Balancing & IAP)**
   - Acts as the central Policy Enforcement Point (PEP).
   - All egress traffic from the Agent to its tools is routed through this gateway.
   - **Identity-Aware Proxy (IAP)** is integrated with the gateway via a `google_network_services_authz_extension`.
   - The gateway enforces IAP egress authorization policies, verifying the identity of the caller (the Agent) before allowing traffic to proceed to the backend tools.

3. **Backend Tools (Cloud Run & Agent Registry)**
   - External tools (e.g., `agents-everywhere-sample-tool`) are deployed on Cloud Run.
   - These tools are registered as **MCP Servers** in the Agent Registry.
   - The Cloud Run services require authentication (`roles/run.invoker`), which is granted to both the compute service account and the Agent Runtime workload identity.

4. **Private Service Connect (PSC)**
   - A PSC network attachment (`gateway-egress-na`) connects the Agent's VPC network securely to the Agent Gateway.

### Traffic Flow

1. The AI Agent attempts to invoke a tool (e.g., `get_capital`).
2. The request is routed through the Private Service Connect (PSC) network attachment to the **Agent Gateway**.
3. The Agent Gateway intercepts the request and invokes the **IAP Authorization Extension**.
4. IAP verifies the identity of the caller using the `Authorization` and `X-Goog-User-Project` headers.
5. IAP evaluates the egress authorization policy configured on the requested **MCP Server** resource in the Agent Registry.
6. If the Agent's identity matches the policy (`roles/iap.egressor`), IAP signals the gateway to allow the request.
7. The Agent Gateway forwards the request to the target Cloud Run service.
8. Cloud Run evaluates its own IAM policy (`roles/run.invoker`) and, if authorized, executes the tool and returns the response.

### Security Boundaries Managed by Terraform

- **Authorization Extension:** Defined as `google_network_services_authz_extension.iap_authz_extension`. Configures IAP to inspect traffic and enforces the `iamEnforcementMode` (toggled from `DRY_RUN` to active enforcement).
- **Authorization Policy:** Defined as `google_network_security_authz_policy.egress_authz_policy`. Binds the IAP authorization extension to the Agent Gateway routing rules.
