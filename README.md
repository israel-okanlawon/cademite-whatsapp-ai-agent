# CADEMite WhatsApp Customer Support AI Agent

An AI-powered customer support automation system for CADEMite, built with **n8n, WhatsApp Business Cloud API and OpenAI**.

> **Project Status:** Initial WhatsApp automation implemented. Knowledge base integration, reliability engineering, evaluation and production hardening are in progress.

---

## 1. Project Overview

The CADEMite WhatsApp Customer Support AI Agent is designed to automate customer interactions through WhatsApp Business.

The system uses n8n to orchestrate incoming WhatsApp messages, an OpenAI-powered AI Agent to generate responses, and WhatsApp Cloud API to deliver those responses to customers.

The primary objective is to build a reliable, intelligent and scalable customer support system that understands CADEMite's services, programmes and business operations.

The initial implementation establishes the core messaging workflow. Subsequent development will introduce a CADEMite-specific knowledge base, conversation management, security controls, error handling and evaluation mechanisms.

## 2. Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| WhatsApp Business Cloud API | Customer messaging interface |
| Meta for Developers | WhatsApp API and application configuration |
| OpenAI | Language model powering the AI Agent |
| PostgreSQL | Planned database for conversations and customer records |
| pgvector | Planned vector storage for knowledge retrieval |

*PostgreSQL and pgvector are planned components, not yet implemented.*

## 3. Current System Architecture

The initial n8n workflow consists of the following nodes:

```text
WhatsApp Trigger
       |
       v
      If
       |
     True
       |
       v
    AI Agent
       |
       v
 WhatsApp Send Message

       ^
       |
OpenAI Chat Model
(Connected to AI Agent)
```

### Workflow Screenshot

The following screenshot illustrates the current n8n workflow.

![CADEMite WhatsApp AI Agent - n8n Workflow](screenshots/n8n-workflow.png)

## 4. Implementation Progress

### 4.1 Meta Business Portfolio Setup

A Meta Business Portfolio was set up to manage the business assets required for the WhatsApp integration.

### 4.2 Meta Developer App Creation

A new application was created through Meta for Developers.

Configuration:

- Application type: Business.
- WhatsApp product: Added to the application.
- Application credentials: Configured for the n8n integration.

The App ID and App Secret were obtained from:

**Meta for Developers → My Apps → Select Application → App Settings → Basic**

These credentials were used to configure the WhatsApp OAuth account in n8n.

### 4.3 WhatsApp Business Setup

WhatsApp was configured as a product within the Meta developer application.

The setup involved:

- Connecting the WhatsApp Business Account.
- Registering the business phone number.
- Configuring the messaging environment.
- Enabling the relevant webhook subscription.

The registered phone number was displayed in the Meta developer dashboard.

### 4.4 WhatsApp Trigger Configuration

A WhatsApp Trigger node was added to the n8n workflow.

The trigger listens for incoming WhatsApp messages and initiates the automation workflow.

A WhatsApp OAuth account was configured using:

- Meta App ID.
- Meta App Secret.

The credentials are stored within n8n rather than being exposed in the workflow documentation.

### 4.5 If Node Configuration

An If node was introduced after the WhatsApp Trigger.

Its purpose is to check whether the incoming event contains a customer message before passing the information to the AI Agent.

The initial expression used was:

```javascript
{{ $json.messages[0].text.body }}
```

The `true` output is connected to the AI Agent.

This ensures that the workflow proceeds through the intended message-processing path when the expected text message is available.

**Note:** This is the initial implementation. The expression will be improved to safely handle missing message fields, non-text messages and WhatsApp status events.

### 4.6 AI Agent Configuration

An AI Agent node was added to process incoming customer messages.

The agent receives the message from the preceding workflow node and generates a response.

An OpenAI Chat Model was connected to the AI Agent's Chat Model input.

**Current implementation:**

- AI Agent configured.
- OpenAI Chat Model connected.
- Incoming messages passed to the AI Agent.
- AI-generated responses passed to the WhatsApp Send Message node.

**Outstanding work:**

- Develop the CADEMite knowledge base.
- Implement Retrieval-Augmented Generation (RAG).
- Configure conversation memory.
- Introduce response validation and safety controls.

