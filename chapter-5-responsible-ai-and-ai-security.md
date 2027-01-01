# Chapter 5 – Responsible AI and AI Security

<p align="center">
  <img src="./images/chapter-5.png" width="500" />
</p>

Although there is no universal consensus on whether AI has reached the level of artificial general intelligence (AGI), whether AI has developed self-awareness, or whether generative modeling or alternative approaches such as Joint Embedding Predictive Architectures (JEPAs) offer a more promising path toward understanding the physical world, one observation is becoming increasingly difficult to dispute: AI is surpassing human capabilities in a growing number of domains.

Furthermore, AI, backed by computational infrastructure, is massively scalable, can operate at speeds far beyond human capabilities in many tasks, and does not experience biological fatigue. Throughout human history, we have become accustomed to being the species with dominant intellectual capabilities. We are now confronted with a new form of computational intelligence that, in certain respects, exceeds our own capabilities. The ability of AI to accomplish increasingly complex tasks at greater speed, larger scale, and potentially lower cost is already disrupting established industries and reshaping the nature of human work. We need to remain mindful and cautious when dealing with such power.

As the development and operation of frontier AI models are concentrated among a relatively small number of organizations, a significant portion of the responsibility for AI safety appears to fall on the shoulders of a few. At the same time, those who control these technologies possess capabilities that may have profound consequences for humanity. In this respect, there are parallels with the development of nuclear technology, particularly concerning the concentration of technological power and the need for collective governance. It would be dangerous to assume that the interests of a small number of organizations or individuals will always align with those of the broader public. Responsible AI is therefore not merely a technical problem. It extends into legislation, public policy, international cooperation, education, and the cultivation of a culture of responsible technology development and utilization. Just as preventing nuclear proliferation and promoting the peaceful use of nuclear technology require collective societal efforts, ensuring the responsible development and utilization of AI requires participation from society as a whole.

In this chapter, we will primarily examine Responsible AI and AI security from a technical and engineering perspective. Rather than attempting to address the full spectrum of ethical, political, and societal concerns surrounding AI, we will introduce several foundational concepts and principles that will inform our discussions of specific engineering practices in subsequent chapters.

## 5.1 Explainable AI

One of the fundamental advantages of AI is its ability to discover solutions to problems for which we do not have explicitly defined solutions. However, we may consequently rely on models whose decision-making mechanisms we do not fully understand. Understanding these mechanisms helps us establish appropriate trust, diagnose undesirable behaviors, identify biases, and intervene meaningfully. These concerns have motivated a subfield of AI research known as **Explainable AI (XAI)**.

In this book, we distinguish three closely related concepts:

* **Transparency:** Whether we can examine how a model works.
* **Interpretability:** Whether we can comprehend what its internal structures and mechanisms mean.
* **Explainability:** Whether we can obtain meaningful accounts of its behaviors and outcomes.

These concepts represent a progression from visibility to understanding and explanation, rather than a strict hierarchy.

### 5.1.1 Transparency

Transparency concerns the extent to which the internal structures, mechanisms, and operations of an AI model or system are exposed for examination.

