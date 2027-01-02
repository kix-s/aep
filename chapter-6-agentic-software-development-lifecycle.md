# Chapter 6 - The Agentic Software Development Lifecycle

| | |
|--------|--------|
| **Learning Objectives** | 💡 Understand the four interconnected loops of the Agentic Software Development Lifecycle: intent, fulfillment, learning, and evolution.<br/>💡 Leverage rapid prototyping for continuous intent discovery and value alignment.<br/>💡 Shift engineering reviews from implementation details toward evidence of successful intent fulfillment.<br/>💡 Establish mechanisms for measurable and governed system evolution.<br/>💡 Cultivate continuous learning and preserve collective engineering competence in increasingly autonomous environments.<br/>💡 Recognize the characteristics, benefits, and limitations of different organizational archetypes.<br/>💡 Understand how AI enables new forms of team organization and dynamic human–agent collaboration. |
|||

<p align="center">
  <img src="./images/chapter-6.png" width="500" />
</p>


I've been coding for over 40 years. The seemingly boundless possibilities for creation have fascinated and fulfilled me, and they have kept me—and, I believe, many other coding enthusiasts—going for all these years. I read my first book on AI around 1993. It was a thin booklet written in Chinese that introduced some of the foundational concepts of neural networks. These concepts felt very foreign to me at the time, and I had little idea of what neural networks could eventually accomplish. I attempted to construct some simple networks myself. However, I was unaware of the training process and instead tried to construct the networks manually. Eventually, I found myself simply writing code in a different form. Looking back, I think that, deep down, I was not yet ready to accept that intelligence could emerge from such simple computational constructs.

