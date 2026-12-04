# Zero-Trust AI Agents Lab

This repository documents the steps, architecture, and concepts for deploying and securing AI Agents using a Zero-Trust architecture on Google Cloud.

## Documentation

- [Process and Theory](PROCESS_AND_THEORY.md): Detailed discussion of Zero-Trust concepts, IAP edge blocking, Agent Identity, and MCP Server integrations.
- [Architecture](ARCHITECTURE.md): High-level overview of the deployed infrastructure and security boundaries.

## Step-by-Step Lab Guide

The following steps outline the commands and configurations applied during the lab session.

### 1. Initial Infrastructure Deployment (Terraform)

First, we applied the foundational Terraform configuration with IAP enforcement set to `DRY_RUN` (disabled) to allow initial testing.

```bash
cd ~/terraform
terraform apply -auto-approve -lock-timeout=600s \
  -var=project_id=${PROJECT_ID} \
  -var=project_number=${PROJECT_NUMBER} \
  -var=region=${REGION} \
  -var=organization_id=${ORGANIZATION_ID} \
  -var=enable_iap_enforcement=false \
  -var=agent_gateway_name=gateway-egress \
  -var=artifact_registry_repo=agent-repo \
  -var=vpc_network_name=governed-agent-vpc \
  -var=subnet_name=agent-private-subnet \
  -var=network_attachment_name=gateway-egress-na \
  -var=enable_model_armor=false \
  -var=model_armor_request_template_id=agw-request-template \
  -var=model_armor_response_template_id=agw-response-template \
  -var=model_armor_inspect_template_id=agw-ssn-inspect-template \
  -var=model_armor_deidentify_template_id=agw-ssn-redaction-template \
  -var=enable_vertex_ai_integration=true \
  -var=vertex_ai_inspect_only=false
```

### 2. Registering MCP Servers and Agents

We registered the Cloud Run tool as an MCP Server and the agent in the Agent Registry.

**Note:** The tool service was recreated to ensure the `mcp-server-spec-type` was correctly set to `tool-spec`.

```bash
# Registering the Tool
agents-cli service create agents-everywhere-sample-tool \
  --project=${PROJECT_ID} \
  --region=${REGION} \
  --mcp-server-spec-type=tool-spec \
  --mcp-server-uri="https://agents-everywhere-sample-tool-${PROJECT_NUMBER}.${REGION}.run.app" \
  --tools="get_capital,get_hostname,get_sanitized_record"

# Registering the Agent
agents-cli service create hello-world-agent \
  --project=${PROJECT_ID} \
  --region=${REGION} \
  --mcp-server-spec-type=no-spec \
  --mcp-server-uri="https://hello-world-agent-${PROJECT_NUMBER}.${REGION}.run.app"
```

### 3. Deploying the Agent

We deployed the `hello-world-agent` using the Reasoning Engine, enabling Agent Identity.

```bash
agents-cli deploy \
  --project=${PROJECT_ID} \
  --region=${REGION} \
  --agent-name=hello-world-agent \
  --agent-identity
```

### 4. Configuring IAM and Access Policies

We granted the necessary roles to the compute service account and the Agent Runtime workload identity.

**Granting Cloud Run Invoker Role:**
```bash
# To the compute service account
gcloud run services add-iam-policy-binding agents-everywhere-sample-tool \
  --member="serviceAccount:${PROJECT_NUMBER}-compute@developer.gserviceaccount.com" \
  --role="roles/run.invoker" \
  --region=${REGION} \
  --project=${PROJECT_ID}

# To the Agent Runtime workload identity
gcloud run services add-iam-policy-binding agents-everywhere-sample-tool \
  --member="principal://agents.global.org-${ORGANIZATION_ID}.system.id.goog/resources/aiplatform/projects/${PROJECT_NUMBER}/locations/${REGION}/reasoningEngines/${INSTANCE_ID}" \
  --role="roles/run.invoker" \
  --region=${REGION} \
  --project=${PROJECT_ID}
```

**Allowing Token Impersonation Fallback:**
```bash
gcloud iam service-accounts add-iam-policy-binding ${PROJECT_NUMBER}-compute@developer.gserviceaccount.com \
  --member="principal://agents.global.org-${ORGANIZATION_ID}.system.id.goog/resources/aiplatform/projects/${PROJECT_NUMBER}/locations/${REGION}/reasoningEngines/${INSTANCE_ID}" \
  --role="roles/iam.serviceAccountTokenCreator" \
  --project=${PROJECT_ID}
```

### 5. Configuring IAP Egress Authorization

We retrieved the MCP Server UUID and applied the IAP egress policy.

```bash
# Retrieve MCP Server UUID
export MCP_SERVER_UUID=$(curl -s "https://agentregistry.googleapis.com/v1alpha/projects/${PROJECT_ID}/locations/${REGION}/services/agents-everywhere-sample-tool" \
  -H "Authorization: Bearer $(gcloud auth application-default print-access-token)" \
  -H "X-Goog-User-Project: ${PROJECT_ID}" | grep -o '"registryResource": "[^"]*' | cut -d'/' -f6)

# Apply IAP Egress Policy via REST API
curl -s -X POST "https://iap.googleapis.com/v1/projects/${PROJECT_NUMBER}/locations/${REGION}/iap_web/agentRegistry/mcpServers/${MCP_SERVER_UUID}:setIamPolicy" \
  -H "Authorization: Bearer $(gcloud auth application-default print-access-token)" \
  -H "Content-Type: application/json" \
  -d "{
    \"policy\": {
      \"bindings\": [
        {
          \"role\": \"roles/iap.egressor\",
          \"members\": [
            \"principal://agents.global.org-${ORGANIZATION_ID}.system.id.goog/resources/aiplatform/projects/${PROJECT_NUMBER}/locations/${REGION}/reasoningEngines/${INSTANCE_ID}\"
          ]
        }
      ]
    }
  }"
```

### 6. Enabling Active Edge Blocking (Terraform)

Finally, we re-applied the Terraform configuration, targeting the gateway module and setting `enable_iap_enforcement=true` to switch from `DRY_RUN` to active enforcement.

```bash
cd ~/terraform
terraform apply -auto-approve -lock-timeout=600s \
  -var=project_id=${PROJECT_ID} \
  -var=project_number=${PROJECT_NUMBER} \
  -var=region=${REGION} \
  -var=organization_id=${ORGANIZATION_ID} \
  -var=enable_iap_enforcement=true \
  -var=agent_gateway_name=gateway-egress \
  -var=artifact_registry_repo=agent-repo \
  -var=vpc_network_name=governed-agent-vpc \
  -var=subnet_name=agent-private-subnet \
  -var=network_attachment_name=gateway-egress-na \
  -var=enable_model_armor=false \
  -var=model_armor_request_template_id=agw-request-template \
  -var=model_armor_response_template_id=agw-response-template \
  -var=model_armor_inspect_template_id=agw-ssn-inspect-template \
  -var=model_armor_deidentify_template_id=agw-ssn-redaction-template \
  -var=enable_vertex_ai_integration=true \
  -var=vertex_ai_inspect_only=false \
  -target=module.gateway
```
