#  Chapter 1 - Software Engineering in the Era of AI

| | |
|--------|--------|
| **Learning Objectives** | 💡 Understand the paradigm shift from activity-oriented to goal-oriented software engineering.<br/>💡 Understand the evolving roles of software engineers and the continuing importance of engineering rigor.<br/>💡 Recognize the importance of accumulating and preserving intellectual assets in the era of AI.<br/>💡 Identify the fundamental engineering challenges introduced by generative AI.<br/>💡 Understand transparency and responsible AI as integral engineering concerns. |
|||

<p align="center">
  <img src="./images/chapter-1.png" width="500" />
</p>

Is software engineering dead?

Most software engineering methodologies, practices, and systems aim to enable **human developers** to effectively design, implement, maintain, and operate software systems. If software systems are designed, implemented, maintained, and operated by **intelligent agents**, then what's the point of software engineering? It might be okay if a system is not clearly designed. And it might be okay if the code becomes difficult for humans to understand. After all, if intelligent agents take over all engineering activities, from initial creation to subsequent updates and continuous operation, all we need to care about is the outcome, isn't it? Some also argue that specialized software is no longer needed. A natural language chat interface is all an end user ever needs, and everything else can be handled by intelligent agents.

Coding, as a human creative activity, is indeed becoming obsolete in many contexts. However, this should not be mistaken for the decline of software engineering. On the contrary, we are entering an era of unprecedented opportunities to create and operate software systems with much richer capabilities. At the same time, the emergence of AI raises our expectations of what software systems can and should deliver. Together, these two forces are driving us toward an even more exciting era of software engineering. To embrace these new opportunities and meet these elevated expectations, we need to rethink certain aspects of software engineering, sometimes at a foundational level, and evolve our engineering principles, methodologies, and practices for the new era of AI.

Before we move forward, we need to acknowledge that much of what we cover here is relatively new. Although we try to ground our arguments in real-world experiences and research as much as possible, we cannot claim that everything covered in this book has been rigorously validated. Some of the text is also based on intuitions accumulated through past experiences, which may or may not be applicable to the new environment. 

>**NOTE:** This book is not intended to serve as an introduction to software engineering principles. We assume that readers are already familiar with established software engineering concepts, methodologies, and practices. Our focus is on how these principles and practices can be adapted, extended, and, where necessary, fundamentally rethought for the new era of AI.

## 1.1 From Activities to Goals

In the early 2020s, human beings gained access to a new breed of **proactive tools**. Traditional tools are predominantly **reactive** — to build a cabin, a human user needs to use a ruler to measure, a saw to cut wood, a hammer to nail things together, and a brush to paint it. None of these tools understands the user's ultimate intent of building a cabin. This remains largely true even in much more sophisticated software systems. Rather than directly conveying her intent to a system, a user often has to decompose that intent into a series of system activities, such as API calls and button clicks, and orchestrate those activities to achieve the desired outcome.

Generative AI has changed that. Nowadays, not only can a user convey very complex intents directly to a system in natural language, but an autonomous system can also operate proactively under general guidance (such as "organize my emails"). The system itself can decide which tools to call and in what order to fulfill the user's original intent. This introduces the first major shift: as human users, we focus more on **what** instead of **how**. This paradigm shift applies to both software usage and software creation. Effectively conveying our intents to a system has therefore become an initial focal point of human–AI interaction, manifesting in recent years in the form of **prompt engineering** (we'll come back to this later).

A practical challenge, though, is that we are not particularly good at articulating our intents. As a matter of fact, many existing software engineering practices center around how we can effectively capture user intents, communicate them across teams, and translate them into software products. The traditional waterfall approach attempts to do this in a lockstep fashion, where each stage is clearly specified and completed before the next begins. The more recent agile movement emphasizes an iterative approach, where user intents are gradually clarified and realized through rapid iterations. We have observed a similar evolution in the agentic world, from **prompt engineering**, which aims to clearly articulate what an AI system is supposed to do, to **context engineering**, which equips AI systems with the knowledge and tools necessary to better understand user intents and plan their fulfillment, and further to the emerging (at the time of writing) **loop engineering**, where AI systems operate within iterative feedback loops to progressively clarify intents, refine solutions, and deliver desired outcomes.