At this stage, the agent does not yet have an authoritative CADEMite knowledge base.

### 4.7 WhatsApp Phone Number Registration

The CADEMite WhatsApp Business phone number was registered through the Meta developer application's WhatsApp configuration.

The dashboard displayed the phone number's registration status.

### 4.8 WhatsApp Send Message Configuration

A WhatsApp Cloud Send Message node was added after the AI Agent.

Its purpose is to send the AI-generated response to the originating WhatsApp customer.

The configuration involved:

1. Generating an access token through the WhatsApp setup section in Meta for Developers.
2. Configuring the appropriate WhatsApp credentials in n8n.
3. Selecting the relevant WhatsApp Business messaging account.
4. Configuring the recipient and generated message content.

The actual access token and account identifiers are intentionally excluded from this documentation.

## 5. Current Workflow Execution

The intended message-processing sequence is:

1. A customer sends a WhatsApp message to CADEMite.
2. The WhatsApp Trigger receives the incoming event.
3. The If node checks for the expected message content.
4. The AI Agent processes the message.
5. The OpenAI Chat Model generates a response.
6. The WhatsApp Send Message node sends the response to the customer.

The workflow has been used successfully during testing to receive WhatsApp messages and send AI-generated replies.

**Important:** Automatic production execution without manually initiating the workflow is still a deployment verification requirement.

## 6. Current Meta Configuration Status

Based on the implementation screenshots:

| Configuration | Observed Status |
|---|---|
| Meta Business Portfolio | Set up |
| Meta Developer Application | Created |
| Application Type | Business |
| WhatsApp Product | Configured |
| WhatsApp Business Account | Connected for setup |
| WhatsApp Phone Number | Registered |
| Webhook Subscription | Enabled in dashboard |
| Send Message Setup | Marked complete |
| Application Mode | Development |
| Business-Initiated Messaging Payment Setup | Still pending in screenshot |

The application was still displayed in Development mode when the configuration screenshot was captured.

Therefore, unrestricted production access has not yet been established.

## 7. Outstanding Development Tasks

The following components are required to move the implementation towards production readiness.

### 7.1 Production Webhook Configuration

- Activate/publish the n8n workflow.
- Verify the production webhook URL.
- Confirm the Meta application is subscribed to the correct WhatsApp Business Account.
- Test automatic message reception.
- Verify that the workflow operates without manual execution.
- Confirm that webhook events are processed reliably.

### 7.2 CADEMite Knowledge Base

Develop a structured knowledge base containing verified information about:

- CADEMite's company profile.
- Services and products.
- Technology and engineering offerings.
- Training programmes.
- YoungBuilders.
- CADEMite Analytics.
- Registration procedures.
- Programme schedules and fees.
- Payment and refund policies.
- Frequently asked questions.
- Customer support procedures.

The agent must only provide authoritative business information. It must not invent prices, programme availability, deadlines or payment confirmations.

### 7.3 Retrieval-Augmented Generation (RAG)

Implement RAG to enable the agent to retrieve relevant information from CADEMite's knowledge base before generating responses.

Proposed implementation:

1. Prepare and clean source documents.
2. Split documents into meaningful chunks.
3. Generate embeddings.
4. Store embeddings and metadata.
5. Retrieve relevant knowledge based on customer queries.
6. Supply retrieved information to the AI Agent.
7. Evaluate retrieval accuracy and response grounding.

### 7.4 Conversation Memory

Introduce conversation management to enable the agent to:

- Maintain relevant conversation history.
- Understand follow-up questions.
- Identify returning customers.
- Maintain separate customer conversations.
- Preserve appropriate conversational context.

### 7.5 Reliability and Security

Implement:

- Webhook event deduplication.
- Error handling.
- Controlled retries.
- API timeout management.
- Fallback responses.
- Human escalation.
- Prompt injection protection.
- Customer data protection.
- Audit logging.

### 7.6 Evaluation and Monitoring

Create a test dataset to evaluate the agent's performance.

Evaluation areas should include:

