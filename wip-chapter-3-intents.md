# Chapter 2 – Intents, Value and Interllectural Property

In the book title and throughout the first chapter, we have casually used the terms "agentic" and "agents" in various places. Before we proceed further, we need to clarify what we really mean by "agentic engineering" and "agents" in general.

Generative AI has inspired a new set of engineering practices since the early 2020s. Many new concepts have emerged rapidly (and some have faded away just as quickly), without broad consensus on their precise definitions. We will present our definitions of these concepts in this chapter. Rather than aiming for scientific precision, we focus on common sense and intuitions that we believe will hold as the technology evolves. Hence, we deliberately avoid unnecessary specificity and aim to define just enough to establish a coherent conceptual foundation upon which we can build our reasoning throughout this book.

We will start the chapter with a somewhat surprising concept — **intent** — which, to the best of our knowledge, has not been a central focus of discussions in the agentic world so far (as of late 2026). However, as illustrated by the dual-loop model in the first chapter, our research suggests that intent is not only a pivotal concept that makes much of our reasoning more intuitive, but also a powerful abstraction for addressing many of the challenges raised in the first chapter. We will explore intents in even greater depth in Chapter 3.

## 2.1 Intents

An intent is a goal with associated constraints. For example, "booking a flight from Seattle to San Francisco" is a goal, which may have various associated constraints, such as the desired date and time, seat class and location, preferred airline, and acceptable price. Similarly, "painting a panda cartoon" is a goal, with constraints such as the color palette to use, overall style, and image size.

### 2.1.1 Intent Fulfillment

Let us define an intent as $I=(g,S,C)$, where $g$ represents the goal, $S$ is the set of associated constraints, and $C$ represents the relevant contextual information. Furthermore, let $s_0$ be the initial state, $g_x$ be a representation of the goal $g$ (such as a natural language description), and $S_I$ be the set of states that satisfy the intent.

Successful intent fulfillment involves discovering and executing a transformation $f$ such that

$$
f(s_0,g_x;S,C) \in S_I
$$

Note that an intent may admit multiple acceptable outcomes, and there may be multiple valid transformations that lead to these outcomes. Intent fulfillment does not necessarily require finding a unique transformation, but rather discovering and executing one that satisfies the intent.

In traditional software systems, the transformation function is largely predefined through programming. In agentic systems, however, the transformation function can be partially or entirely discovered at runtime. This distinction is fundamental to understanding the nature of agentic systems.
