---
title: Governed agents
description: What governed agents are and what it takes to run them.
---

An **agent** is software that lets a model solve tasks: the model makes the decisions, and the agent carries them out with **tools**, actions on other systems. For each decision, the agent sends the model the **context**, everything it has for the task so far, and the model responds with an action to take or the final answer.

**Governed agents** use only what the organization has approved and reach models and other systems only by routes that it controls, so they replace **shadow AI**, the use of AI that the organization has not approved and cannot see. They rely on three capabilities: an **agent hub** that offers approved agents to people and business processes, an **AI gateway** that controls requests to models, and an **MCP gateway** that controls actions on other systems. The organization publishes through all three by purpose, such as hiring or analytics. Teams ask for what their work needs, and the organization decides which vendors and systems stand behind it.

![Governed agents: the agent hub offers agents, which reach models only through the AI gateway and other systems only through the MCP gateway.](../../assets/diagrams/governed-agents.svg)

:::tip[Takeaways]

- **Publish capabilities.** People know their work, but rarely see what an agent uses to do it, so the organization has to publish agents, models, and tools by purpose and review each one before it is used.
- **Control access.** Limits hold only where agents cannot avoid them, so every route to models and other systems has to pass through the gateways.

:::

## Agent hubs

An **agent hub** is the one place that offers the organization's approved agents to people and business processes. Each agent comes ready to use, already set up to reach models and other systems through the gateways, so nobody has to choose a model, connect a system, or hold a key.

1. **Agents.** The hub keeps each agent as a **definition**: instructions for its work, the model it uses, and the tools it may call. The gateways provide the model and the tools under names that say what they are for, so the definition does not depend on a vendor or a system. A **skill** adds instructions for a process, with documents and scripts where needed, and many agents can share it. Teams can draft agents of their own, but only from the models and tools that the gateways provide, because the hub does not let them add others.
2. **Approval.** New wording, another skill, or other tools can change how an agent behaves, so each version is tried on real tasks before platform engineers publish it. The check also covers where its skills come from and what instructions and scripts they carry. Approval covers one version, which is **pinned**, fixed until the next one is approved, so teams propose changes as drafts and only platform engineers can change what is published. They can also withdraw an agent or return it to an earlier version.
3. **Entitlements.** An **entitlement** decides who may use an agent, usually by the groups that people belong to in the organization's identity system, so a payroll agent is offered only to the payroll team. People choose from a catalog of the agents offered to them, and business processes call theirs through an API. Either way, the hub tells the gateways who is asking, so access, limits, and costs apply to that person or process, not to the hub as a whole.

The hub also runs its agents, so it provides most of their **harness**: everything around the model that decides what an agent can do. The same model can behave differently in another harness, so each version is tried in the hub, with the settings that people will get.

A reference product is [LibreChat](https://www.librechat.ai/), which covers agents and entitlements and keeps earlier versions, while approval is the organization's own process.

## AI gateways

An **AI gateway** is the one way from the organization's agents to models, including those that the organization runs. It is an egress gateway: it controls requests on their way out, so it decides who may use which model, where each request goes, and how much each caller may use.

1. **Access.** The gateway identifies each caller, such as a person, a team, or an agent, through the organization's identity system or by a **virtual key**, a key that works only on the gateway. The keys to the model platforms stay inside the gateway, so access can be granted, limited, or revoked for one caller without affecting the others. For each caller, the gateway allows only approved models and sets **rate limits**, caps on requests or tokens per minute.
2. **Routing.** Agents ask for a **virtual model**, a name for a purpose, such as chat or analytics, and the gateway decides which model on which platform serves it, so either can change without changing the agents. Another model can still change how they behave, so the agents that use the name are tried with it first. Rules send certain requests to certain models, such as those with sensitive data to a model that the organization runs. That keeps the data inside the organization only if the organization runs the gateway too. A **fallback** sends the request elsewhere when the first choice fails or reaches its limits. An outage can quietly move data where it must not go, so each fallback has to meet the same rules for data as the first choice.
3. **Metering.** The gateway counts input and output tokens per caller and model and prices them at each platform's rates, so costs can be compared across models and split between teams. **Budgets**, caps on tokens or spending per period, use these counts to stop a caller once it reaches its limit.

**Screening** controls what requests and responses carry: the gateway checks them against a policy, such as rules on personal data, credentials, or harmful content, and blocks or masks what breaks it. The check is done by fixed rules, a small specialized model, or the organization's existing **data loss prevention (DLP)**, a service that looks for sensitive data. The gateway's logs can hold the same data, so they need masking, access rules, and retention limits.

A reference product is [LiteLLM](https://www.litellm.ai/), which covers access, routing, and metering, and works with separate services for screening.

## MCP gateways

An **MCP gateway** is one entry point to all **MCP servers**, which give agents the tools to work with other systems. What an agent can do in other systems depends on the tools that it can call and the access behind them, so the gateway controls which servers and tools it reaches, whose identity it acts under, and which credentials it needs.

1. **Servers.** An MCP server usually covers one system and offers more tools than a task needs, while the task often spans several systems. So the gateway combines approved tools from several servers into a **virtual MCP server** for one purpose, such as hiring, with tools to read applications, book interviews, and email candidates. Agents connect to it instead of to each server, so a server behind it is added or replaced in one place. The virtual server is approved as a whole, because tools that are safe apart can be risky together, such as one that reads what outsiders send and one that sends email. The gateway shows each agent only the virtual servers approved for it and refuses any **tool call**, the agent's use of a tool, to the rest.
2. **Identities.** An agent inside a business process acts under a **service account**, an identity of its own. An assistant that people use acts **on behalf of a user**, so it reaches only what that user may, and records name both. The gateway does this by **token exchange**: it swaps proof of the user's identity for short-lived access to one system. On one shared service account, every user would get what that account can see. Either way, the agent can do only what its identity may, so narrow permissions keep it to its task.
3. **Credentials.** Agents need credentials, such as keys and tokens, to access other systems. Kept with the agent, they could leak through it, so a **credential vault** keeps them, and the gateway adds them to calls on the way out. Each credential is narrow and short-lived, usually through **OAuth**, a standard for access that can be limited and revoked, and the vault automatically renews it. A system that offers only permanent keys with full access needs the gateway's rules to narrow it.

**Guardrails** check what tools bring in and send out, because the same tools that do the work can let instructions in and data out. They screen tool calls for confidential data and tool results for **prompt injection**, instructions in content from outsiders, such as a customer's email, that the model may follow. Web search needs both checks, because its queries go to a search provider and the pages it returns can come from anyone. The gateway blocks or masks what they find before it reaches the other system or the model.

A reference product is [agentgateway](https://agentgateway.dev/), which covers servers and identities, and works with separate services for guardrails and credentials.
