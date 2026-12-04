# Process and Theory: Zero-Trust AI Agents

This document covers the fundamental concepts, theories, and processes applied in this lab to secure AI Agents implementing a Zero-Trust architecture on Google Cloud.

## 1. Zero-Trust Concepts
The core principle of Zero Trust is "never trust, always verify." In traditional architectures, once an entity is inside the corporate network, it is often implicitly trusted. Zero Trust removes this implicit trust and requires strict identity verification for every person, device, and application trying to access resources, regardless of whether they are sitting within the network perimeter or accessing it remotely.

In the context of AI Agents:
- **Agents are Treat as External Entities:** Even if the agent is deployed within a VPC, its access to tools, APIs, and data sources must be explicitly authorized.
- **Micro-segmentation & Least Privilege:** The agent is granted only the permissions it absolutely needs to perform its tasks.
- **Continuous Verification:** Every request made by the agent is authenticated and authorized dynamically.

## 2. Identity-Aware Proxy (IAP) Edge Blocking
Google Cloud Identity-Aware Proxy (IAP) acts as a central Policy Enforcement Point (PEP) at the network edge. It intercepts web requests sent to your applications and verifies the user's or service's identity and context before granting access.

### DRY_RUN vs. Active Enforcement
- **DRY_RUN Mode:** When `iamEnforcementMode` is set to `DRY_RUN`, IAP evaluates the authorization policies and logs the outcome (whether the request would be allowed or denied) but does not actively block the request. This is crucial for testing and auditing policies without disrupting service availability.
- **Active Enforcement:** When `iamEnforcementMode` is set to `null` (or active), IAP actively blocks any request that does not meet the authorization criteria. In this lab, we transitioned from `DRY_RUN` to active enforcement to secure the Agent Gateway.

## 3. Agent Identity and Workload Identity
To securely interact with Google Cloud resources, the AI Agent needs an identity.
- **Agent Runtime Workload Identity:** The Reasoning Engine (Agent Runtime) is assigned a specific workload identity (e.g., `principal://agents.global.org-...`).
- **Service Account Impersonation:** The default compute service account is granted the `roles/iam.serviceAccountTokenCreator` role on the Agent Runtime workload identity. This allows the agent to impersonate the service account or generate tokens to authenticate its requests to other services (like Cloud Run tools).

## 4. Model Context Protocol (MCP) Server Integrations
The Model Context Protocol (MCP) standardizes how AI models interact with external tools and data sources.
- **Agent Registry:** We registered our Cloud Run service (`agents-everywhere-sample-tool`) as an MCP server in the Agent Registry.
- **Tool Specification:** The service was registered with `mcp-server-spec-type=tool-spec`, exposing specific tools (`get_capital`, `get_hostname`, `get_sanitized_record`) to the agent.
- **IAP Egress Authorization:** To ensure the agent can securely call the MCP server, we configured an IAP egress authorization policy (`roles/iap.egressor`) on the registered MCP server resource, granting access specifically to the Agent Runtime workload identity.