- General customer enquiries.
- Programme and service enquiries.
- Pricing and registration.
- Ambiguous questions.
- Unknown information.
- Prompt injection.
- Privacy and security.
- Human escalation.
- Duplicate messages.
- API and model failures.

Monitor response accuracy, retrieval quality, latency, token consumption, operating cost and execution failures.

## 8. Proposed Future Architecture

The long-term system will adopt a modular architecture.

```text
              CUSTOMER
                  |
                  v
         WHATSAPP CLOUD API
                  |
                  v
          WHATSAPP WEBHOOK
                  |
                  v
        MESSAGE VALIDATION
                  |
                  v
       CONVERSATION MANAGEMENT
                  |
                  v
         INTENT CLASSIFICATION
                  |
                  v
           AI INTELLIGENCE
                  |
          +-------+-------+
          |               |
          v               v
    KNOWLEDGE BASE    CONVERSATION
       (RAG)            MEMORY
          |               |
          +-------+-------+
                  |
                  v
         RESPONSE VALIDATION
                  |
                  v
         EXECUTION / ROUTING
                  |
          +-------+-------+
          |               |
          v               v
    WHATSAPP REPLY   HUMAN SUPPORT
                  |
                  v
          MONITORING
          & EVALUATION
```

The proposed architecture separates communication, orchestration, knowledge retrieval, AI generation, validation, execution and monitoring.

## 9. Security Considerations

Sensitive configuration details must never be committed to a public GitHub repository.

The following information must remain private:

- Meta App Secret.
- Meta App ID where public disclosure is unnecessary.
- WhatsApp access tokens.
- WhatsApp Business Account identifiers where unnecessary.
- WhatsApp Phone Number IDs where unnecessary.
- OpenAI API keys.
- n8n credentials.
- Customer personal information.
- Private customer conversations.

Integration credentials should be managed through n8n's credential management system or an appropriate secrets manager.

Suggested `.gitignore` configuration:

```gitignore
.env
.env.*
!.env.example

credentials.json
secrets/
*.pem
*.key

.n8n/
node_modules/
__pycache__/
*.pyc

customer_data/
conversation_logs/
```

Never upload screenshots containing access tokens, private credentials or customer information.

## 10. Proposed Project Structure

```text
cademite-whatsapp-ai-agent/
│
├── README.md
│
├── docs/
│   ├── system-architecture.md
│   ├── workflow-design.md
│   ├── knowledge-base-design.md
│   ├── security-and-privacy.md
│   ├── failure-mode-analysis.md
│   └── deployment-guide.md
│
├── screenshots/
│   ├── n8n-workflow.png
│   └── meta-configuration.png
│
├── knowledge_base/
│   ├── company/
│   ├── services/
│   ├── programmes/
│   ├── policies/
│   └── faqs/
│
├── evaluations/
│   ├── datasets/
│   └── results/
│
└── .gitignore
```

This is the proposed structure for subsequent development.

## 11. Project Objectives

The final system is intended to:

1. Automatically receive and respond to customer WhatsApp messages.
2. Understand CADEMite's services, programmes and business operations.
3. Provide accurate responses grounded in approved business information.
4. Maintain appropriate customer conversation context.
5. Handle ambiguous questions and unknown information responsibly.
6. Protect customer and business information.
7. Escalate requests that require human intervention.
8. Recover safely from common infrastructure and AI failures.
9. Provide measurable evidence of reliability, response quality and operating cost.
10. Support future expansion into additional customer communication channels.

## 12. Conclusion

The initial implementation establishes the foundation for CADEMite's WhatsApp-based AI customer support system.

The WhatsApp Trigger, If node, AI Agent, OpenAI Chat Model and WhatsApp Send Message node have been configured and used for testing.

The next development phase focuses on production webhook reliability, CADEMite knowledge integration, conversation management, security, error handling and systematic evaluation.

The ultimate objective is to transform the initial automation into a reliable, maintainable and scalable AI-powered customer support platform.

---

**Project:** CADEMite WhatsApp Customer Support AI Agent  
**Orchestration:** n8n  
**Messaging:** WhatsApp Business Cloud API  
**Language Model:** OpenAI  
**Current Stage:** Initial automation implemented  
**Last Updated:** 9 December 2026