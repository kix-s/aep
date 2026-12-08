# Chapter 3  - Agentic System Security and Responsible AI

Trust is the foundation of a software system. As we have discussed in the first two chapters, intelligent systems powered by generative AI face some unique challenges, particularly because intelligent agents may not precisely follow the instructions given to them. This represents a departure from the conventional behavioral expectations of traditional software systems. Hence, when discussing agentic engineering practices, we need to pay particular attention to the concerns arising from this fundamental difference.

With the rapid development of AI, we are also facing the unprecedented challenge of coexisting with intelligent entities whose reasoning capabilities may surpass our own in certain domains. We have witnessed the tremendous power of AI while also pondering its potential risks. AI can increasingly be leveraged by adversaries, such as spammers and hackers, to amplify their capabilities. Looking further ahead, advances in AI may even challenge some of the technological foundations upon which we have come to depend, such as the cryptographic algorithms that underpin the security of the modern Internet.

This chapter examines some key aspects of agentic system security and the responsible use of AI. Although we will leave detailed engineering patterns and practices to later chapters, we will establish some general principles and conceptual frameworks for reasoning about these concerns. Before we proceed further, however, we need to clarify some terminology.

## 3.1 Basic Concepts
In the book title and throughout the first two chapters, we have casually used the terms "agentic" and "agents" in various places. Although we believe that general intuitions were sufficient for the first two chapters, we now need to clarify what we really mean by "agentic engineering" and "agents" in general, so that our subsequent discussions are better grounded.

Generative AI has inspired a new set of engineering practices since the early 2020s. Many new concepts have emerged rapidly (and some have faded away just as quickly), without broad consensus on their precise definitions. We will present our definitions of these concepts in this section. Rather than aiming for scientific precision, we focus on common sense and intuitions that we believe will hold as the technology evolves. Hence, we deliberately avoid unnecessary specificity and aim to define just enough to establish a coherent conceptual foundation upon which we can build our reasoning throughout this book.

### 3.1.1 Agents
# Chapter 3 – Agentic System Security and Responsible AI

Trust is the foundation of a software system. As we have discussed in the first two chapters, intelligent systems powered by generative AI face some unique challenges, particularly because intelligent agents may not precisely follow the instructions given to them. This represents a departure from the conventional behavioral expectations of traditional software systems. Hence, when discussing agentic engineering practices, we need to pay particular attention to the concerns arising from this fundamental difference.

With the rapid development of AI, we are also facing the unprecedented challenge of coexisting with intelligent entities whose reasoning capabilities may surpass our own in certain domains. We have witnessed the tremendous power of AI while also pondering its potential risks. AI can increasingly be leveraged by adversaries, such as spammers and hackers, to amplify their capabilities. Looking further ahead, advances in AI may even challenge some of the technological foundations upon which we have come to depend, such as the cryptographic algorithms that underpin the security of the modern Internet.

This chapter examines some key aspects of agentic system security and the responsible use of AI. Although we will leave detailed engineering patterns and practices to later chapters, we will establish some general principles and conceptual frameworks for reasoning about these concerns. Before we proceed further, however, we need to clarify some terminology.

## 3.1 Basic Concepts

In the book title and throughout the first two chapters, we have casually used the terms "agentic" and "agents" in various places. Although we believe that general intuitions were sufficient for the first two chapters, we now need to clarify what we really mean by "agentic engineering" and "agents" in general, so that our subsequent discussions are better grounded.

Generative AI has inspired a new set of engineering practices since the early 2020s. Many new concepts have emerged rapidly (and some have faded away just as quickly), without broad consensus on their precise definitions. We will present our definitions of these concepts in this section. Rather than aiming for scientific precision, we focus on common sense and intuitions that we believe will hold as the technology evolves. Hence, we deliberately avoid unnecessary specificity and aim to define just enough to establish a coherent conceptual foundation upon which we can build our reasoning throughout this book.

### 3.1.1 Agents

In the context of this book, an **agent** is a software entity that can fulfill intents on behalf of another entity. The entity on whose behalf an agent acts, which may be a human, an organization, a software system, or another agent, is referred to as the **principal**.

There are three important implications in this definition.

First, there is a **trust relationship** between the principal and the agent. The principal entrusts the agent with the fulfillment of certain intents, with the expectation that the agent will act in accordance with the principal's goals and associated constraints. Such trust does not necessarily imply unconditional confidence in the agent. Instead, it may need to be established and maintained through appropriate engineering and governance mechanisms.

Second, there is a **delegation of authority** from the principal to the agent. To fulfill an intent on behalf of a principal, an agent may need access to resources, permission to perform certain actions, or the ability to make decisions. However, the delegation of an intent does not imply unrestricted delegation of authority. As discussed in Chapter 2, the authority granted to an agent should be scoped to the intent it is authorized to fulfill and governed by independently established policies.

Third, an agent operates with a certain degree of **autonomy**. Rather than requiring the principal to explicitly direct every individual activity, an agent can determine and carry out at least some of the activities necessary to fulfill an intent. The degree of autonomy may vary significantly among agents and across different intents. Autonomy, however, does not imply independence from governance or accountability.

Note that this definition does not require an agent to be powered by generative AI. An agent may fulfill intents through predefined rules, deterministic algorithms, learned decision models, generative AI, or a combination of these approaches. Generative AI significantly expands the range and complexity of intents that agents can potentially fulfill, particularly through its capabilities in intent understanding, reasoning, and dynamic planning.

From a security perspective, these three aspects — trust, delegated authority, and autonomy — are closely intertwined. The more autonomy we grant an agent, the more carefully we need to establish the boundaries of its authority and the mechanisms through which our trust in the agent can be justified.