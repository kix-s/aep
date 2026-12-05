# Introduction

| | |
|--------|--------|
| **Learning Objectives** | 💡 Understand software engineering in the era of AI.<br/>💡 Understand the foundational agentic concepts discussed throughout this book. |
|||


Is software engineering dead?

Most software engineering methodologies, practices, and systems aim to enable human developers to effectively design, implement, maintain, and operate software systems. If software systems are designed, implemented, maintained, and operated by intelligent agents, then what's the point of software engineering?

It might be okay if a system is not clearly designed. And it might be okay if the code becomes difficult for humans to understand. After all, if intelligent agents take over all engineering activities, all we care about is the outcome, isn't it?

Our position in this book is that software engineering is certainly not dying. On the contrary, we are entering an era of unprecedented opportunities to create and operate software systems with much richer capabilities. At the same time, the emergence of AI raises our expectations of what software systems can and should deliver. To embrace these new opportunities and meet these elevated expectations, we need to rethink certain aspects of software engineering, sometimes at a foundational level, and evolve our engineering principles, methodologies, and practices for the new era of AI.

Before we move forward, we need to acknowledge that much of what we cover here is relatively new. Although we try to ground our arguments in real-world experiences and research as much as possible, we cannot claim that everything covered in this book has been rigorously validated. Some of the text is also based on intuitions accumulated through past experiences, which may or may not be applicable to the new environment.

This book is not intended to serve as an introduction to software engineering principles. We assume that readers are already familiar with established software engineering concepts, methodologies, and practices. Our focus is on how these principles and practices can be adapted, extended, and, where necessary, fundamentally rethought for the new era of AI.

## 1. Software Engineering in the Era of AI

A software system fulfills certain user intents with equipped capabilities. Such fulfillment creates commercial value, and this commercial value underpins the existence of the entire software industry. Along with this value come responsibilities, especially in the form of promises to users that their intents will be fulfilled within specified constraints, such as performance, reliability, cost, and privacy requirements.

**Such responsibilities cannot ultimately be delegated to an intelligent entity.** Hence, humans remain accountable for the quality and operation of software systems. This means that human-centric software engineering practices remain a cornerstone of the software industry. Of course, with the power of AI, our focus should shift. Just as we no longer need to rub sticks together to make fire, we now have much more efficient ways of accomplishing many engineering tasks. The first question we ask, then, is: What is changing in software engineering, and what remains unchanged?

```
Execution can be delegated. Decision-making can be delegated. Accountability cannot.
```

### 1.1 Goals vs. Executions

In the early 2020s, human beings gained access to a new breed of **proactive tools**. Traditional tools are predominantly **reactive** — to build a cabin, a human user needs to use a ruler to measure, a saw to cut wood, a hammer to nail things together, and a brush to paint it. None of these tools understands the user's ultimate intent of building a cabin. This remains largely true even in much more sophisticated software systems. Rather than directly conveying her intent to a system, a user often has to decompose that intent into a series of system activities, such as API calls, and orchestrate those activities to achieve the desired outcome.

Generative AI has changed that. Nowadays, not only can a user convey very complex intents directly to a system in natural language, but an autonomous system can also operate proactively under general guidance (such as "organize my emails"). The system itself can decide which tools to call and in what order to fulfill the user's original intent. This introduces the first major shift: as human users, we focus more on **what** instead of **how**. Effectively conveying our intents to a system has therefore become an initial focal point of human–AI interaction, manifesting in recent years in the form of **prompt engineering**.

A practical challenge, though, is that we are not particularly good at articulating our intents. As a matter of fact, many existing software engineering practices center around how we can effectively capture user intents and translate them into software products. The traditional waterfall approach attempts to do this in a lockstep fashion, where each stage is clearly specified and completed before the next begins. The more recent agile movement emphasizes an iterative approach, where user intents are gradually clarified and realized through rapid iterations.

