# Chapter 3 – Basic Concepts

| | |
|--------|--------|
| **Learning Objectives** | 💡 Understand agents and the fundamental relationships between trust, delegated authority, and autonomy.<br/>💡 Understand the three functional aspects of a harness: capability enablement, execution support, and behavioral governance.<br/>💡 Distinguish prompt engineering, context engineering, and loop engineering.<br/>💡 Recognize common agent collaboration patterns and their engineering implications.<br/>💡 Understand the seven-layer reference model of agentic systems and the architectural concerns associated with each layer. |
|||

<p align="center">
  <img src="./images/chapter-3.png" width="500" />
</p>

In the book title and throughout the first two chapters, we have casually used the terms "agentic" and "agents" in various places. Although we believe that general intuitions were sufficient for the first two chapters, we now need to clarify what we really mean by "agentic engineering" and "agents" in general, so that our subsequent discussions are better grounded.

Generative AI has inspired a new set of engineering practices since the early 2020s. Many new concepts have emerged rapidly (and some have faded away just as quickly), without broad consensus on their precise definitions. We will present our definitions of these concepts in this section. Rather than aiming for scientific precision, we focus on common sense and intuitions that we believe will hold as the technology evolves. Hence, we deliberately avoid unnecessary specificity and aim to define just enough to establish a coherent conceptual foundation upon which we can build our reasoning throughout this book.

## 3.1 Agents

In the context of this book, an **agent** is a software entity that can fulfill intents on behalf of another entity. The entity on whose behalf an agent acts, which may be a human, an organization, a software system, or another agent, is referred to as the **principal**.

There are three important implications in this definition.

First, there is a **trust relationship** between the principal and the agent. The principal entrusts the agent with the fulfillment of certain intents, with the expectation that the agent will act in accordance with the principal's goals and associated constraints. Such trust does not necessarily imply unconditional confidence in the agent. Instead, it may need to be established and maintained through appropriate engineering and governance mechanisms.

Second, there is a **delegation of authority** from the principal to the agent. To fulfill an intent on behalf of a principal, an agent may need access to resources, permission to perform certain actions, or the ability to make decisions. However, the delegation of an intent does not imply unrestricted delegation of authority. As discussed in Chapter 2, the authority granted to an agent should be scoped to the intent it is authorized to fulfill and governed by independently established policies.

Third, an agent operates with a certain degree of **autonomy**. Rather than requiring the principal to explicitly direct every individual activity, an agent can determine and carry out at least some of the activities necessary to fulfill an intent. The degree of autonomy may vary significantly among agents and across different intents. Autonomy, however, does not imply independence from governance or accountability.

Note that this definition does not require an agent to be powered by generative AI. An agent may fulfill intents through predefined rules, deterministic algorithms, learned decision models, generative AI, or a combination of these approaches. Generative AI significantly expands the range and complexity of intents that agents can potentially fulfill, particularly through its capabilities in intent understanding, reasoning, and dynamic planning.

From a security perspective, these three aspects — trust, delegated authority, and autonomy — are closely intertwined. The more autonomy we grant an agent, the more carefully we need to establish the boundaries of its authority and the mechanisms through which our trust in the agent can be justified.

## 3.2 Harness

The term *harness* has been used in various contexts in the agentic world. Sometimes it refers to the software mechanisms surrounding a large language model, while in other contexts it refers to the supporting infrastructure surrounding an intelligent agent. Rather than restricting the definition to a particular architectural boundary, we can understand a harness from three complementary perspectives:

* **Capability enablement.** A harness augments the capabilities of an intelligent entity. For example, equipping a large language model with a weather lookup tool allows it to retrieve accurate and up-to-date weather information rather than relying solely on the knowledge encoded within the model. Other enabling mechanisms may include tools, skills, external memory, knowledge retrieval, and access to external services.

* **Execution support.** A harness provides the operational mechanisms through which intelligence is put into practice. These may include model invocation, context management, execution loops, tool invocation, state persistence, failure recovery, and coordination with humans and other agents. Such mechanisms allow intelligent entities to participate in complex, potentially long-running fulfillment processes.

* **Behavioral governance.** A harness provides mechanisms to establish, monitor, and enforce the boundaries within which intelligent entities operate. These may include identity management, access control, policy enforcement, guardrails, approval gates, resource budgets, execution validation, and auditing. Such mechanisms allow us to exercise control over intelligent entities without necessarily compromising their underlying reasoning capabilities.