For example, decision trees[[1](https://doi.org/10.1201/9781315139470)] explicitly represent decision criteria, evaluation paths, and outcomes. Other transparent representations include mathematical expressions, logical rules, decision tables, and relationship graphs. Neuro-symbolic approaches also seek to combine neural learning capabilities with explicit symbolic representations.

However, transparency does not necessarily imply human understanding. A decision tree containing thousands of nodes may be fully transparent yet difficult to comprehend. Similarly, exposing the architecture and parameters of a neural network does not necessarily make its decision-making mechanisms understandable.

### 5.1.2 Interpretability

Interpretability concerns the extent to which humans can comprehend the meanings and roles of a model's internal mechanisms. It depends on structural complexity, semantic meaningfulness, reasoning comprehensibility, and the knowledge and capabilities of the intended audience.

**Intrinsically interpretable models**, such as decision trees and rule-based models, derive their interpretability from their internal representations and computational mechanisms. Other approaches, such as Concept Bottleneck Models (CBMs)[[2](https://dl.acm.org/doi/10.5555/3524938.3525433)], introduce semantically meaningful intermediate representations into neural networks, allowing decisions to be examined in terms of recognizable concepts.

Interpretability does not require every computational stage to be understandable. A model may employ complex neural mechanisms for feature extraction while using interpretable structures for decision-making. Furthermore, interpretability does not imply that a model must reason in the same way as humans. An interpretable model may expose previously unknown or counterintuitive relationships, allowing humans to examine and learn from them.

### 5.1.3 Explainability

Explainability concerns our ability to obtain meaningful accounts of model behaviors and outcomes. Explanations may be global, describing general model behavior; local, accounting for individual decisions; contrastive, explaining why one outcome was selected over another; or counterfactual, identifying changes that could produce different outcomes.

Explanations can be derived from intrinsically interpretable models or through **post-hoc explanation methods** applied to trained models. Common post-hoc methods include:

* **Feature attribution:** Estimating feature contributions, as in SHAP[[3](https://dl.acm.org/doi/10.5555/3295222.3295230)] and Integrated Gradients[[4](https://dl.acm.org/doi/10.5555/3305890.3306024)].
* **Surrogate modeling:** Approximating complex model behaviors using simpler models, as in LIME[[5](https://dl.acm.org/doi/10.1145/2939672.2939778)].
* **Sensitivity and counterfactual analysis:** Examining how input changes affect predictions.
* **Concept-based explanations:** Characterizing model behaviors through human-understandable concepts, as in TCAV[[6](https://arxiv.org/pdf/1711.11279)].

Post-hoc explanations are particularly useful for black-box models, but they may approximate model behavior rather than reveal its actual decision-making mechanisms. An important distinction is that a plausible explanation is not necessarily a faithful one. A large language model may articulate a convincing justification without accurately reflecting the mechanisms that produced its decision. Explanations should therefore be evaluated in terms of faithfulness, completeness, stability, comprehensibility, and actionability, considering the needs of their intended audiences.

### 5.1.4 Explainability of an Agentic System

In agentic systems, explainability extends beyond individual models to the interactions among agents, tools, knowledge sources, policies, and human participants throughout intent fulfillment. Understanding an outcome requires knowing how the intent was interpreted, what evidence was acquired, what decisions were made, what constraints were applied, and under whose authority actions were performed.

Agentic system explainability relies on several related properties:

* **Observability:** Understanding system states and behaviors.
* **Traceability:** Reconstructing decisions, operations, and interactions.
* **Provenance:** Establishing the origins and transformations of information and artifacts.
* **Auditability:** Independently examining activities against applicable requirements and policies.
* **Contestability:** Enabling stakeholders to challenge decisions and seek corrections.

These properties provide the foundation for evidence-based explanations.

```mermaid
flowchart TD
    A[User Intent] --> B[Intent Fulfillment]
    B --> C[Fulfillment Outcome]

    A -.-> D[Intent and Constraint Records]
    B -.-> E[Decision Records, Execution Traces and Provenance]
    C -.-> F[Outcome Records]

    D --> G[System-Level Explanation]
    E --> G
    F --> G
```

*Figure 5.2 – Establishing system-level explainability through evidence collected throughout intent fulfillment.*

An important distinction exists between explaining the generation of a proposed decision and explaining its acceptance and execution. Although the former may remain difficult with black-box models, the latter can be governed by explicit, observable, and independently verifiable mechanisms. Explicit intent representations, structured fulfillment processes, and independent governance mechanisms therefore contribute to both reliability and explainability. However, collecting operational evidence must not unnecessarily compromise privacy, confidentiality, or security.

## 5.2 AI Security

Agentic systems inherit many of the security challenges of conventional software systems, including unauthorized access, data breaches, software supply chain attacks, and compromised infrastructure. However, the introduction of AI models as reasoning and decision-making components, together with their ability to interact with external systems and perform autonomous actions, introduces additional attack surfaces and security challenges.

AI security is a broad and rapidly evolving field. Rather than providing a comprehensive account of AI security, this section introduces several categories of additional threats that agentic systems may face and establishes the security considerations that inform our subsequent discussions of engineering practices.

### 5.2.1 Model-Level Attacks

AI models themselves can become targets of attacks. Unlike conventional software components whose behaviors are primarily defined through explicit programming, AI models acquire their behaviors through training. This introduces additional opportunities for adversaries to manipulate model behaviors.

* **Data poisoning.** Introducing malicious or misleading data into training or fine-tuning datasets to manipulate the learned behaviors of a model.
* **Backdoor attacks.** Introducing hidden behaviors that are activated by specific triggers while preserving apparently normal model behaviors under other conditions.
* **Adversarial examples.** Crafting inputs that cause a model to produce incorrect predictions or undesirable behaviors, potentially through modifications that are imperceptible to humans.
* **Model extraction.** Attempting to reconstruct a proprietary model or approximate its functionality through interactions with the model.
* **Training data extraction.** Attempting to recover sensitive information memorized by a model during training.

These threats highlight the importance of model provenance, training data integrity, model evaluation, and securing the AI model supply chain.

### 5.2.2 Prompt and Context Attacks

In conventional software systems, instructions and data are generally separated through explicit computational interfaces. In LLM-based systems, instructions and data are often represented in the same natural language context. This creates opportunities for adversaries to manipulate model behaviors through seemingly legitimate inputs.

* **Direct prompt injection.** Introducing malicious instructions through direct interactions with a model to override or redirect its intended behaviors.
* **Indirect prompt injection.** Embedding malicious instructions in external information sources, such as web pages, documents, emails, or tool responses, that an agent subsequently consumes.
* **Jailbreaking.** Circumventing model-level safety restrictions to induce behaviors that the model is intended to prohibit.
* **Context manipulation.** Introducing misleading information, fabricated evidence, or false assumptions into a model's context to influence its reasoning and decisions.
* **Memory poisoning.** Introducing malicious or misleading information into persistent memory, potentially influencing future decisions across multiple interactions and sessions.

These attacks demonstrate that information consumed by an agentic system cannot automatically be treated as trusted instructions, regardless of how relevant or authoritative it may appear.

### 5.2.3 Agent-Level and System-Level Attacks

The consequences of attacks become more significant when AI models are empowered to perform actions. A compromised model response may no longer result merely in an incorrect answer but may lead to unauthorized operations with real-world consequences.

Additional threats include:

* **Tool manipulation.** Exploiting malicious tool descriptions, compromised tool implementations, or fabricated tool responses to influence agent behaviors.
* **Privilege escalation.** Manipulating an agent into exercising permissions beyond those authorized for a particular intent.
* **Intent hijacking.** Redirecting an agent's fulfillment process toward objectives that do not reflect the user's original intent.
* **Inter-agent attacks.** Exploiting trust relationships among collaborating agents to propagate malicious instructions, misinformation, or unauthorized requests.
* **Resource exhaustion.** Inducing excessive reasoning, repeated tool invocations, or uncontrolled agent interactions to consume computational or financial resources.

In multi-agent systems, these threats may propagate across components, amplifying the consequences of an initially localized compromise.

### 5.2.4 Security by Architectural Design

Although model-level safeguards are important, the probabilistic nature of AI models makes it difficult to guarantee that such safeguards will remain effective under all circumstances. Agentic systems should therefore not rely exclusively on AI models to enforce their own security boundaries.

Established security principles, including least privilege, defense in depth, separation of duties, and zero trust, remain applicable. However, their application must extend to AI-specific architectural constructs, including context management, persistent memory, tool invocation, agent collaboration, and intent fulfillment.

In particular, a distinction should be made between the ability of an AI model to propose an action and the authority of the system to execute that action. Authorization, policy enforcement, resource constraints, and critical validation should be implemented through independently enforced mechanisms wherever possible.

The objective is not necessarily to eliminate every possibility of model manipulation, but to prevent compromised model behaviors from escalating into unauthorized or harmful system behaviors. We will revisit these principles through specific architectural patterns and engineering practices in subsequent chapters.

## 5.3 Summary 

>**NOTE**: Summary is generated by AI and presented as it is.

Responsible AI and AI security are collective responsibilities that extend beyond technical considerations into governance, public policy, and societal engagement. From an engineering perspective, this chapter introduces two foundational aspects of building responsible agentic systems: explainability and security.

We distinguish transparency, interpretability, and explainability as a conceptual progression from visibility to understanding and meaningful explanation. While individual AI models may remain black boxes, agentic systems can achieve system-level explainability through observability, traceability, provenance, auditability, and contestability. Importantly, explaining why a decision was accepted and executed does not necessarily require understanding how it was initially generated.

Agentic systems inherit conventional software security challenges while introducing additional attack surfaces at the model, prompt, context, and system levels. Established security principles remain applicable but must extend to AI-specific architectural constructs, including memory, tool invocation, agent collaboration, and intent fulfillment.

A central engineering principle emerging from both discussions is the separation of AI reasoning from operational authority. By governing AI-generated decisions through explicit, observable, and independently enforced mechanisms, we can build systems that remain accountable and secure even when the behaviors of individual AI models are not fully understood or predictable.

## References

- [1] Breiman, L., Friedman, J. H., Olshen, R. A., & Stone, C. J. (1984). [Classification and Regression Trees](https://doi.org/10.1201/9781315139470). Wadsworth International Group.
- [2] Koh, P. W., Nguyen, T., Tang, Y. S., Mussmann, S., Pierson, E., Kim, B., & Liang, P. (2020). [Concept Bottleneck Models](https://dl.acm.org/doi/10.5555/3524938.3525433). Proceedings of the 37th International Conference on Machine Learning (ICML), 5338–5348.
- [3] Lundberg, S. M., & Lee, S. I. (2017). [A Unified Approach to Interpreting Model Predictions](https://dl.acm.org/doi/10.5555/3295222.3295230). Advances in Neural Information Processing Systems (NeurIPS), 30.
- [4] Sundararajan, M., Taly, A., & Yan, Q. (2017). [Axiomatic Attribution for Deep Networks](https://dl.acm.org/doi/10.5555/3305890.3306024). Proceedings of the 34th International Conference on Machine Learning (ICML), 3319–3328.
- [5] Ribeiro, M. T., Singh, S., & Guestrin, C. (2016). ["Why Should I Trust You?": Explaining the Predictions of Any Classifier](https://dl.acm.org/doi/10.1145/2939672.2939778). Proceedings of the 22nd ACM SIGKDD International Conference on Knowledge Discovery and Data Mining, 1135–1144. 
- [6] Kim, B., Wattenberg, M., Gilmer, J., Cai, C., Wexler, J., Viegas, F., & Sayres, R. (2018). [Interpretability Beyond Feature Attribution: Quantitative Testing with Concept Activation Vectors (TCAV)](https://arxiv.org/pdf/1711.11279). Proceedings of the 35th International Conference on Machine Learning (ICML), 2668–2677.