We have observed a similar evolution in the agentic world, from **prompt engineering**, which aims to clearly articulate what an AI system is supposed to do, to **context engineering**, which equips AI systems with the knowledge and tools necessary to better understand user intents and plan their fulfillment, and further to the emerging (at the time of writing) **loop engineering**, where AI systems operate within iterative feedback loops to progressively clarify intents, refine solutions, and deliver desired outcomes.

What we are rediscovering in the agentic world is a familiar lesson from decades of software engineering: the fulfillment of user intents is often a process of discovery rather than a process of execution alone. We illustrate this intent fulfillment process as a coordinated dual loop between a human and an intelligent agent, as shown in the following diagram:

```mermaid
flowchart LR
    H[Human] -->|Define / Update / Approve| I([Intent])
    I -->|Request clarification| H
    I -->|Understand / Plan| A[Intelligent Agent]
    A -->|Fulfillment| I
```
This dual-loop view is particularly useful for understanding the dynamics between humans and agents. It establishes a separation between **goal establishment and goal realization**, with intent serving as the shared interface between the two. It extends the traditional view of iterative software engineering by allowing two forms of intelligence to collaborate while maintaining their respective autonomy where appropriate. The two loops can operate at different paces, synchronizing when clarification, approval, or feedback is needed.

### 1.2 Shifts in Developer Roles

The following screenshot shows a Tetris game demo I created. It features three autonomous players: one based on an LLM, one based on a decision model, and a deterministic agent that dynamically learns game rules from the LLM-based player. Creating such a system in its current form would have been virtually impossible before 2020 and would still have been challenging before 2023. I created the system in late 2026, and it took about 15 minutes, with many additional features not shown in the screenshot.

![TETRIS](./images/tetris.png)

This is a typical success story in which a single developer can achieve impressive results in a very short period of time, using an approach commonly referred to as *vibe coding*. In vibe coding, a developer focuses almost exclusively on the left loop of the dual-loop model introduced earlier, engaging in a conversation with an intelligent agent while leaving the fulfillment activities to the agent.

During the vibe coding process, the developer assumes a role closer to that of a product manager than that of a programmer, as the developer primarily specifies desired features rather than implementing them. When a developer orchestrates multiple agents to achieve her goals, she also needs additional project management skills. Effectively managing a team of intelligent agents presents a new engineering challenge that has yet to be fully addressed.

This shift in developer roles has profound implications not only for software engineering practices but also for how software engineers are trained, evaluated, and selected. We need to pay particular attention to the education of junior engineers and equip them with the right skill sets for the new AI era. We will discuss these topics further in the latter half of Part II.

Occasionally, successes in vibe coding are cited as evidence that we might need much less engineering rigor. After all, if the right loop of the dual-loop model is fully automated, humans can simply focus on the **what** instead of the **how**. With the rapid development of generative AI, coding agents are demonstrating increasing capabilities to handle increasingly complex systems while maintaining architectural coherence. We acknowledge the possibility that a fully automated right loop may be within our reach.

However, this does not mean that engineering rigor can be abandoned. Many software engineering principles exist not merely to accommodate human cognitive limitations but to address the intrinsic complexity of software systems. The delegation of engineering activities to intelligent agents does not eliminate the need to manage dependencies, contain the impact of changes, ensure correctness, or make informed engineering trade-offs.

While engineering principles may be put into practice by autonomous agents, humans remain accountable for establishing, instilling, and reinforcing them. For example, a developer needs to understand the principle of separation of concerns so that she can effectively guide agents, evaluate their architectural decisions, and recognize when deviations from the principle are justified.

In this sense, the shift from the **how** to the **what** does not diminish the importance of engineering knowledge. Rather, it changes how such knowledge is applied. Instead of directly applying engineering principles through implementation, developers increasingly apply them through intent specification, architectural guidance, engineering constraints, and the evaluation of fulfillment outcomes.