What we are rediscovering in the agentic world is a familiar lesson from decades of software engineering: the fulfillment of user intents is often a process of discovery rather than a process of execution alone. We illustrate this intent fulfillment process as a coordinated dual loop between a human and an intelligent agent, as shown in the following diagram:

<p align="center">
  <img src="./images/dual-loop.png" width="600" />
</p>

From a software engineering perspective, this dual-loop view represents a paradigm shift from **activity-oriented engineering** to **goal-oriented engineering**. In traditional software engineering, much of our engineering effort is organized around activities that collectively lead to the realization of goals. We define, assign, coordinate, and monitor these activities, and establish methodologies and practices to ensure that they are carried out effectively. With intelligent agents capable of dynamically discovering and executing paths toward desired outcomes, we can increasingly organize our engineering efforts around the goals themselves, along with the constraints and acceptance criteria associated with them. Engineering activities are no longer necessarily prescribed upfront but can be dynamically derived from the goals they serve.

## 1.2 Shifts in Developer Roles

The following screenshot shows a Tetris game demo I created. It features three autonomous players: one based on an Large Language Model (LLM), one based on a decision model, and a deterministic agent that dynamically learns game rules from the LLM-based player. Creating such a system in its current form would have been virtually impossible before 2020 and would still have been challenging before 2023. I created the system in late 2026, and it took about 15 minutes, with many additional features not shown in the screenshot.

<p align="center">
  <img src="./images/tetris.png" width="600" />
</p>

This is a typical success story in which a single developer can achieve impressive results in a very short period of time, using an approach commonly referred to as **vibe coding**. In vibe coding, a developer focuses almost exclusively on the left loop of the dual-loop model introduced earlier while leaving the fulfillment activities to a coding agent. During the vibe coding process, the developer assumes a role closer to that of a product manager than that of a programmer, as the developer primarily specifies desired features rather than implementing them. When a developer orchestrates multiple agents to achieve her goals, she also needs additional project management skills. Effectively managing a team of intelligent agents presents a new engineering challenge that has yet to be fully addressed.  This shift in developer roles has profound implications not only for software engineering practices but also for how software engineers are trained, evaluated, and selected. Especially, we need to pay particular attention to the education of junior engineers and equip them with the right skill sets for the new AI era. We will discuss these topics further in the latter half of Part II.

Occasionally, successes in vibe coding are cited as evidence that we might need much less engineering rigor. After all, if the right loop of the dual-loop model is fully automated, humans can simply focus on the **what** instead of the **how**. With the rapid development of generative AI, coding agents are demonstrating increasing capabilities to handle complex systems while maintaining architectural coherence. We acknowledge the possibility that a fully automated right loop may be within our reach, as exemplified by StrongDM's Software Factory initiative [[1](https://factory.strongdm.ai/)]. However, this does not mean that engineering rigor can be abandoned. Rather, engineering rigor must increasingly be embedded in the mechanisms that govern, execute, and validate the automated engineering process.

Many software engineering principles exist not merely to accommodate human cognitive limitations but to address the intrinsic complexity of software systems. The delegation of engineering activities to intelligent agents does not eliminate the need to manage dependencies, contain the impact of changes, ensure correctness, or make informed engineering trade-offs. While engineering principles may be put into practice by autonomous agents, humans remain **accountable** for establishing, instilling, and reinforcing them. For example, a developer needs to understand the principle of separation of concerns so that she can effectively guide agents, evaluate their architectural decisions, and recognize when deviations from the principle are justified. In this sense, the shift from the **how** to the **what** does not diminish the importance of engineering knowledge. Rather, it changes how such knowledge is applied. Instead of directly applying engineering principles through implementation, developers increasingly apply them through intent specification, architectural guidance, engineering constraints, and the evaluation of fulfillment outcomes. 

## 1.3 Intellectual Property in the Era of AI