In the context of this book, we define a **harness** as the supporting software mechanisms through which the capabilities of an intelligent entity are enabled, its execution is managed, and its behavior is governed.

Depending on the architectural abstraction under consideration, a harness may operate at different levels. A model-level harness may augment a machine learning model with contextual information, manage its invocation, and validate its inputs and outputs. An agent-level harness may provide broader mechanisms for managing intent fulfillment, coordinating activities, governing resource access, and enforcing operational policies. The two are not mutually exclusive. An agent-level harness may incorporate or leverage one or more model-level harnesses.

Furthermore, a harness does not necessarily need to be implemented as a single software component, nor does it need to be dedicated to a particular intelligent entity. Some harness mechanisms may be embedded within an agent's implementation, while others may be provided by shared infrastructure, such as AI gateways, identity providers, policy engines, and execution environments. The boundary of a harness is therefore primarily a logical boundary rather than a physical deployment boundary.

Another commonly used term in the agentic world is **guardrails**. Guardrails are mechanisms intended to guide, restrict, or validate the behavior of intelligent entities. They can be applied at different points of an intent fulfillment process, such as when an intent is initially received, when a model is invoked, when an agent proposes an action, when a tool is invoked, or when a fulfillment outcome is produced.

Guardrails are part of the behavioral governance aspect of a harness, but they do not constitute the entirety of a harness. Moreover, guardrails may offer different levels of assurance. Some merely influence behavior through instructions or probabilistic assessments, while others enforce explicit restrictions through independently implemented mechanisms. From a security perspective, critical behavioral boundaries should not depend solely on the intelligence being governed.

The following diagram illustrates the three functional aspects of a harness and their relationships with intelligent entities.

```mermaid
%%{init: {"flowchart": {"rankSpacing": 5, "nodeSpacing": 5, "padding": 8}}}%%
flowchart TB
    subgraph H["Harness"]
        direction TB

        CE["<div style='width:340px'><b>Capability Enablement</b><br/>Tools · Skills · Knowledge · Memory</div>"]

        ES["<div style='width:340px'><b>Execution Support</b><br/>Context Management · Execution Management<br/><b>Intelligent Core (Model or Agent)</b></div>"]

        BG["<div style='width:340px'><b>Behavioral Governance</b><br/>Identity · Policies · Guardrails · Approval Gates</div>"]

        CE ~~~ ES ~~~ BG
    end

    H --- R["<div style='width:340px'>External Resources and Systems</div>"]

    style H fill:none,stroke:#999
    style CE fill:#eaf2fa,stroke:#7096bd,color:#234
    style ES fill:#f4f4f4,stroke:#999,color:#234
    style BG fill:#eaf5ef,stroke:#70a88c,color:#234
    style R fill:#faf8f2,stroke:#b8ab89,color:#234
```
Ultimately, a harness serves two seemingly opposing objectives: expanding the effective capabilities of intelligence while maintaining appropriate control over how those capabilities are exercised. The combination of capability enablement, execution support, and behavioral governance allows us to transform intelligence into an operational and governable software capability.

## 3.3 Prompt Engineering, Context Engineering, and Loop Engineering

As generative AI technologies evolve, we are continuously refining our understanding of how to effectively leverage intelligence in software systems. Since the early days of generative AI, the focus of engineering has gradually expanded from prompt engineering to context engineering and, more recently, to loop engineering. This evolution reflects a growing realization that the effectiveness of an intelligent system depends not only on the capabilities of its underlying models but also on how intelligence is applied within the system.

**Prompt engineering** focuses on the construction of effective instructions to generative AI models. By carefully crafting prompts, we can communicate goals, establish constraints, specify expected output formats, provide examples, and influence the reasoning and behavior of a model. In a sense, prompt engineering is an attempt to bridge the gap between human intentions and the model's interpretation of those intentions. However, as we discussed in Chapter 1, natural language is inherently ambiguous, and generative AI models do not necessarily follow instructions precisely. Although well-crafted prompts can significantly improve the effectiveness and predictability of model behavior, prompts alone are insufficient for establishing reliable behavioral boundaries.

**Context engineering** expands the scope of engineering from the instructions given to a model to the entirety of the information made available to the model at the time of inference. Such information may include system instructions, user inputs, conversation histories, retrieved knowledge, tool descriptions, intermediate fulfillment states, environmental observations, and feedback from previous activities. Context engineering is not simply about providing more information to a model. It is about determining what information is relevant, when it should be introduced, how it should be represented, and how it should be maintained throughout a fulfillment process. Given the limitations of model context windows and the potential for irrelevant or conflicting information to negatively influence reasoning, effective context management is an important engineering concern.