```
The automation of engineering execution does not eliminate the need for engineering judgment. It changes where and how that judgment is exercised.
```

### 1.3 Understanding the Challenges of Generative AI

Generative AI is powerful. However, it comes with its own peculiarities and behaviors that are unfamiliar to many software engineers. Whether you are designing an agentic system or using generative AI to facilitate your software engineering activities, you need to be well aware of these characteristics. A significant part of this book is devoted to understanding, taming, and harnessing these unique characteristics.

#### 1.3.1 Probabilistic Behavior and Uncertainty

First of all, generative AI models, which serve as the engines of advanced intent understanding and fulfillment planning, are probabilistic in nature. Unlike traditional software components that follow explicitly programmed rules, generative AI models produce outputs based on complex relationships learned from vast amounts of data.

These relationships exist in high-dimensional spaces that we humans cannot easily comprehend intuitively. Consequently, seemingly insignificant changes in input can sometimes lead to substantially different outputs, while seemingly different inputs may produce surprisingly similar outcomes. Even with identical inputs, a generative AI system may produce different outputs depending on its generation settings.

This presents a fundamental engineering challenge: how do we construct reliable software systems using components whose behaviors are not entirely predictable? Many established software engineering practices rely on deterministic behavior and reproducibility. In the agentic era, we need to revisit some of these practices and develop new ones to accommodate probabilistic behavior while maintaining confidence in the overall system.

#### 1.3.2 Hallucinations, Sycophancy, and Error Propagation

Generative AI is also known to fabricate facts in some cases. When I was experimenting with generative AI in its early days, I asked a model which Chinese character had the greatest number of strokes. Not only did the AI answer the question incorrectly, but it also invented a story claiming that a character could have a different number of strokes depending on whether it was written "horizontally" or "vertically." This was a false claim, as shown in the following screenshot (in Chinese). False claims like this can be easily identified by a native Chinese speaker. However, in other contexts, such claims may easily be mistaken for facts, which can lead an entire chain of reasoning down the wrong path.

![Hallucination](./images/hallusination.png)

On the other hand, generative AI models have also been observed to exhibit a tendency to agree with the user, a phenomenon commonly referred to as *sycophancy*. For example, if you are 90% correct, the model may still affirm your reasoning rather than challenge the remaining 10%. If you take that affirmation as confirmation of truth, subsequent reasoning may build upon an already flawed foundation. As a simplified illustration, if each successive reasoning step has an independent 90% probability of being correct and the validity of the final outcome depends on the correctness of every step, after as few as five iterations, the probability of the entire reasoning chain being correct drops to approximately 59%. In this situation, both you and the AI may become confidently wrong, potentially leading to seriously flawed decisions.

Such error propagation is not limited to human–AI interactions. It can also occur within autonomous agents as they carry out extended chains of reasoning and activities, and across multiple collaborating agents as the output of one agent becomes the input of another. Furthermore, even when individual decisions appear locally reasonable, they do not necessarily lead to a globally desirable or coherent outcome.

This is why continuous checking and validation are important throughout the intent fulfillment process, rather than merely evaluating the final outcome or allowing unverified assumptions to accumulate to the point where recovery becomes difficult. Effective agentic engineering practices need to provide mechanisms for detecting, containing, and recovering from errors throughout the process of goal realization.

#### 1.3.3 Ambiguity and Context Dependency

Calling a traditional API is relatively straightforward, as an API comes with an explicit contract that defines the request format. Working with generative AI is different. Natural language lacks the precision of formal interfaces. When human users express ideas, their descriptions are often ambiguous, as certain social and contextual assumptions may be taken for granted and left unstated, yet remain unknown to AI models. This creates a potential communication gap.

The following screenshot illustrates the importance of providing appropriate context (again, captured with an early version of generative AI). When asked the question "9.11 and 9.9, which is bigger?", the AI model incorrectly answered that 9.11 was bigger. One possible explanation is that the AI model interpreted the numbers as software version numbers, in which case version 9.11 would indeed be more recent than version 9.9.

