# Chapter A - Capability Discovery and Acquisition

In an agentic ecosystem, software capabilities are often packaged as agents, MCP servers, tools and skills. A capability registry indexes these capabilities so that a client can dynamically discover and consume them. 

## A.1 Capability Registries

This section introduce different types of registries exist in an agentic ecosystem - agent registry, tools registry, skills registry and MCP registry, plus a Agent Gallery that we intrdoduce as an addition. In the following discussions we explictly seprate registry types. In reality there are registries that offer unified indexes of multiple types of capabilities. For example, Gemini Enterprise Agent Platfrom defines Agent Registry as [a registry of agents, MCP servers, tools, skill, and external endpoints](https://docs.cloud.google.com/agent-registry/overview).

## A.1.1 Agent Registries

The [A2A protocol](https://a2a-protocol.org/latest/) is designed for peer-to-peer communication between an A2A client and an A2A agent. An agent is described by an [Agent Card](https://agent2agent.info/docs/concepts/agentcard/) , which describes what the agent does and how to invoke the agent. An agent registry indexes these cards and allow a client to search for and communicate with identified agent endpoints. 





## A.1.2 Agent Galleries

At the time of writing, agent gallery is a new term we introduce. Different from an agent registry, which indexes endpoints of hosted agents, an agent gallery contains agent templates that can be used to create new agent instances. 

An agent template can be hydrated into a running agent in multiple ways, including generating and launching a new local agent instance, configuring a remote agent, or discovering an agent through agent registry discovery.

In an enterprise setting, an agent gallery serves as a curated capability registry where approved and certified agents can be whitelisted. The extra agent template abstraction also allows different deployment strategies. For example, for a disconnected environment, local agents can be deployed instead of leveraging remote agents. 