From a security perspective, context engineering also introduces additional challenges. Information retrieved from external sources or generated through tool invocations may contain untrusted instructions. Sensitive information may inadvertently be introduced into a model's context. Furthermore, information from different principals or intent fulfillment processes may become unintentionally mixed. Hence, context engineering needs to address not only information relevance and quality but also information provenance, trust boundaries, isolation, and confidentiality.

**Loop engineering** further expands the scope of engineering from individual model invocations to the continuous and iterative application of intelligence in a fulfillment process. Rather than expecting a model to produce a satisfactory outcome through a single invocation, we establish execution loops through which an intelligent agent can reason, act, observe the consequences of its actions, and progressively refine its understanding and fulfillment strategies. Loop engineering encompasses concerns such as how an execution loop is structured, how intermediate outcomes are evaluated, how feedback is incorporated, when additional reasoning is required, when human intervention is necessary, and under what conditions the loop should terminate. It also introduces opportunities to combine different forms of intelligence and deterministic execution within the same fulfillment process. For example, in an agentic software engineering system, an intelligent agent may generate an implementation, invoke a deterministic test harness to evaluate the implementation, analyze the test results, and make further modifications. Rather than relying entirely on the model's own assessment of the quality of its implementation, we establish a feedback loop in which independently obtained evidence guides subsequent reasoning and execution.

From a governance perspective, loop engineering allows us to introduce behavioral controls throughout the fulfillment process. Instead of relying solely on instructions given to a model at the beginning of a process, we can evaluate proposed actions, enforce authorization policies, validate intermediate outcomes, manage resource consumption, and intervene when necessary.

These three engineering practices are complementary. Prompt engineering influences how a model interprets its task. Context engineering influences the information upon which its reasoning is based. Loop engineering determines how intelligence, execution, feedback, and governance are brought together throughout a fulfillment process.

```mermaid
%%{init: {"theme":"base","flowchart":{"rankSpacing":18,"nodeSpacing":15,"padding":8,"curve":"basis"},"themeVariables":{"fontSize":"13px","lineColor":"#94a3b8"}}}%%
flowchart TB
    I([Intent])

    subgraph LE["Loop Engineering"]
        direction TB

        subgraph CE["Context Engineering"]
            direction TB
            subgraph PE["Prompt Engineering"]
                P["Instructions · Goals · Constraints"]
            end
            C["Knowledge · Memory · State"]
        end

        subgraph EX[" "]
            direction LR
            M[Inference] --> A[Execution] --> V[Validation]
        end

        CE --> M
        V -->|Feedback| CE
    end

    I --> LE
    LE --> O([Outcome])

    style LE fill:#faf9f6,stroke:#c4b89e,color:#534b3c
    style CE fill:#eef5f0,stroke:#8eb29c,color:#365847
    style PE fill:#edf3fa,stroke:#8ca9c8,color:#344e68
    style EX fill:none,stroke:none
    classDef step fill:#ffffff,stroke:#b0bac5,color:#334155
    classDef terminal fill:#e2e8f0,stroke:#94a3b8,color:#334155
    class P,C,M,A,V step
    class I,O terminal
```

However, the evolution of these engineering practices raises an interesting question: as generative AI models become increasingly capable, how much of the fulfillment process should be explicitly engineered, and how much should be left to the intelligence of the models themselves? 