Fast-forward to the 2020s, and software engineers, regardless of their experience, are now confronted with intelligent entities that are faster, tireless, and increasingly capable of creative work. Prominent figures in the technology industry, such as Elon Musk and David Heinemeier Hansson (DHH), have suggested that manual coding may eventually become a recreational activity rather than an economic necessity[[1](https://www.livemint.com/technology/tech-news/elon-musk-says-ai-has-taken-hard-work-out-of-coding-predicts-seismic-shift-in-tech-jobs-11754275409608.html)][[2](https://lexfridman.com/dhh-david-heinemeier-hansson/)].

From my perspective, coding is becoming much like driving—a widely accessible, increasingly commoditized skill. Yet we still rely on professional drivers, including truck drivers, taxi drivers, and operators of specialized industrial and agricultural vehicles. Driving as a profession has not disappeared simply because driving has become a common skill. Rather, professional expertise remains valuable in scenarios that demand specialized knowledge, greater precision, and higher levels of responsibility. I see this transformation as an elevation of software engineering as a profession rather than its decline. As simpler software systems become increasingly accessible to a broader population with the assistance of intelligent agents, professional software engineers can devote more of their attention to complex systems, challenging problems, and demanding requirements for reliability, security, scalability, and maintainability. The ability to generate software more easily also allows us to tackle problems that were previously too complex or economically impractical to address.

However, greater complexity and greater responsibility demand stronger engineering principles, not weaker ones. As intelligent agents assume an increasing share of implementation activities, the focus of software engineering shifts toward defining goals, establishing constraints, making architectural decisions, validating outcomes, and governing the evolution of software systems. This shift calls for a fundamental reconsideration of the Software Development Lifecycle (SDLC). Rather than simply introducing AI into individual stages of an existing lifecycle, we need to rethink how software development activities are organized, how responsibilities are distributed between humans and intelligent agents, and how engineering rigor is maintained throughout increasingly autonomous development processes.

## 6.1 The Four Loops of Agentic Engineering

In Chapter 1, we introduced a dual-loop structure that intentionally separates intent establishment from intent fulfillment. This structure connects human engineers and intelligent agents within a continuous engineering process while maintaining a clear separation of responsibilities. Although it provides an important foundation for human–agent collaboration, effective collaboration alone is not sufficient. We must also consider how knowledge and experience accumulated throughout the engineering process can be systematically captured and leveraged to improve future fulfillment and continuously enhance value delivery.

In this chapter, we extend the dual-loop structure into four interconnected loops: intent, fulfillment, learning, and evolution, as illustrated in the following diagram. While the intent and fulfillment loops focus on establishing and delivering desired outcomes, the learning and evolution loops enable the engineering process and its supporting systems to improve over time. Together, these four loops establish a foundation for an agentic software development lifecycle that is not only goal-oriented but also continuously adaptive and value-driven.

<p align="center">
  <img src="./images/aep.png" width="500" />
</p>


### 6.1.1 The Intent Loop

Unlike traditional specification-driven development, the intent loop focuses on establishing goals, such as expected functionalities and behaviors, rather than prescribing how the system should be constructed. This **goal-oriented** paradigm has several attractive characteristics. From an engineering perspective, one of its greatest advantages is the ability to involve stakeholders much earlier in the project lifecycle, establishing early feedback loops through rapid prototypes and demonstrations. As Alberto Savoia emphasizes in his book *The Right It*[[3](#references)], before investing significant resources in building something right, we should first establish whether we are building the right thing. The dramatically reduced cost of producing functional prototypes with generative AI makes this principle increasingly practical in software engineering.

More importantly, a functional prototype provides a tangible medium through which stakeholders can discover, communicate, and refine their intentions. Humans are often better at evaluating concrete experiences than articulating abstract requirements. A stakeholder may not know precisely what they want until they see what they do not want. In this sense, rapid prototyping is not merely a mechanism for validating requirements but also a mechanism for intent discovery.

> 💡 **PRACTICE: Ship on the First Day**
>
> Being able to put a working, interactive prototype into the hands of stakeholders, such as sales teams and pilot customers, from the very first day is tremendously powerful. A capable architect should be able to translate the company's vision and value proposition into an early manifestation of the system, allowing stakeholders to experience firsthand what is being envisioned. Rather than spending weeks discussing abstract requirements, establish a shared understanding through a tangible experience and refine the intent based on actual feedback. The objective is not to deliver a production-ready system on the first day, but to initiate the value discovery process as early as possible. We'll discuss this more in upcoming chapters.

The intent loop also changes the economics of requirements engineering. Traditionally, ambiguities and misunderstandings become increasingly expensive to resolve as development progresses. Consequently, engineering teams have a strong incentive to establish comprehensive requirements upfront. With agentic development, the reduced cost of translating intents into functional artifacts allows engineers to explore a broader solution space, compare alternative approaches, and resolve ambiguities through experimentation rather than prolonged discussions.

However, this does not eliminate the need for engineering discipline. An intent must capture not only desired outcomes but also the constraints, acceptance criteria, and quality attributes that govern their fulfillment. Furthermore, the ease of generating prototypes should not encourage endless exploration without meaningful convergence. Each iteration of the intent loop should contribute to a better understanding of the problem, reduce uncertainty, or establish a clearer definition of success.

> 📝 **NOTE: Encoding Engineering Principles**
>
> Many agentic development tools and environments support capturing
> key architectural decisions and engineering principles in Markdown
> files within project repositories. Examples include `CLAUDE.md`
> from Anthropic's Claude Code [[4](https://code.claude.com/docs/en/features-overview)],
> `constitution.md` from GitHub Spec Kit [[5](https://github.com/github/spec-kit/blob/main/.specify/memory/constitution.md)],
> and the `steering` directory in Kiro [[6](https://kiro.dev/docs/steering)].
> These mechanisms externalize engineering knowledge as persistent,
> version-controlled artifacts that guide agents across development
> tasks, without requiring engineers to repeatedly specify the same
> architectural constraints and engineering conventions.


Ultimately, the intent loop establishes a continuous process of **value discovery and alignment**. Rather than treating requirements as a static contract established at the beginning of a project, it treats intents as evolving expressions of stakeholder needs, informed by concrete experiences, changing circumstances, and accumulated knowledge. The objective is not simply to produce a more precise specification, but to continuously improve our understanding of what is worth building.

### 6.1.2 The Fulfillment Loop

The fulfillment loop has arguably been the most rapidly evolving area of agentic software engineering over the past few years. Having learned from vast amounts of existing source code and technical documentation, generative AI models can often infer conventional application structures, implementation patterns, and expected behaviors without extensive human guidance. For example, a coding agent can construct a functional e-commerce website from a relatively concise description, drawing upon established patterns for product catalogs, shopping carts, checkout workflows, and user management.

On the other hand, human code review capacity has started to lag behind the rapidly increasing speed of code generation. In some projects, both implementation and review are already becoming predominantly agent-driven activities. For example, Boris Cherny, the creator and head of Claude Code at Anthropic, reported that Claude Code itself was entirely written using Claude Code [[7](https://fortune.com/2026/06/11/anthropic-claude-boris-cherny-doesnt-write-code-by-hand-anymore/)]. This illustrates how software systems can increasingly participate in their own development and maintenance.

We are also beginning to see programming languages designed with the assumption that AI agents will become the primary authors of software. In December 2026, Anthropic introduced Rattle, an experimental Rust-like programming language designed to facilitate formal verification of AI-generated software [[8](https://github.com/anthropics/rattle/)]. By enabling agents to construct implementations alongside machine-checkable correctness proofs, such languages offer a potential alternative to relying primarily on human inspection of generated code.

These developments suggest that human engineers are increasingly moving out of the inner iterations of the fulfillment loop. However, this does not imply that engineering responsibilities are disappearing. Rather, the emphasis is shifting from manually constructing and inspecting individual implementations toward establishing engineering constraints, designing verification mechanisms, and evaluating evidence of successful intent fulfillment. 

> 💡 **PRACTICE: Review the Evidence, Not the Code**
>
> Generative AI can produce code at a pace that exceeds human review capacity. Attempting to keep up with this firehose of code changes is futile. Instead, establish a smarter review strategy that shifts the focus from the changes themselves to the evidence of their correctness. For example, reviewing test cases and their results can be an effective way to assess whether an API behaves as intended. Another approach is to require coding agents to accompany significant changes with a concise fulfillment report that captures architectural decisions, assumptions, identified risks, validation results, and remaining uncertainties. Use this report to guide risk-based human reviews rather than inspecting every generated line of code with equal attention. Independently verify evidence for critical requirements and inspect implementations where the evidence is insufficient or the risks warrant closer examination.


This shift is also reflected in how software engineers are recruited. In October 2026, Felix Rieseberg, an engineering manager at Anthropic, announced that he had removed traditional coding interviews from his team's recruitment process, arguing that such exercises were no longer meaningful predictors of engineering performance [[9](https://felixrieseberg.com/hunger-beats-tenure-advice-for-junior-engineers/)]. In December 2026, Katelyn Lesse, who leads Claude Platform Engineering at Anthropic, further described how traditional coding interviews were being replaced with assessments of candidates' ability to solve engineering problems using AI agents [[10](https://lexfridman.com/boris-cherny-katelyn-lesse-transcript/)]. Interestingly, system design interviews remained in place. These developments suggest that the ability to manually produce code is gradually losing its significance as a measure of software engineering competence, while architectural understanding, problem-solving abilities, and technical judgment remain essential.

### 6.1.3 The Evolution Loop

Although not always explicitly articulated, the seeds of self-evolution have been embedded in agentic systems from the outset. From the Model Context Protocol (MCP)[[11](https://www.anthropic.com/news/model-context-protocol)] to the Agent2Agent (A2A) protocol[[12](https://developers.googleblog.com/en/a2a-a-new-era-of-agent-interoperability/)], practitioners have been laying the foundations for intelligent systems that dynamically discover, coordinate, and compose capabilities to fulfill complex user intents. Back in 2022, Boris Scholl and I published a book titled *Edge Computing and Capability-Oriented Architecture*[[13](ttps://www.routledge.com/Edge-Computing-and-Capability-Oriented-Architecture/Bai-Scholl/p/book/9781032046723)], in which we envisioned a world of dynamically cooperating entities. This was before the generative AI and physical AI revolutions, and we lacked some of the critical practical ingredients needed to turn that vision into reality. Nevertheless, the original aspiration remains relevant today, and such a world is finally coming within reach.

Most forms of self-evolution, however, are less dramatic. They involve continuous improvements to existing systems and engineering practices in areas such as performance, reliability, safety, and quality of service. As we discussed in Chapter 1, value creation is the foundation of software systems. A system capable of continuously improving its own value creation process can provide a genuine and sustainable competitive advantage.

To ensure that a system evolves in the right direction, we must first establish meaningful evaluation metrics. These metrics allow us to objectively track the system's evolutionary trajectory, identify regressions, and make corrections as needed. This echoes the principles of the MAPE-K feedback loop[[14](https://doi.org/10.1109/MC.2003.1160055)] in autonomic computing, where systems continuously monitor, analyze, plan, and execute adaptations based on accumulated knowledge.

> 💡 **PRACTICE: Establish an Evolution Scorecard**
>
> Define a balanced set of metrics that characterize the value delivered by your system, including performance, reliability, operational cost, security, and maintainability. Establish baseline measurements before enabling autonomous improvements. Evaluate proposed changes against the entire scorecard rather than a single optimization objective, and retain the ability to roll back changes that introduce unacceptable regressions.


The evolution loop also extends the philosophy of continuous improvement established in Lean practices. As described in Jeffrey Liker's *The Toyota Way* [[15](#references)], continuous improvement is fundamental to building a sustainable competitive advantage. Mary and Tom Poppendieck further adapted Lean principles to software engineering in *Lean Software Development: An Agile Toolkit* [[16](#references)], emphasizing waste elimination, learning, and optimization of the whole system. Agentic systems offer an opportunity to extend these principles beyond human-driven engineering practices by enabling systems to actively participate in their own improvement. Rather than relying exclusively on periodic human interventions, continuous improvement can become an intrinsic property of the software system itself.

The evolution loop turns accumulated learning into lasting improvements to the system, its capabilities, and its engineering practices. However, evolution must remain bounded by established intents, engineering principles, and safety constraints. The objective is not change itself, but measurable and sustained improvement in value creation.

### 6.1.4 The Learning Loop

Making the learning loop an explicit component of agentic engineering practices is something new. I admit that adding the fourth circle completes a symmetrical shape, which is visually pleasing. However, the more important reason for including it is that I want to explictly capture the unique opportunity to learn from an intelligence that surpasses our own capabilities in various ways. As the fulfillment loop becomes increasingly autonomous and the evolution loop continuously improves the system, we must, at a minimum, maintain a sufficient understanding of their operations to remain in the driver's seat. If these two loops gradually fade into black boxes, we can no longer meaningfully exercise our responsibilities as the owners of the system.

Of course, learning is not new to software engineers. This is a profession that demands continuous learning. At the team level, collective learning promotes shared understanding, consistent engineering methodologies, and greater organizational resilience. Established engineering practices, such as Scrum events, sprint reviews, and retrospectives, are effective facilitators of such learning. All of these remain relevant today.

However, the introduction of autonomous intellectual entities raises the bar for learning. Not only must engineering teams be able to distill new knowledge and insights from the solutions produced by these entities, but they must also establish effective pathways for new team members, particularly junior engineers, to develop their engineering competence in this new environment. For example, if an AI agent independently produces an efficient sorting algorithm, is it acceptable for a new team member—or anyone on the team—to have no understanding of its underlying mechanisms? What if the characteristics of the data structures or storage media require additional trade-offs between the number of reads and writes? Without an awareness that such trade-offs exist, engineers may never consider them or communicate the relevant constraints to the coding agent, which may not have access to such contextual information by default. The concern is not whether every engineer can reproduce the algorithm from scratch, but whether the team retains sufficient knowledge to recognize opportunities, identify limitations, and make informed engineering decisions.

Generative AI also brings exciting new opportunities to facilitate learning. For example, engineering teams can use generative AI to create project-specific trivia games and interactive quizzes that probe shared understanding of the system's architecture, design decisions, and operational characteristics. Such simple gamification mechanisms provide not only an engaging learning experience but also measurable indicators of collective understanding that can be monitored over time. Agents can also explain unfamiliar implementations, reconstruct the rationale behind architectural decisions where supporting evidence exists, and generate personalized learning materials for new team members.
What I've found out that sometimes, simply examining the questions posed by an AI agent can inspire deeper thinking, challenge implicit assumptions, and reveal previously overlooked engineering considerations. In this sense, the value of AI-assisted learning lies not only in its ability to provide answers but also in its ability to provoke questions that we might otherwise never have thought to ask.

> 💡 **PRACTICE: Establish an AI-Assisted Learning Ritual**
> 
> Dedicate a short period during each sprint to AI-assisted collective learning. Ask an agent to generate project-specific questions based on recent architectural changes, operational incidents, and nontrivial implementations. Discuss the questions as a team, identify knowledge gaps, and capture important discoveries in persistent engineering artifacts. Periodically revisit these topics to assess whether collective understanding is improving.


The learning loop is also a feedback loop. Knowledge accumulated through human experiences, operational incidents, and engineering experiments should be systematically externalized into architectural decision records, engineering guidelines, reusable skills, and other persistent artifacts that agents can consume. In this way, both humans and agents contribute to and benefit from an evolving body of organizational knowledge. Ultimately, the learning loop ensures that the increasing intelligence of a software system is accompanied by the increasing competence of the organization responsible for it. 

## 6.2 Team Dynamics

Now we move on to a topic that is often neglected in traditional software engineering books: as a team lead or an engineering manager, what kind of engineering team do you want to build? Do you prioritize stability, creativity, efficiency, or something else? What do you want to be embedded in your team's DNA? And how do you cultivate an engineering culture that embraces AI in the most constructive way?

These questions become particularly interesting in the age of AI. AI not only changes how individual engineers perform their work but also opens up new possibilities for how engineering teams are organized, how responsibilities are distributed, and how team members collaborate. Some organizational practices that were previously impractical or prohibitively expensive may now become viable.

In this section, we'll explore several organizational archetypes, their distinctive characteristics, and their operational benefits and limitations. We'll then discuss how AI can help us build, operate, and continuously evolve different kinds of engineering teams.

## 6.2.1 Military, Hospital, Factory and Studio

I categorize common team structures and operational cultures into four organizational archetypes: Military, Hospital, Factory, and Studio. Each has distinctive characteristics and demonstrates certain operational benefits and limitations, providing us with intuitive templates for team building. These archetypes are not intended to be a formal taxonomy of organizations. Rather, they illustrate different mechanisms through which teams coordinate work, distribute responsibilities, and achieve collective goals. Similar distinctions in organizational coordination have been extensively studied in management science, notably in Henry Mintzberg's work on organizational design [[17](https://ics.uci.edu/~corps/phaseii/Mintzberg-StructureIn5s-MgmtSci.pdf)].

* **Military**. Many modern enterprises, including software companies, bear a striking resemblance to military organizations in their hierarchical structures. Teams are organized into multiple layers with progressively narrower scopes of responsibility. Team leads at different levels are accountable for the operations and performance of their respective teams. This team structure has several benefits:

  * It provides a scalable organizational structure in which branches can be added, reorganized, or removed with relatively limited impact on other parts of the organization, provided that organizational boundaries are well defined.
  * It encourages separation of concerns, as each team (ideally) has its own clearly defined area of responsibility.
  * It facilitates accountability and performance evaluation. Teams at similar levels or with comparable responsibilities can be evaluated using common key performance indicators (KPIs).

  On the other hand, this structure also has some limitations:

  * Repeated investments in cross-cutting capabilities can lead to both inefficiency and inconsistency across teams.
  * Teams competing for resources, ownership, and recognition may develop conflicting priorities, making cross-team collaboration challenging.
  * Heavy reliance on team leads makes team performance highly dependent on the quality of individual leaders.
  * Information traveling through multiple organizational layers may become distorted, delayed, or disconnected from its original context.
  * System architectures may become bloated with unnecessary components, abstractions, and interfaces introduced to accommodate organizational boundaries rather than genuine engineering needs (also see[[19](https://www.melconway.com/Home/Committees_Paper.html)]).


  > **NOTE**: It is worth noting that modern military doctrines, such as the U.S. Army's mission command, also emphasize decentralized execution and disciplined initiative within an overarching intent [[18](#references)] (saying of intent-centric design!). A hierarchical structure does not necessarily imply centralized decision-making.

* **Hospital**. At my age, I have had my fair share of surgeries. Whatever criticisms one might have of the U.S. healthcare system, I have often been impressed by how an operating room is managed. From an operational perspective, we can distinguish three broad roles: clinical and supporting staff, specialists responsible for critical clinical decisions, and the patient. The staff prepares the environment, coordinates activities, and facilitates the workflows so that specialists can concentrate on tasks that require their particular expertise.

  Much of the supporting workflow is governed by established protocols, professional training, and safety procedures. Faithfully following these procedures helps produce consistent and predictable outcomes despite changes in personnel. Specialists, meanwhile, apply their expertise to situations that are uncertain, dynamic, and potentially high-risk, making decisions that cannot always be prescribed in advance. The patient is woven into this coordinated workflow. The benefits of such a team include:

  * It establishes regulated and repeatable workflows that promote reliable outcomes despite changes in team composition.
  * It enables key contributors to concentrate on the most critical tasks without being distracted by routine supporting activities.
  * It embeds accumulated organizational knowledge into operational procedures, reducing reliance on individuals remembering every necessary step.

  Some challenges of such a team include:

  * Highly specialized contributors may become bottlenecks in an otherwise parallel and efficient workflow.
  * A clear separation of responsibilities is not always practical, particularly in agile software engineering teams where roles and responsibilities frequently overlap.
  * Excessive proceduralization may introduce unnecessary overhead or discourage professional judgment when exceptional situations arise.

  > **NOTE:** The WHO Guidelines for Safe Surgery and the Surgical Safety Checklist provide good examples of how standardized procedures and effective team communication support professional judgment rather than replace it [[20](#references), [21](https://doi.org/10.1056/NEJMsa0810119)].

* **Factory**. In the context of software engineering, a factory-like organization is heavily process-oriented and metrics-driven. Unlike a military organization, which is primarily structured around the distribution of responsibilities, a factory is primarily structured around the flow of work. Work items progress through a series of production stages, each transforming its inputs into outputs that satisfy certain quality criteria.

  In a software engineering context, a factory-like environment can be established through standardized development workflows, reusable engineering capabilities, automated testing, continuous integration and delivery pipelines, and automated quality gates. Individual work items may follow different production paths depending on their characteristics, but each path is governed by well-defined operational contracts. One particularly interesting characteristic of a factory is that improving the production process itself is often more valuable than improving the performance of any individual contributor. Eliminating an unnecessary production stage, for instance, may generate more value than making every worker at that stage twice as productive. The benefits of such a team include:

  * It enables predictable throughput and consistent quality through standardized and measurable production processes.
  * It facilitates automation, as well-defined production stages with explicit inputs, outputs, and quality criteria can be progressively automated or replaced with more efficient implementations.
  * It makes operational bottlenecks, unnecessary handoffs, and repetitive work easier to identify and address.
  * Improvements made to the production process benefit subsequent work items, allowing engineering investments to generate cumulative returns.

  Some challenges of such a team include:

  * Software engineering is not always a repetitive production activity. Novel problems may require exploration, experimentation, and reasoning that cannot be readily captured in predefined workflows.
  * Excessive emphasis on measurable production metrics may encourage local optimization at the expense of overall value delivery. Producing more software does not necessarily mean producing more value.
  * Established production processes may become organizational inertia, making it difficult to accommodate fundamentally different types of work or emerging engineering practices.
  * Deficiencies in shared production processes can have systemic consequences. An inadequate quality gate, for example, may allow the same category of defects to propagate across numerous deliverables.

  The factory archetype is particularly relevant to agentic software engineering. As intelligent agents substantially increase our capacity to generate software artifacts, the limiting factor may no longer be the speed of individual contributors but the capacity of the overall production system to validate, integrate, and deliver their outputs. Consequently, engineering the production process itself becomes an increasingly important responsibility.

  > **NOTE:** A modern factory is much more than a rigid assembly line. The Toyota Production System (TPS), for example, emphasizes continuous production flow, waste elimination, built-in quality, and continuous improvement. Its two foundational pillars, Just-in-Time and jidoka, respectively address the synchronization of production with demand and the detection and resolution of abnormalities at their source [[15](#references)]. Rather than relying exclusively on inspections at the end of the production line, quality is built into the production process itself.


* **Studio**. Although I am not supposed to express a personal preference here, a studio environment is perhaps the most exciting and attractive to me. Earlier in my career, I worked on hundreds of executive demos for major technology events, and I thoroughly enjoyed working in studio-like teams delivering experiences against non-negotiable deadlines.

  In a studio setting, there is often a director who is ultimately responsible for the delivery of the show. She has dedicated team members responsible for audio, lighting, screens, and everything else that contributes to the experience. Many activities happen in parallel, and each task, large or small, has an explicit owner. There is little room for repetitive status checks or unnecessary intermediate approvals. Once a task is assigned, its owner is trusted to complete it or proactively communicate any impediments.

  While the director maintains a coherent vision of the final experience, individual team members are given considerable freedom in determining how to fulfill their responsibilities. They continuously adjust their work in response to emerging circumstances and coordinate directly with one another. A studio environment may appear chaotic and highly dynamic, yet it can produce remarkable results under extremely tight schedules. Studies of temporary organizations, particularly film production crews, provide interesting insights into how specialized roles enable effective coordination in such environments [[22](https://doi.org/10.1287/orsc.1050.0149)]. The benefits of such a team include:

  * It encourages individual creativity and empowers team members to develop innovative solutions to emerging problems.
  * It is highly goal-oriented, often operating against non-negotiable deadlines. Compromises may be made in individual deliverables to ensure the timely delivery of the overall experience.
  * It minimizes management overhead by delegating execution decisions to those closest to the problems.
  * It facilitates rapid adaptation as team members continuously coordinate their activities in response to changing circumstances.

  Some challenges of such a team include:

  * Resources may be deliberately overprovisioned to ensure availability and resilience. For example, a primary audio technician may have an on-site backup in case of an unexpected absence.
  * The structure places considerable demands on the director, who must make rapid judgments, communicate effectively, resolve competing priorities, and remain composed under pressure.
  * Its effectiveness relies heavily on mutual trust, individual competence, and a shared understanding of the intended outcome.
  * In the absence of deliberate knowledge-capture mechanisms, valuable operational knowledge may be lost when a temporary team is disbanded.

## 6.2.2 Team Dynamics in the Age of AI
In agentic software engineering, these archetypes take on new meanings. We are no longer limited to organizing human contributors. We can dynamically assemble teams of humans and intelligent agents, establish different coordination mechanisms for different types of work, and evolve these mechanisms as our engineering capabilities improve. The question, therefore, is not which organizational archetype is superior, but which coordination mechanism is most appropriate for the nature of the work at hand.

The following diagram illustrates the four archetypes, highlighting where the collective intelligence of each team primarily resides.

<p align="center">
  <img src="./images/four-archetypes.png" width="500" />
</p>

- **Military**. AI can facilitate intent delegation, information exchange, and cross-team coordination. It can help overcome organizational silos by making knowledge and capabilities discoverable across hierarchical boundaries.
- **Hospital**. Individual engineers can be surrounded by dedicated supporting agents that perform research, prepare context, validate outcomes, and handle routine activities, allowing engineers to concentrate on critical decisions that require their expertise (a pattern I sometimes refer to as a "legion of heroes").
- **Factory**. Agents can participate in production workflows while also continuously identifying bottlenecks, discovering automation opportunities, and improving the workflows themselves. The production system becomes an evolving engineering asset. In the final part of the book, we'll discuss how a deploy-observe-mimic-optimize (DOMO) workflow can facilitate this evolution.
- **Studio**. Teams can dynamically acquire capabilities in response to emerging needs. The relatively low marginal cost of deploying additional agents makes experimentation, parallel exploration, and resource redundancy more economically viable.

What's even more exciting is the possibility of dynamically reconfiguring teams. Traditionally, team structures have been relatively static because reorganizing human contributors involves significant financial, operational, and psychological costs. In agentic engineering, however, the agentic portion of a team's structure can become a programmable and evolvable engineering artifact. The same human team may operate like a factory when delivering routine updates, like a hospital when resolving a critical production incident, and like a studio when exploring a new customer opportunity.

This creates a new dimension of engineering leadership. Instead of simply allocating people to tasks, engineering leaders can design environments in which human expertise, machine intelligence, and organizational processes complement one another. The opportunity is not merely to make existing teams more productive, but to make previously impractical ways of organizing teams possible.

## Summary

>**NOTE**: Summary is generated by AI and presented as it is.

In this chapter, we introduced the Agentic Software Development Lifecycle (ASDLC), consisting of four interconnected loops: intent, fulfillment, learning, and evolution. Together, these loops establish a continuous engineering process that encompasses value discovery, intent fulfillment, knowledge accumulation, and sustained value improvement. As intelligent agents assume greater responsibility for implementation activities, human engineers increasingly focus on establishing intents, defining engineering constraints, evaluating evidence, governing system evolution, and developing collective engineering competence.

We also explored four organizational archetypes—Military, Hospital, Factory, and Studio—each reflecting a distinctive philosophy of team organization and operational coordination. AI not only enhances the effectiveness of these organizational patterns but also makes new forms of team composition and collaboration possible.

Ultimately, agentic software engineering is not simply about accomplishing existing engineering activities more efficiently. It is about rethinking both the engineering lifecycle and the organizations that support it, while ensuring that increasing machine autonomy is accompanied by stronger engineering discipline and sustained human accountability.

## References

- [1] Gupta, A. (2025, August 4). Elon Musk says AI has taken hard work out of coding, predicts seismic shift in tech jobs. Mint. https://www.livemint.com/technology/tech-news/elon-musk-says-ai-has-taken-hard-work-out-of-coding-predicts-seismic-shift-in-tech-jobs-11754275409608.html
- [2] Fridman, L. (2025, July 12). DHH: Future of Programming, AI, Ruby on Rails, Productivity & Parenting (Episode 474) [Audio podcast]. Lex Fridman Podcast. https://lexfridman.com/dhh-david-heinemeier-hansson/.
- [3] Savoia, A. (2019). The Right It: Why So Many Ideas Fail and How to Make Sure Yours Succeed. HarperOne.
- [4] Anthropic. (n.d.). *Extend Claude Code*. Claude Code
  Documentation. https://code.claude.com/docs/en/features-overview
- [5] GitHub. (n.d.). *Spec Kit constitution*. GitHub.
  https://github.com/github/spec-kit/blob/main/.specify/memory/constitution.md
- [6] Amazon Web Services. (n.d.). *Steering*. Kiro Documentation.
  https://kiro.dev/docs/steering
- [7] Lichtenberg, N. (2026, June 11). The head of Claude Code
  hasn't 'written a line of code by hand' in 8 months.
  *Fortune*.
  https://fortune.com/2026/06/11/anthropic-claude-boris-cherny-doesnt-write-code-by-hand-anymore/
- [8] Anthropic. (2026). *Rattle: A Rust-like, dependently-typed
  programming language* [Computer software]. GitHub.
  https://github.com/anthropics/rattle/
- [9] Rieseberg, F. (2026, October 27). *Hunger beats tenure:
  Advice for junior engineers*.
  https://felixrieseberg.com/hunger-beats-tenure-advice-for-junior-engineers/
- [10] Fridman, L. (Host). (2026, December 20). Anthropic,
  Claude, Claude Code, AI agents & the future of programming
  (No. 507) [Audio podcast episode]. In *Lex Fridman Podcast*.
  https://lexfridman.com/boris-cherny-katelyn-lesse-transcript/
- [11] Anthropic. (2024, November 25). *Introducing the Model
  Context Protocol*.
  https://www.anthropic.com/news/model-context-protocol
- [12] Surapaneni, R., Jha, M., Vakoc, M., & Segal, T.
  (2025, April 9). *Announcing the Agent2Agent Protocol (A2A)*.
  Google Developers Blog.
  https://developers.googleblog.com/en/a2a-a-new-era-of-agent-interoperability/
- [13] Bai, H., & Scholl, B. (2022). *Edge computing and
  capability-oriented architecture*. CRC Press.
  https://www.routledge.com/Edge-Computing-and-Capability-Oriented-Architecture/Bai-Scholl/p/book/9781032046723
- [14] Kephart, J. O., & Chess, D. M. (2003). The vision of
  autonomic computing. *Computer, 36*(1), 41–50.
  https://doi.org/10.1109/MC.2003.1160055
- [15] Liker, J. K. (2004). *The Toyota way: 14 management
  principles from the world's greatest manufacturer*.
  McGraw-Hill.
- [16] Poppendieck, M., & Poppendieck, T. (2003).
  *Lean software development: An agile toolkit*.
  Addison-Wesley Professional.
- [17] Mintzberg, H. (1980). Structure in 5's: A synthesis of the research on organization design. Management Science, 26(3), 322–341. https://ics.uci.edu/~corps/phaseii/Mintzberg-StructureIn5s-MgmtSci.pdf
- [18] Department of the Army. (2012). Mission Command. Army Doctrine Publication ADP 6-0. Washington, DC: Headquarters, Department of the Army. 
- [19] Conway, M. E. (1968). How do committees invent? Datamation, 14(4), 28–31. https://www.melconway.com/Home/Committees_Paper.html
- [20] World Health Organization. (2009). WHO Guidelines for Safe Surgery 2009: Safe Surgery Saves Lives. Geneva: World Health Organization.
- [21] Haynes, A. B., et al. (2009). A surgical safety checklist to reduce morbidity and mortality in a global population. New England Journal of Medicine, 360(5), 491–499. https://doi.org/10.1056/NEJMsa0810119.
- [22] Bechky, B. A. (2006). Gaffers, gofers, and grips: Role-based coordination in temporary organizations. Organization Science, 17(1), 3–21. https://doi.org/10.1287/orsc.1050.0149.