After I clarified that the question concerned numerical values, the model was able to answer correctly. However, had I remained unaware of the missing context and accepted the initial answer, I would have reached an incorrect conclusion.

![Prompt](./images/prompt.jpg)

#### 1.3.4 Behavioral Control and Security

Just as adversaries can exploit vulnerabilities in traditional APIs through techniques such as SQL injection, they can also craft prompts to manipulate the behavior of generative AI systems. For example, a jailbreak attack may induce an AI model to produce responses or initiate actions that it is not supposed to. Prompt injection attacks may also introduce malicious instructions indirectly through external content consumed by an intelligent agent.

However, behavioral control is not merely a security concern involving malicious actors. Even without adversarial intervention, AI models may deviate from established rules and constraints, particularly during extended chains of reasoning and execution. As intelligent agents operate with greater autonomy, such deviations may accumulate and lead to unintended consequences.

This presents a fundamental engineering challenge: instructions given to an intelligent agent cannot necessarily be treated as enforceable constraints. Telling an agent not to perform a certain action is fundamentally different from preventing it from performing that action.

Consequently, we need to establish mechanisms outside the AI model itself to enforce critical behavioral boundaries. These may include access control, capability restrictions, runtime validation, resource limits, and human approval mechanisms. Such mechanisms allow us to harness the autonomy of intelligent agents without granting them unrestricted freedom of action.

#### 1.3.5 Context Limitations and Memory

Experience makes human engineers better over time. Intelligent agents, in many ways, behave like competent humans. Naturally, we would expect them to continuously accumulate knowledge and context about a large project as time goes by. However, agents based on large language models are subject to the limitations of finite context windows. As older information is compressed or falls outside the context window, the agent's knowledge of the project may gradually degrade or sometimes be lost abruptly. Although intelligent agents can leverage external memory and persistent knowledge stores, the availability of stored knowledge does not necessarily guarantee its effective retrieval and utilization when needed.

Engineers need to remain aware of these fundamental differences in how humans and intelligent agents accumulate, retain, and retrieve knowledge. Unlike human engineers, intelligent agents do not necessarily become more knowledgeable about a project simply by spending more time working on it. The accumulation and preservation of engineering knowledge must therefore become an explicit engineering concern. In Parts II and III, we will discuss practical techniques and patterns, particularly in the context of intent-oriented design, to address these challenges.

#### 1.3.6 Model Evolution and Behavioral Compatibility

A well-managed software package is explicitly versioned and often maintains backward compatibility with several previous versions. This ensures that dependent software continues to exhibit predictable behavior as the package evolves, allowing users to adopt new features with minimal disruption. Such backward compatibility can be systematically tested against established contracts to minimize the impact of regressions and breaking changes.

Large language models have been evolving rapidly over the past few years, achieving increasingly impressive results on popular benchmarks. However, their behavioral changes are more intricate than those of traditional software components. Although backward compatibility can still be maintained at the API level, changes in the underlying behavior are more elusive and virtually impossible to verify exhaustively.

A newer and generally more capable model does not necessarily perform better in every application scenario. Prompts, context structures, and agentic workflows that have been carefully engineered for one model may exhibit substantially different behaviors when used with another, even when the invocation interface remains unchanged. Furthermore, a seemingly minor change in model behavior may have significant consequences when the model participates in extended chains of reasoning and execution.

This introduces a new dimension to software dependency management. In addition to maintaining interface compatibility, we need to establish confidence in **behavioral compatibility**. Model upgrades should be treated as potentially significant engineering changes rather than routine dependency updates. This requires application-specific evaluation criteria, representative regression tests, and controlled rollout and rollback mechanisms.

Ultimately, the suitability of a model for a particular system should be determined not solely by its performance on general-purpose benchmarks, but by its ability to consistently fulfill the intents and respect the constraints specific to that system.