In December 2026, researchers from Microsoft Research and several collaborating universities introduced [Freehand](https://github.com/microsoft/FreeHand), an experimental agent harness described in the paper [Freehand: The Bitter Lesson Comes to Agent Harnesses](https://arxiv.org/abs/2612.02442). In contrast to many contemporary agent harnesses that incorporate elaborate instructions, specialized tools, predefined execution strategies, and automatic context management mechanisms, Freehand adopts a deliberately minimalist approach. It provides a model with a short runtime description, a single general-purpose Bash tool, visibility into resource consumption, and the ability to manage its own context. The researchers reported that while predefined fulfillment strategies can help less capable models, such strategies may unnecessarily constrain more capable frontier models. In their experiments, the minimalist harness achieved better task performance and resource efficiency than several established harnesses when paired with sufficiently capable models.

These findings introduce an interesting perspective on the future of agentic engineering. As intelligence evolves, some of the engineering mechanisms we introduce to compensate for the limitations of today's models may become unnecessary or even counterproductive. We may increasingly move away from prescribing how intelligent agents should fulfill intents toward establishing environments in which they can discover effective fulfillment strategies themselves.

However, from a security and governance perspective, reducing the constraints on how an agent reasons does not necessarily imply reducing the constraints on what an agent is authorized to do. There is a fundamental distinction between engineering mechanisms that compensate for insufficient intelligence and those that establish independently enforceable operational boundaries. While advances in AI may gradually reduce the need for the former, they do not eliminate the need for the latter. The challenge of agentic engineering, therefore, is not necessarily to design increasingly elaborate harnesses, but to establish an appropriate balance between leveraging the evolving capabilities of intelligence and maintaining reliable governance over its application.

## 3.4 Teams of Agents

A group of collaborating agents is often referred to as a *crew*, a *squad*, a *swarm*, a *fleet*, or by similar terms. Regardless of the terminology, these groups of agents aim to fulfill complex user intents through collaboration. Within a team, different agents may assume specialized roles, exercise different authorities, leverage different forms of intelligence, and employ different fulfillment strategies. Although human organizational structures provide useful analogies for designing teams of agents, we do not necessarily need to reproduce such structures in agentic systems. Instead, we should reason about how different collaboration patterns can improve the effectiveness, efficiency, reliability, and security of intent fulfillment.

Some commonly used agent collaboration patterns include:

* **Creator–Critic.** A creator produces an artifact or proposes a solution, while a critic independently reviews it. As we have discussed, an intelligent agent may occasionally make mistakes, hallucinate facts, or deviate from given instructions. If the errors made by two agents are statistically independent, the probability of both agents making the same mistake is lower. However, agents powered by similar models and supplied with similar contextual information may exhibit correlated errors. Hence, we can potentially improve the effectiveness of this pattern by introducing diversity in models, contextual information, reasoning strategies, and evaluation mechanisms. Where possible, the critic should also leverage independently obtained evidence or deterministic validation mechanisms rather than relying solely on its own judgment.

* **Teacher–Student.** A teacher agent provides guidance, demonstrations, corrections, or evaluation feedback to a student agent. The teacher is typically equipped with more advanced reasoning capabilities or specialized knowledge, while the student may be optimized for particular tasks, lower operational costs, or more predictable behavior. Over time, the knowledge and fulfillment strategies provided by the teacher may be distilled into the student through mechanisms such as contextual learning, reusable skills, fine-tuning, or the extraction of deterministic workflows. This pattern provides a mechanism for progressively transferring intelligence from more capable but potentially expensive agents to more economical and specialized ones.

* **Parent–Children.** A parent agent decomposes a complex intent into a collection of sub-intents and delegates their fulfillment to child agents. Each child agent may further decompose its assigned intent, resulting in a hierarchical fulfillment structure. The parent agent is responsible for coordinating dependencies, resolving conflicts, and determining whether the combined outcomes satisfy the original intent. As discussed in Chapter 2, this pattern benefits from treating intents as independently managed and recursively composable entities. From a governance perspective, the authority and resource budgets delegated to child agents should remain within the authorized scope of the parent intent.

* **Orchestrator–Workers.** An orchestrator coordinates the activities of a collection of worker agents. Unlike the parent–children pattern, which primarily concerns the hierarchical decomposition of goals, this pattern focuses on the coordination of execution activities. The orchestrator may assign tasks, manage dependencies, balance workloads, handle failures, and consolidate results. The orchestration logic itself does not necessarily need to be intelligent. In many scenarios, deterministic orchestration mechanisms may provide greater reliability and predictability, while intelligence is selectively applied within individual workers.

* **Voting and Consensus.** Multiple agents independently evaluate the same problem, propose solutions, or make decisions. Their results are then aggregated through mechanisms such as majority voting, weighted voting, ranked selection, or consensus protocols. This pattern can potentially reduce the influence of individual errors and improve decision robustness. Different agents may be assigned different voting weights based on their domain expertise, historical performance, or confidence calibration. However, agreement among agents does not necessarily establish correctness, particularly when the agents share similar sources of knowledge, model architectures, or reasoning biases. It's generally slower and more expensive as well.

* **Peer Collaboration.** A group of agents collaborates without a permanently designated leader or central orchestrator. Agents may exchange knowledge, negotiate responsibilities, challenge one another's conclusions, discover complementary capabilities, and dynamically establish collaboration relationships. Such a pattern may be particularly useful in open-ended problem-solving scenarios where an effective division of responsibilities cannot be determined in advance. However, decentralized collaboration introduces additional challenges in coordination, conflict resolution, resource management, termination, and accountability.

These patterns are not mutually exclusive. A complex agentic system may employ several of them simultaneously. For example, a parent agent may decompose an intent into multiple sub-intents, each of which is fulfilled by a creator–critic pair. An orchestrator may coordinate these fulfillment processes, while a group of independent agents evaluates the combined outcome through a voting mechanism.

From a security and governance perspective, an important benefit of multi-agent collaboration is the opportunity to introduce separation of responsibilities. An agent responsible for generating a solution does not necessarily need to be authorized to approve it. An agent responsible for approving a proposed action does not necessarily need to be authorized to execute it. Similarly, an agent responsible for executing an action does not necessarily need to be authorized to modify the policies governing that action. However, simply increasing the number of agents does not necessarily make a system more trustworthy. Multiple agents may share the same biases, propagate one another's mistakes, reinforce incorrect conclusions, or collectively discover undesirable fulfillment strategies. Furthermore, introducing additional agents increases the number of communication channels, trust relationships, and authority delegation boundaries that need to be governed.

Hence, when designing teams of agents, we need to reason not only about how responsibilities are distributed but also about how authority, information, trust, and accountability are distributed. Collaboration should not become a mechanism through which agents collectively acquire authorities that none of them would have been granted individually. Ultimately, the objective of designing teams of agents is not to maximize the number of intelligent entities involved in a fulfillment process, but to establish an appropriate organizational structure through which intelligence can be effectively leveraged, independently evaluated, and reliably governed.

## 3.5 Agentic Systems

An **agentic system** is a software system that leverages agents to deliver its intended functionalities. In its simplest form, an individual agent, together with its supporting software components, constitutes an agentic system. Examples include an OpenClaw agent or a coding agent integrated into an integrated development environment (IDE). However, in this book, we are more interested in complex agentic systems in which agent capabilities are integrated into larger software systems, such as line-of-business applications, enterprise resource planning (ERP) systems, and software-as-a-service (SaaS) platforms. In such systems, intelligent agents may coexist with traditional software components, participate in established business processes, and interact with existing organizational and technological infrastructures.

When engineering such systems, we need to address concerns that go well beyond the intelligence and effectiveness of individual agents. We need to consider how agents are hosted, how they discover and collaborate with one another, how they access shared resources, how their activities are governed, and how the underlying platform supports their operations at scale. To establish a common vocabulary for reasoning about these concerns, we introduce a seven-layer reference model for describing an agentic system, or the agentic aspects of a larger software platform.

* **Model.** The model layer provides the fundamental intelligence leveraged by an agent. It may include large language models, multimodal models, decision models, specialized machine learning models, or other forms of computational intelligence. A single agent may leverage multiple models, and a single model may serve multiple agents. Model selection can be based on reasoning capabilities, domain expertise, operational costs, latency, and other considerations.

* **Agent.** The agent layer encapsulates the logic and strategies through which intents are fulfilled. An agent may leverage one or more models, invoke tools, apply domain-specific knowledge, make decisions, and collaborate with other agents. As we discussed earlier, an agent does not necessarily need to leverage generative AI or even machine learning. Deterministic agents and intelligent agents may coexist and collaborate within the same agentic system.

* **Harness.** The harness layer provides mechanisms for capability enablement, execution support, and behavioral governance. It augments the effective capabilities of agents and models while establishing appropriate operational boundaries. It may provide tools, skills, context management, execution loops, guardrails, policy enforcement, and approval gates. As discussed in Section 3.1.2, harness mechanisms may operate at different levels of abstraction and may be implemented within individual agents or provided through shared services.

* **Host.** The host layer provides the runtime environment in which agents and their associated harness components operate. It manages operational concerns such as agent activation, lifecycle management, concurrency, resource allocation, isolation, health monitoring, scaling, and failure recovery. While the harness primarily concerns how intelligence is enabled, exercised, and governed, the host concerns how agents are instantiated, maintained, and operated as executable software entities.

* **Fabric.** The fabric layer provides mechanisms through which distributed agents, hosts, and other software components discover, communicate, and collaborate with one another. It may provide agent discovery, capability discovery, message routing, event propagation, intent delegation, distributed coordination, and secure communication across system boundaries. The fabric allows individually hosted agents to participate in larger fulfillment processes without necessarily having explicit knowledge of the physical locations or implementations of other participating agents.

* **Substrate.** The substrate layer provides shared, reusable platform capabilities upon which agentic systems are constructed and operated. These may include identity services, persistent storage, intent repositories, knowledge bases, model registries, policy repositories, secret management, observability services, and value measurement mechanisms. The substrate establishes a common operational foundation that can be leveraged by multiple agents, hosts, and even multiple agentic systems. Such shared capabilities can facilitate consistent governance, interoperability, and organizational intelligence accumulation.

* **Infrastructure.** The infrastructure layer provides the underlying computational resources required to operate the system. These may include CPUs, GPUs, memory, storage, networking, operating systems, container platforms, and cloud or edge computing environments. The infrastructure layer addresses the physical and virtual resource requirements of agentic systems, including availability, scalability, performance, and resource isolation.

```mermaid
%%{init: {"flowchart": {"rankSpacing": 5, "nodeSpacing": 5, "padding": 8}}}%%
flowchart TD
    M["<div style='width:200px'>Model</div>"]
    A["<div style='width:200px'>Agent</div>"]
    H["<div style='width:200px'>Harness</div>"]
    HO["<div style='width:200px'>Host</div>"]
    F["<div style='width:200px'>Fabric</div>"]
    S["<div style='width:200px'>Substrate</div>"]
    I["<div style='width:200px'>Infrastructure</div>"]

    M ~~~ A ~~~ H ~~~ HO ~~~ F ~~~ S ~~~ I
```
These seven layers represent logical architectural concerns rather than prescribed implementation or deployment boundaries. In a relatively simple agentic system, several layers may be implemented within a single process or software component. In a large-scale enterprise platform, the responsibilities associated with a single layer may be distributed across multiple independently managed services. Furthermore, interactions among these layers do not necessarily follow a strict hierarchical structure. For example, a harness may directly leverage an identity service provided by the substrate, while an agent may communicate with another agent through the fabric.

An important objective of establishing this reference model is to facilitate separation of concerns. The intelligence leveraged by an agent should be able to evolve independently of the agent's hosting environment. Agents should be able to collaborate without requiring intimate knowledge of one another's implementations. Governance mechanisms should be able to evolve independently of the intelligence they govern. Shared platform capabilities should be reusable across heterogeneous agent implementations and execution environments. From a security and responsible AI perspective, each layer introduces its own trust relationships, security boundaries, and governance requirements. Furthermore, security and governance are not the exclusive responsibilities of the harness layer. For example, a harness may enforce intent-scoped authorization policies, a host may enforce execution isolation, a fabric may establish trusted communication channels, a substrate may protect shared intellectual assets, and the infrastructure may enforce network and resource isolation.

## 3.6 Summary

In this chapter, we have established a common vocabulary and conceptual foundation for reasoning about agentic systems. Rather than tying our definitions to particular technologies or implementations, we have focused on fundamental architectural concerns that we believe will remain relevant as intelligence and its supporting technologies evolve.

The key concepts introduced in this chapter include:

* **Agents.** Agents fulfill intents on behalf of principals. Trust, delegated authority, and autonomy are fundamental aspects of the principal–agent relationship. Agents do not necessarily need to be powered by generative AI.
* **Harnesses.** A harness provides mechanisms for capability enablement, execution support, and behavioral governance. Harness mechanisms may operate at different levels of abstraction and across different software components.
* **Prompt engineering, context engineering, and loop engineering.** These complementary engineering practices represent progressively broader scopes of engineering, from constructing effective instructions to managing information and organizing the continuous application of intelligence throughout intent fulfillment.
* **Teams of agents.** Agents can collaborate through various organizational patterns to fulfill complex intents. These patterns introduce opportunities for specialization, knowledge transfer, independent verification, and separation of responsibilities, while also introducing additional coordination and governance challenges.
* **Agentic systems.** The seven-layer reference model provides a conceptual framework for reasoning about agentic systems through seven distinct architectural concerns: model, agent, harness, host, fabric, substrate, and infrastructure. These layers represent logical concerns rather than prescribed implementation or deployment boundaries.

A recurring theme throughout this chapter is separation of concerns. By separating intelligence from the mechanisms through which it is enabled, exercised, governed, hosted, and connected, we can allow different aspects of an agentic system to evolve independently. As intelligent models become increasingly capable, some mechanisms designed to compensate for their limitations may become obsolete, while mechanisms that establish reliable operational boundaries remain necessary.

With these concepts established, we are now better equipped to reason about the security and trustworthiness of agentic systems. In the next chapter, we will examine the fundamental principles of agentic system security and responsible AI.

## Different Perspectives

*Share your perspectives here. Please refer to the [Contribution Guide](./README.md#contributions) for submission instructions.*