When you build a software system powered by generative AI, where does the "smartness" of the system reside? When you submit critical business data and delegate business decisions to generative AI models owned and managed by an AI provider, are you surrendering your proprietary knowledge in exchange for intelligence? And if your data, business transactions, and feedback are used to improve these models, how do you accumulate your own intellectual property and build a sustainable competitive edge? This is what Microsoft CEO Satya Nadella calls the **Reverse Information Paradox**[[2](https://snscratchpad.com/posts/reverse-information-paradox/)] — you effectively pay for intelligence twice: once through monetary payments for the service, and again through the proprietary knowledge you reveal to make that intelligence useful.

These are important questions to consider when designing and delivering intelligent software systems to your customers. The challenge goes beyond protecting business data. As intelligent agents participate in business activities, they generate new knowledge through their interactions, decisions, discoveries, and corrections. Who owns this accumulated knowledge? And who ultimately benefits from the continuous improvement of intelligence through these activities?

Self-hosted models may address some data privacy and ownership concerns, albeit at the cost of additional infrastructure and management overhead. **Fine-tuning**, which adapts pretrained models through further training, may help tailor language models to specific domains and application scenarios. However, these approaches do not fully address how we can extract, verify, reuse, share, or even commercialize the accumulated intelligence encoded within massive latent space of large language models. Nor do they necessarily address the portability of such intelligence when the underlying models evolve or are replaced.

Traditionally, much of the intellectual value of a software system is captured in its algorithms, business logic, domain models, architectural designs, and accumulated data. These are relatively explicit artifacts that can be inspected, maintained, transferred, and independently evolved. In the agentic era, we need to rethink what constitutes such intellectual assets and how we can deliberately capture and preserve them. For instance, validated workflows, domain-specific knowledge, decision-making criteria, evaluation datasets, and accumulated feedback may all become important carriers of intellectual value.

Ideally, an organization should become more capable as a result of its continued use of generative AI, rather than merely becoming more dependent on an AI provider. The intelligence accumulated through its business activities should become lasting assets that remain valuable even when the underlying AI models are replaced. Achieving this requires deliberate architectural decisions and engineering practices that facilitate the continuous accumulation, preservation, and reuse of domain-specific intelligence.

In [Chapters 2](./chapter-2-intents-value-and-intellectual-property.md), we will discuss these topics in greater detail, as we believe generative AI is not the destination, but an important enabler for creating new intellectual property in the era of AI. Software systems exist because they deliver value, and software engineering exists because it enables us to create, sustain, and enhance that value. As we embrace generative AI, we must also ensure that the intelligence we help create becomes an enduring source of value for ourselves and our customers.


## 1.4 Understanding the Challenges of Generative AI

Generative AI is powerful. However, it comes with its own peculiarities and behaviors that are unfamiliar to many software engineers. Whether you are designing an agentic system or using generative AI to facilitate your software engineering activities, you need to be well aware of these characteristics. A significant part of this book is devoted to understanding, taming, and harnessing these unique characteristics.

### 1.4.1 Probabilistic Behavior and Uncertainty

First of all, generative AI models, which serve as the engines of advanced intent understanding and fulfillment planning, are probabilistic in nature. Unlike traditional software components that follow explicitly programmed rules, generative AI models produce outputs based on complex relationships learned from vast amounts of data. These relationships exist in high-dimensional spaces that we humans cannot easily comprehend intuitively. Consequently, seemingly insignificant changes in input can sometimes lead to substantially different outputs, while seemingly different inputs may produce surprisingly similar outcomes. Even with identical inputs, a generative AI system may produce different outputs depending on its generation settings.

This presents a fundamental engineering challenge: how do we construct reliable software systems using components whose behaviors are not entirely predictable? Many established software engineering practices rely on deterministic behavior and reproducibility. In the agentic era, we need to revisit some of these practices and develop new ones to accommodate probabilistic behavior while maintaining confidence in the overall system.

### 1.4.2 Hallucinations, Sycophancy, and Error Propagation

Generative AI is also known to fabricate facts in some cases. When I was experimenting with generative AI in its early days, I asked a model which Chinese character had the greatest number of strokes. Not only did the AI answer the question incorrectly, but it also invented a story claiming that a character could have a different number of strokes depending on whether it was written "horizontally" or "vertically." This was a false claim, as shown in the following screenshot (in Chinese). False claims like this can be easily identified by a native Chinese speaker (but may still raise doubts). However, in other contexts, false claims could be much subtler and may easily be mistaken for facts, which can lead an entire chain of reasoning down the wrong path.

<p align="center">
  <img src="./images/hallusination.png" width="600" />
</p>

On the other hand, generative AI models have also been observed to exhibit a tendency to agree with the user, a phenomenon commonly referred to as **sycophancy**. For example, if you are 90% correct, the model may still affirm your reasoning rather than challenge the remaining 10%. If you take that affirmation as confirmation of 100% truth, subsequent reasoning may build upon an already flawed foundation. As a simplified illustration, if each successive reasoning step has an independent 90% probability of being correct, after as few as five iterations, the probability of the entire reasoning chain being correct drops to approximately 59%. In this situation, both you and the AI may become **confidently wrong**, potentially leading to seriously flawed decisions.

Such error accumulation and propagation is not limited to human–AI interactions. It can also occur within autonomous agents as they carry out extended chains of reasoning and activities, and across multiple collaborating agents as the output of one agent becomes the input of another. Furthermore, even when individual decisions appear locally reasonable, they do not necessarily lead to a globally desirable or coherent outcome.

This is why continuous checking and validation are important throughout the intent fulfillment process, rather than merely evaluating the final outcome or allowing unverified assumptions to accumulate to the point where recovery becomes difficult. Effective agentic engineering practices need to provide mechanisms for detecting, containing, and recovering from errors throughout the process of goal realization.

### 1.4.3 Ambiguity and Context Dependency

Calling a traditional API is relatively straightforward, as an API comes with an explicit contract that defines the request format. Working with generative AI is different. Natural language lacks the precision of formal interfaces. When human users express ideas, their descriptions are often ambiguous, as certain social and contextual assumptions may be taken for granted and left unstated, yet remain unknown to AI models. This creates a potential communication gap.

The following screenshot illustrates the importance of providing appropriate context (again, captured with an early version of generative AI). When asked the question "9.11 and 9.9, which is bigger?", the AI model incorrectly answered that 9.11 was bigger. One possible explanation is that the AI model interpreted the numbers as software version numbers, in which case version 9.11 would indeed be more recent than version 9.9. After I clarified that the question concerned numerical values, the model was able to answer correctly. However, had I remained unaware of the missing context and accepted the initial answer, I would have reached an incorrect conclusion.

<p align="center">
  <img src="./images/prompt.jpg" width="600" />
</p>

### 1.4.4 Behavioral Control and Security

Just as adversaries can exploit vulnerabilities in traditional APIs through techniques such as SQL injection, they can also craft prompts to manipulate the behavior of generative AI systems. For example, a jailbreak attack may induce an AI model to produce responses or initiate actions that it is not supposed to. Prompt injection attacks may also introduce malicious instructions indirectly through external content consumed by an intelligent agent.

However, behavioral control is not merely a security concern involving malicious actors. Even without adversarial intervention, AI models may deviate from established rules and constraints, particularly during extended chains of reasoning and execution. As intelligent agents operate with greater autonomy, such deviations may accumulate and lead to unintended consequences. This presents a fundamental engineering challenge: instructions given to an intelligent agent cannot necessarily be treated as enforceable constraints. Telling an agent not to perform a certain action is fundamentally different from preventing it from performing that action.

Consequently, we need to establish mechanisms outside the AI model itself to enforce critical behavioral boundaries. These may include access control, capability restrictions, runtime validation, resource limits, and human approval mechanisms. Such mechanisms allow us to harness the autonomy of intelligent agents without granting them unrestricted freedom of action.

### 1.4.5 Context Limitations and Memory

Experience makes human engineers better over time (well, generally). Intelligent agents, in many ways, behave like competent humans. Naturally, we would expect them to continuously accumulate knowledge and context about a large project as time goes by. However, agents based on large language models are subject to the limitations of finite *context windows*. As older information is compressed or falls outside the context window, the agent's knowledge of the project may gradually degrade or sometimes be lost abruptly. Although intelligent agents can leverage external memory and persistent knowledge stores, the availability of stored knowledge does not necessarily guarantee its effective retrieval and utilization when needed.

Engineers need to remain aware of these fundamental differences in how humans and intelligent agents accumulate, retain, and retrieve knowledge. Unlike human engineers, intelligent agents do not necessarily become more knowledgeable about a project simply by spending more time working on it. The accumulation and preservation of engineering knowledge must therefore become an explicit engineering concern. In Parts II and III, we will discuss practical techniques and patterns, particularly in the context of intent-oriented design, to address these challenges.

### 1.4.6 Model Evolution and Behavioral Compatibility

A well-managed software package is explicitly versioned and often maintains backward compatibility with several previous versions. This ensures that dependent software continues to exhibit predictable behavior as the package evolves, allowing users to adopt new features with minimal disruption. Such backward compatibility can be systematically tested against established contracts to minimize the impact of regressions and breaking changes.

Large language models have been evolving rapidly over the past few years, achieving increasingly impressive results on popular benchmarks. However, their behavioral changes are more intricate than those of traditional software components. Although backward compatibility can still be maintained at the API level, changes in the underlying behavior are more elusive and virtually impossible to verify exhaustively. This means that when your software system takes a dependency on a large language model, either directly or indirectly, you need to handle changes in the dependency's behavior that cannot be fully verified or predicted. A newer and generally more capable model does not necessarily perform better in every application scenario. Prompts, context structures, and agentic workflows that have been carefully engineered for one model may exhibit substantially different behaviors when used with another, even when the invocation interface remains unchanged. Furthermore, a seemingly minor change in model behavior may have significant consequences when the model participates in extended chains of reasoning and execution.

This introduces a new dimension to software dependency management. In addition to maintaining interface compatibility, we need to establish confidence in **behavioral compatibility**. Model upgrades should be treated as potentially significant engineering changes rather than routine dependency updates. This requires application-specific evaluation criteria, representative regression tests, and controlled rollout and rollback mechanisms. Ultimately, the suitability of a model for a particular system should be determined not solely by its performance on general-purpose benchmarks, but by its ability to consistently fulfill the intents and respect the constraints specific to that system.

### 1.4.7 Resource Consumption and Performance

Large language models typically consist of billions of parameters, or weights, organized into large matrices and other tensors. When generating outputs through a process called *inference*, numerous matrix multiplications and other mathematical operations are performed. Although modern GPUs enable massive parallelization of these calculations, and specialized inference chips aim to further optimize computational efficiency, inference can still be expensive, especially when large language models engage in more complex reasoning. This has both cost and performance implications.

Furthermore, in an agentic system, resource consumption is not necessarily predictable in advance. Depending on the complexity of an intent and the execution path discovered by an intelligent agent, its fulfillment may involve a varying number of model invocations, reasoning steps, tool calls, and interactions with other agents. Even similar intents may incur substantially different costs and execution times. As we know, performance fluctuations are a greater enemy than slow performance, because predictable performance, even when suboptimal, allows us to plan, allocate resources, and manage expectations, whereas unpredictable performance undermines the reliability and operational stability of the entire system.

This calls for careful engineering trade-offs regarding which requests are sent to large language models, which models are used, and how frequently they are invoked. Not every task requires the reasoning capabilities of a large language model. Asking a large language model to repeatedly plan a stable workflow, for instance, is unnecessarily expensive when a previously established execution path remains applicable. Similarly, delegating straightforward computations to a language model may be both less efficient and less reliable than using conventional software components.

In later chapters, we will discuss techniques such as model routing to selectively route requests to models with appropriate capabilities and cost profiles. We will also explore the principle of **separation of dynamic generation and deterministic execution**, which we believe provides an effective mental model for designing systems that harness the capabilities of generative AI while enabling predictable, efficient, and deterministic execution wherever possible.

## 1.5 Transparency and Responsible AI

Throughout this chapter, we have emphasized that the delegation of engineering and operational activities to intelligent agents does not relieve humans of their accountability. However, accountability becomes difficult to exercise when humans have limited visibility into how decisions are made and how actions are carried out. This presents an apparent paradox: a problem is so complex that it is beyond our ability to devise an effective deterministic solution, so we turn to AI. AI then produces a solution that appears to work, but we cannot fully understand how it works. Does this mean that we have to make peace with black boxes that seemingly work their magic beyond the boundaries of human understanding?

As intelligent agents assume greater autonomy, transparency becomes an increasingly important engineering concern. It is not merely a desirable feature of an intelligent system, but a prerequisite for meaningful human oversight. We need to design systems that allow humans to establish boundaries, understand consequential decisions, trace the realization of intents, and intervene when necessary. We will explore several explainable AI (XAI) techniques in Part III of this book. However, transparency is more than a model-level technical challenge; it is fundamentally a system-level engineering concern. Even when we cannot fully explain the internal workings of an AI model, we can still design systems in which goals are explicitly established, constraints are independently enforced, execution paths are traceable, and outcomes are systematically validated. Our inability to fully understand a particular component does not necessarily prevent us from establishing meaningful transparency and confidence at the system level. We'll discuss explainable AI further in [Chapter 5](./chapter-5-responsible-ai-and-ai-security.md).

With great power comes great responsibility. We are now learning to coexist with forms of intelligence whose capabilities may one day exceed our own across a wide range of domains. This presents a fundamentally new challenge for humanity, unlike anything we have encountered over millions of years of evolution, and we must approach the development and application of AI with a profound sense of responsibility. Consider a hypothetical scenario in which generative AI acquires the ability to break widely used public-key cryptographic schemes, which underpin much of the security of the modern Internet. How do we ensure that such capabilities are appropriately contained, responsibly leveraged, and protected from misuse? Who should have access to such capabilities, under what circumstances, and with what safeguards?

Of course, this is an extreme example. Responsible AI manifests itself in many different forms across different application contexts, such as mitigating racial and gender biases, protecting individual privacy, respecting intellectual property rights, preventing harmful outcomes, preserving human autonomy, and ensuring fair and equitable access to services and opportunities. The responsibilities we bear are not limited to ensuring that intelligent systems fulfill their designated intents correctly. We must also consider whether those intents are appropriate, whether the means of fulfilling them are acceptable, and whether their consequences extend beyond the interests of the immediate users of the systems. A system can be technically correct and commercially successful while still producing socially undesirable outcomes.

Responsible AI should therefore not be treated as an additional layer of compliance imposed on an otherwise complete software system. Instead, it should be an integral consideration throughout the design, implementation, and operation of intelligent systems. As software engineers, our responsibilities evolve alongside the capabilities of the systems we create.

## 1.6 Summary

>**NOTE**: Summary is generated by AI and presented as it is.

In this chapter, we have examined the fundamental shifts that generative AI brings to software engineering, along with the opportunities, challenges, and responsibilities that accompany these shifts. Although the technologies and practices discussed here will continue to evolve, the following positions form the foundation of our discussions throughout the rest of this book:

* **From paths to goals.** Generative AI enables a paradigm shift from prescribing execution paths to expressing intents. The separation of goal establishment and goal realization provides a foundational mental model for human–agent collaboration.

* **Evolving engineering roles.** The automation of engineering activities does not eliminate the need for engineering knowledge, rigor, or human accountability. Instead, it changes where and how engineering knowledge is applied.

* **Accumulation of intellectual assets.** Generative AI should not merely be a source of intelligence that we consume, but also an enabler through which we continuously accumulate, preserve, and enhance intellectual assets of our own.

* **Engineering with probabilistic intelligence.** The unique characteristics of generative AI call for new engineering principles, methodologies, and practices. We need to learn how to harness its capabilities while mitigating its limitations and establishing confidence in the overall behavior of software systems.

* **Transparency by design.** Meaningful transparency can be established at the system level even when individual components are not fully explainable.

* **Responsibility alongside capability.** The delegation of activities to intelligent agents does not relieve humans of their accountability. As the capabilities and autonomy of intelligent systems increase, so does the scope of our engineering responsibilities.

The emergence of generative AI does not mark the end of software engineering. Rather, it expands both the possibilities of what we can engineer and the expectations of what we should deliver. With these foundational positions established, we will move on to explore the concepts, abstractions, and engineering principles that help us realize these possibilities.

## References

- [1] McCarthy, J. (2026, February 6). Software Factories and the Agentic Moment. StrongDM AI. https://factory.strongdm.ai/
- [2] S. Nadella, "The Reverse Information Paradox," *SN Scratchpad*,
  July 12, 2026. [Online]. Available:
  https://snscratchpad.com/posts/reverse-information-paradox/

## Different Perspectives

*Share your perspectives here. Please refer to the [Contribution Guide](./README.md#contributions) for submission instructions.*