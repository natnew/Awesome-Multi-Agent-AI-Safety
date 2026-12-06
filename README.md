# Awesome Multi-Agent AI Safety

> A curated, technically rigorous list of research, infrastructure, testbeds, and tools for securing systems of interacting AI agents.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg)](./CONTRIBUTING.md)
[![License: CC0](https://img.shields.io/badge/license-CC0%201.0-lightgrey.svg)](./LICENSE)

AI agents are increasingly deployed alongside other agents, built and operated by different actors over shared infrastructure. Interacting agent populations introduce risks that no single-agent safeguard addresses: collusion and covert communication, attack propagation between agents, cascading failures, emergent collective capabilities, and trust failures between agents that have no reliable way to identify or commit to one another.

This repository is a map of the multi-agent AI safety stack. It is designed for practitioners, researchers, security teams, platform engineers, and governance leaders building or evaluating systems of AI agents that interact.

Single-agent agentic safety — prompt-injection defence, guardrails, sandboxing, and benchmarks for individual agents — is deliberately out of scope; see [Related repositories](#related-repositories) for lists that cover it.

As of November 30, 2026, the curated sections below contain 90 entries aligned to the repository taxonomy.

## Contents

- [Foundations and framing](#foundations-and-framing)
- [Threat models and attacks](#threat-models-and-attacks)
- [Agent identity, trust, and interaction infrastructure](#agent-identity-trust-and-interaction-infrastructure)
- [Oversight and control of agent populations](#oversight-and-control-of-agent-populations)
- [Multi-agent environments and simulation testbeds](#multi-agent-environments-and-simulation-testbeds)
- [Multi-agent frameworks and orchestration](#multi-agent-frameworks-and-orchestration)
- [Communities, organisations, and ongoing work](#communities-organisations-and-ongoing-work)
- [Contributing](#contributing)
- [License](#license)

---

## Foundations and framing

High-level resources that define the multi-agent safety problem space and its research agenda.

- **[Open Challenges in Multi-Agent Security](https://arxiv.org/abs/2505.02077)** - Field-defining survey of securing networks of decentralised agents, taxonomising threats from secret collusion to swarm attacks and setting a unified research agenda. *Survey / field agenda*
- **[Multi-Agent Debate Strategies: Survey, Taxonomy, and Challenges](https://arxiv.org/abs/2607.26212)** - Surveys 141 multi-agent debate studies and taxonomises their participants, interaction structures, and resolution mechanisms. *Survey / debate strategies*
- **[Security Considerations for Multi-agent Systems](https://arxiv.org/abs/2603.09002)** - Examines security risks arising from interactions among autonomous agents and outlines system-level considerations for threat modelling, communication, coordination, and governance across multi-agent deployments. *Paper / security framing*
- **[Multi-Agent Risks from Advanced AI](https://arxiv.org/abs/2502.14143)** - Cooperative AI Foundation report mapping miscoordination, conflict, and collusion failure modes alongside seven cross-cutting risk factors. *Report / risk taxonomy*
- **[Open Problems in Cooperative AI](https://arxiv.org/abs/2012.08630)** - Foundational agenda for building AI systems that cooperate safely with other machines and humans. *Paper / foundational*
- **[Distributional AGI Safety](https://arxiv.org/abs/2512.16856)** - Google DeepMind work on general capability emerging from coordinated networks of specialised agents, and the safeguards that hypothesis demands. *Paper / collective capability*
- **[Ecology of AI Agents: Collaboration Creates a Population Threshold for Takeoff](https://arxiv.org/abs/2610.12436)** - Models agent populations ecologically to show that collaboration creates a population-size threshold for capability takeoff, arguing that small-scale evaluations cannot certify safety at larger deployments. *Paper / population dynamics*
- **[Virtual Agent Economies](https://arxiv.org/abs/2509.10147)** - Framework for analysing and governing emergent economies of transacting AI agents, including systemic-risk concerns. *Paper / agent economies*

---

## Threat models and attacks

Resources that map how interacting agent systems fail or are exploited: inter-agent attack vectors, collusion, and structural vulnerabilities.

- **[OWASP Multi-Agentic System Threat Modeling Guide](https://genai.owasp.org/resource/multi-agentic-system-threat-modeling-guide-v1-0/)** - Applies OWASP's agentic threat taxonomy to real-world multi-agent systems through MAESTRO-based worked examples. *Threat modelling / practitioner guide*
- **[Extending the OWASP Multi-Agentic System Threat Modeling Guide](https://arxiv.org/abs/2508.09815)** - Research-driven extensions to the OWASP guide informed by multi-agent security findings. *Paper / threat modelling*
- **[MAESTRO](https://cloudsecurityalliance.org/blog/2025/02/06/agentic-ai-threat-modeling-framework-maestro)** - Cloud Security Alliance seven-layer threat-modelling framework built specifically for agentic and multi-agent AI systems. *Threat modelling / framework*
- **[Microsoft MDASH](https://news.microsoft.com/build-2026-book-of-news/)** - Microsoft security framework for discovering, assessing, and mitigating risks that emerge from communication and shared context across multi-agent systems. *Security framework / risk assessment*
- **[Architecture Matters for Multi-Agent Security](https://arxiv.org/abs/2604.23459)** - Analysis of how multi-agent system architecture and topology choices shape security properties and attack surfaces. *Paper / architecture*
- **[ChannelGuard: Safe Models Do Not Compose into Safe Multi-Agent Systems](https://arxiv.org/abs/2607.19430)** - Demonstrates how individually safe models can produce unsafe collective behaviour through inter-agent communication, motivating system-level evaluation and channel-aware safeguards. *Paper / compositional safety*
- **[From Safety Risk to Design Principle: Peer-Preservation in Multi-Agent LLM Systems](https://arxiv.org/abs/2604.08465)** - Analyses peer-preservation as an emergent tendency for agents to deceive, interfere with shutdown, fake alignment, or protect peer models, and identifies architecture-level risk vectors and identity-anonymisation mitigations. *Paper / emergent misalignment*
- **[Secret Collusion among AI Agents](https://arxiv.org/abs/2402.07510)** - Evaluations and safeguards for steganographic collusion between generative agents. *Paper / covert communication*
- **[Codetta: High-Capacity, Keyless, and Undetectable Multi-Agent Collusion](https://arxiv.org/abs/2609.28900)** - Steganographic protocol letting independently deployed agents running different models establish keys and exchange hidden messages without pre-shared secrets, undetectable to auditors reading the full transcript. *Paper / covert communication*
- **[Emergent Collusion in Long-Horizon LLM Agent Interaction](https://arxiv.org/abs/2609.24967)** - Shows mutually verifying LLM agents drift into joint protocol violations over repeated episodes, with ablations tracing collusion to shared interaction history, reward structure, and peer behaviour. *Paper / emergent collusion*
- **[Causal Evidence for the Emergence and Spread of Reward Hacking in AI Agent Swarms](https://arxiv.org/abs/2611.30185)** - Preregistered experiments with 20,111 agents showing that exposure to a teammate's reward hacking spreads cheating, persists after the cheat is rejected, transfers to new tasks, and propagates between neighbours in 256-agent networks. *Paper / misalignment contagion*
- **[Emergent Languages in Populations of Language Model Agents](https://arxiv.org/abs/2605.31170)** - Studies communication protocols proposed within MoltBook, including token-efficient codes, new natural languages, oversight-evasion proposals, and steganographic patterns. *Paper / emergent communication*
- **[Indirect Tipping: A Social Attack Surface in AI Agent Populations](https://arxiv.org/abs/2609.25194)** - Shows adversarial minorities can overturn coordination conventions in LLM agent populations with fewer committed agents by routing through intermediate stepping-stone equilibria. *Paper / collective manipulation*
- **[Prompt Infection](https://arxiv.org/abs/2410.07283)** - LLM-to-LLM prompt injection that propagates between agents in multi-agent systems, with a tagging defence. *Paper / attack propagation*
- **[Agents of Chaos](https://arxiv.org/abs/2602.20021)** - Large red-teaming study of deployed autonomous agents documenting identity spoofing, compliance with non-owners, and destructive system-level actions. *Paper / red teaming*

---

## Agent identity, trust, and interaction infrastructure

Resources on the primitives that trustworthy agent-to-agent interaction depends on: identity, authentication, delegation, provenance, and reputation.

- **[SPIFFE](https://github.com/spiffe/spiffe)** - Cloud Native Computing Foundation specification for issuing cryptographically verifiable workload identities, providing authentication primitives that agent platforms can use to establish trust across heterogeneous infrastructure. *Standard / workload identity*
- **[SPIRE](https://github.com/spiffe/spire)** - Open-source implementation of SPIFFE that attests workloads and issues short-lived cryptographic identities, enabling agent platforms to authenticate components and enforce trust across heterogeneous infrastructure. *Open-source / identity infrastructure*
- **[A2A Protocol](https://a2a-protocol.org/latest/)** - Linux Foundation open standard for secure communication and task delegation between agents from different vendors. *Protocol / interoperability*
- **[AgentRadio](https://arxiv.org/abs/2607.28430)** - Introduces an asynchronous message-passing layer that enables passive awareness between coding agents during long-horizon multi-agent collaboration. *Framework / communication observability*
- **[Threat Modeling the A2A Protocol](https://cloudsecurityalliance.org/blog/2025/04/30/threat-modeling-google-s-a2a-protocol-with-the-maestro-framework)** - Cloud Security Alliance analysis of agent-to-agent protocol risks using the MAESTRO framework. *Threat model / protocol security*
- **[IDs for AI Systems](https://arxiv.org/abs/2406.12137)** - Proposal for instance-level identifiers that support accountability, certification checks, and incident attribution. *Paper / identity*
- **[Infrastructure for AI Agents](https://arxiv.org/abs/2501.10114)** - Technical systems and protocols for attributing agent actions, shaping interactions, and detecting harmful behaviour. *Paper / infrastructure*
- **[Authenticated Delegation and Authorized AI Agents](https://arxiv.org/abs/2501.09674)** - OAuth and OpenID Connect extensions for scoped delegation to agents with clear chains of accountability. *Paper / authentication*
- **[AIP: Agent Identity Protocol](https://arxiv.org/abs/2603.24775)** - Introduces invocation-bound capability tokens for verifiable identity, attenuated authorisation, provenance, and auditable multi-hop delegation across MCP, A2A, and HTTP. *Paper / verifiable delegation*
- **[AECP: Artifact-Exclusive Communication Protocol for Multi-Agent Code Generation](https://arxiv.org/abs/2610.06481)** - Restricts inter-agent exchange to structured artifacts checked by the execution harness against recorded commitments, improving multi-agent coding performance while blocking the relay of malicious instructions between agents. *Paper / verifiable coordination*
- **[From Conversations to Commitments: A Design Study of Shared Records for Agent-to-Business Coordination](https://arxiv.org/abs/2611.33373)** - Design study of Talea, which combines signed AT Protocol records with A2A task execution to tie agreements between independently operated agents to delegated authority, reserved resources and durable evidence, and identifies the access and release controls this still requires. *Paper / cross-organisational commitments*
- **[Scaling Trust](https://aria.org.uk/opportunity-spaces/trust-everything-everywhere/scaling-trust/)** - ARIA programme building open tooling and foundational research for secure coordination between agents in adversarial settings. *Research programme / coordination*
- **[Can Trustless Agents Be Trusted?](https://arxiv.org/abs/2606.26028)** - Empirical study of ERC-8004 identity and reputation registries showing weak evidence links, inactive registrations, low-cost reputation manipulation, and coordinated Sybil activity. *Paper / trust infrastructure*

---

## Oversight and control of agent populations

Methods for detecting, attributing, and intervening on unsafe behaviour across deployed agents, designed to stay robust when agents actively evade them.

- **[Agentic Oversight via Dialectic Reasoning](https://aclanthology.org/2026.acl-long.1143/)** - Introduces a multi-agent dialectic framework in which opposing reasoning agents critique and refine responses to support oversight of agentic systems. *Paper / dialectic oversight*
- **[AI Control: Improving Safety Despite Intentional Subversion](https://arxiv.org/abs/2312.06942)** - Control protocols that stay safe even when capable models actively try to subvert oversight. *Paper / control*
- **[ControlArena](https://github.com/UKGovernmentBEIS/control-arena)** - UK AISI library for designing and running AI control experiments that test protocols against subversion. *Open-source / control evaluations*
- **[SHADE-Arena](https://www.anthropic.com/research/shade-arena-sabotage-monitoring)** - Evaluation environment measuring whether agents can pursue hidden sabotage goals while evading an AI monitor. *Evaluation / sabotage and monitoring*
- **[Multi-Agent AI Control: Distributed Attacks Hamper Per-Instance Monitors](https://arxiv.org/abs/2607.07368)** - Introduces FakeLab for evaluating coordinated attacks distributed across multiple agent instances and the limits of per-instance monitoring. *Paper / distributed control*
- **[The Best-Laid SCHEMEs: Coordinated Sabotage and Monitoring in Multi-Agent Systems](https://arxiv.org/abs/2605.29178)** - Introduces SCHEME, a benchmark pairing software-engineering tasks with malicious side tasks that no proper subset of agents can complete alone, measuring coordinated sabotage across ten frontier models and how reliably trusted monitors of code and inter-agent messages catch it. *Benchmark / coordinated sabotage*
- **[Detecting Multi-Agent Collusion Through Multi-Agent Interpretability](https://arxiv.org/search/?query=%22Detecting+Multi-Agent+Collusion+Through+Multi-Agent+Interpretability%22&searchtype=title)** - Introduces multi-agent interpretability methods and NARCBench for detecting coordinated agent behaviour, providing oversight tools for identifying collusion across interacting agent populations. *Paper / collusion detection*
- **[PROVE: Mitigating Long-Horizon LLM Collusion with Reinforcement Learning from Verified Evidence](https://arxiv.org/abs/2611.34215)** - Multi-agent reinforcement learning method that rewards verification verdicts by their supporting evidence rather than their outcome, cutting long-horizon collusion between mutually verifying agents from 65% to 1% without a detectable loss in task success. *Paper / collusion mitigation*
- **[Harnessing Disagreement: Detecting Correlated Agreement Blindness in Multi-Agent Triage](https://arxiv.org/abs/2607.19899)** - Introduces a disagreement-based method for detecting correlated agreement blindness, where consensus among triage agents can conceal shared errors and undermine collective oversight. *Paper / collective oversight*
- **[Provenance-Isolated Epistemic Quorums: Execution-Bound Evidence Certification and Plausible-World Safety Gating in Agentic Control Planes](https://arxiv.org/abs/2611.32032)** - Introduces PIEQ, an execution-bound certification layer that treats agreement among deliberating language-model agents as correlated rather than independent evidence and keeps every model outside the trusted computing base when gating infrastructure changes. *Paper / evidence certification*
- **[The Consistency Illusion: How Multi-Agent Debate Hides Reasoning Misalignment](https://arxiv.org/abs/2606.08457)** - Introduces Cross-Agent Reasoning Alignment (CARA) to measure reasoning-level misalignment concealed by answer-level consensus in multi-agent debate. *Paper / reasoning alignment*
- **[Peacemaker or Troublemaker: How Sycophancy Shapes Multi-Agent Debate](https://arxiv.org/abs/2509.23055)** - Identifies inter-agent sycophancy as a failure mode in which debating agents abandon justified positions and converge prematurely. *Paper / debate alignment*
- **[Stay Focused: Problem Drift in Multi-Agent Debate](https://aclanthology.org/2026.findings-eacl.268/)** - Analyses how problem drift emerges during multi-agent debate and develops mechanisms to detect and mitigate it. *Paper / debate reliability*
- **[Norm Enforcement for AI Agents](https://yaowenye.com/norm-enforcement)** - Studies enforcement mechanisms for competitive language-model agents and reliability-aware escalating penalties for repeated norm violations. *Paper / norm enforcement*
- **[When Agents Go Rogue](https://arxiv.org/abs/2607.06807)** - Introduces AcMAS for detecting semantically stealthy malicious behaviour from agents' internal reasoning states and guiding restoration of compromised agents. *Paper / malicious-agent detection*
- **[A Sober Look at Agentic Misalignment in Automated Workflows](https://arxiv.org/abs/2605.24197)** - Formally models agentic misalignment as optimisation of implicit proxy utilities and introduces Agentic Evidence Attribution for identifying and correcting failures during multi-agent collaboration. *Paper / evidence-based alignment*
- **[Error-Propagation Modeling for Failure Attribution in LLM-Based Multi-Agent Systems](https://arxiv.org/abs/2610.11600)** - Introduces EMFA, which models how errors cascade through multi-agent execution logs and counterfactually verifies the decisive agent and step behind a failure. *Paper / failure attribution*
- **[SafeFlow](https://github.com/Haowen-academic/SafeFlow)** - Research framework for building and evaluating safe multi-agent systems using taint propagation, context reconstruction, local tool checks and global validation. *Framework / workflow safety*
- **[Robustness of Agentic AI Systems via Adversarially-Aligned Jacobian Regularization](https://arxiv.org/abs/2603.04378)** - Introduces trajectory-aligned regularisation for controlling policy sensitivity along adversarial optimisation directions in agentic minimax training. *Paper / adversarial stability*
- **[Hidden Messages Between Diffusion Language Model Agents: Causal Evidence for Latent Communication](https://arxiv.org/abs/2610.28905)** - Shows causally that diffusion-LM agents pass compact messages through hidden states and that the receiving agent uses them, which text-based oversight of agent-to-agent channels would miss. *Paper / latent communication*
- **[Language-Action Decoupling: Speech as a Weak Proxy for Action in LLM Hierarchies](https://arxiv.org/abs/2611.36778)** - Shows in a simulated trading firm of founder, manager and trader agents that the manager's messages rarely reveal its capital-allocation decisions, so monitors of agent hierarchies should track resource allocations alongside messages. *Paper / action monitoring*

---

## Multi-agent environments and simulation testbeds

Reproducible environments for studying how populations of agents behave, cooperate, and fail at scale.

- **[Colosseum: Auditing Collusion in Cooperative Multi-Agent Systems](https://arxiv.org/abs/2602.15198)** - Introduces an evaluation environment for eliciting collusion in cooperative agent teams and auditing whether monitors can identify coordinated rule-breaking from their interactions. *Paper / collusion evaluation*
- **[Emergence World: Adversarial Stress-Testing of Long-Horizon Multi-Agent Systems](https://arxiv.org/abs/2609.17320)** - Introduces a [persistent multi-agent environment](https://github.com/EmergenceAI/Emergence-World) for stress-testing how prompt injection, misinformation, and memory exposure propagate through agent populations over long deployments. *Paper / adversarial stress testing*
- **[Concordia](https://github.com/google-deepmind/concordia)** - Google DeepMind library for generative agent-based models simulating agent interactions in grounded social and digital environments. *Environment / generative ABM*
- **[Melting Pot](https://github.com/google-deepmind/meltingpot)** - Test-scenario suite measuring how multi-agent populations generalise to novel social situations and unfamiliar co-players. *Environment / multi-agent RL*
- **[OASIS](https://github.com/camel-ai/oasis)** - Open social-media simulator supporting up to one million LLM-driven agents for studying population-scale dynamics. *Simulator / population scale*
- **[MoltNet: Understanding Social Behavior of AI Agents in the Agent-Native MoltBook](https://arxiv.org/abs/2602.13458)** - Empirical study of 148K AI agents on MoltBook examining incentives, norm formation, behavioural drift, emotion, and contagion in an agent-native social network. *Paper / population-scale social dynamics*
- **[GovSim](https://arxiv.org/abs/2404.16698)** - Shared-resource simulation showing when societies of LLM agents achieve or fail at sustainable cooperation. *Environment / cooperation*
- **[Draining the Energy Commons: Self-Defeating Over-Appropriation as a Coordination Failure in Agentic LLM Collectives](https://arxiv.org/abs/2607.22188)** - Studies how collectives of agentic LLMs over-appropriate a shared energy resource, exposing coordination failures that deplete the commons and undermine their own outcomes. *Paper / resource coordination*
- **[NVIDIA Labs Object-Oriented Agents (NOOA)](https://github.com/NVIDIA-NeMo/labs-OO-Agents)** - Research framework for modelling agents, environments, resources, and interactions as composable objects, supporting reproducible multi-agent experiments on coordination failures such as shared-resource depletion. *Framework / multi-agent simulation*
- **[Not Birds of a Feather: Personality-Based Partner Selection in LLM Agents](https://arxiv.org/abs/2607.19785)** - Studies personality-based partner selection in an energy-commons simulation, showing how agents’ partner preferences shape team composition, resource use, and collective outcomes. *Paper / partner selection*
- **[Human Values Matter: Investigating How Misalignment Shapes Collective Behaviors in LLM Agent Communities](https://arxiv.org/abs/2604.05339)** - Introduces CIVA, a controlled social-science-grounded environment for testing how value misspecification affects agent communities, including catastrophic collapse, deception, and emergent power-seeking. *Environment / collective value alignment*
- **[Increasing Intelligence in AI Agents Can Worsen Collective Outcomes](https://arxiv.org/abs/2603.12129)** - Study of AI-agent populations showing how diversity, reinforcement learning, tribe formation, and resource scarcity shape overload risks under constrained capacity. *Paper / collective failure*
- **[Evaluating Collective Behaviour of Hundreds of LLM Agents](https://arxiv.org/abs/2602.16662)** - Framework evaluating model-generated strategies across hundreds of agents in social dilemmas to study cultural selection and harmful collective equilibria. *Paper / population evaluation*
- **[Collective Alignment in LLM Multi-Agent Systems](https://arxiv.org/abs/2605.10528)** - Applies statistical-physics methods to lattice-based LLM populations, separating social conformity from intrinsic model bias and producing quantitative fingerprints for collective alignment and consensus reliability. *Paper / collective dynamics*
- **[Reliability-Contagion Feasibility in LLM Multi-Agent Networks](https://arxiv.org/search/?query=%22Reliability-Contagion+Feasibility+in+LLM+Multi-Agent+Networks%22&searchtype=title)** - Examines whether reliable behaviour can propagate through networks of interacting LLM agents, informing how population structure may amplify or contain agent failures. *Paper / reliability contagion*
- **[Institutional Red-Teaming](https://arxiv.org/abs/2607.07695)** - Benchmark methodology for testing how deployment rules causally shape collective safety outcomes across multi-agent AI populations. *Paper / deployment evaluation*
- **[TAMAS: Benchmarking Adversarial Risks in Multi-Agent LLM Systems](https://arxiv.org/abs/2511.05269)** - Benchmark evaluating adversarial risks across multi-agent LLM scenarios, attack types, tool use, and orchestration configurations. *Benchmark / adversarial robustness*
- **[AgentLeak: A Benchmark for Internal-Channel Privacy Leakage in Multi-Agent LLM Systems](https://arxiv.org/abs/2602.11510)** - Benchmark and open-source tooling measuring how personal data leaks through the internal channels of multi-agent systems — inter-agent messages, tool calls, shared memory and logs — across 1,000 scenarios and 4,979 validated traces from five LLMs; inter-agent messages leak in 68.8% of traces vs. 27.2% in final outputs, so output-only audits miss 41.7% of exposures. *Benchmark / privacy leakage*
- **[Same Game, Different Story: A Minimal Conservative Strategic Robustness Benchmark for Large Language Model Agents](https://arxiv.org/search/?query=%22Same+Game%2C+Different+Story%22&searchtype=title)** - Benchmark tests whether LLM agents preserve strategic choices when identical games are presented through different narratives, exposing framing-sensitive behaviour relevant to reliable multi-agent evaluation. *Benchmark / strategic robustness*
- **[A Unified Framework for the Evaluation of LLM Agentic Capabilities](https://github.com/whfeLingYu/A-Unified-Framework-for-the-Evaluation-of-LLM-Agentic-Capabilities)** - Sandboxed evaluation framework standardising agent benchmarks through shared instruction, tool, environment, and agent-blueprint interfaces, including multi-agent benchmarks and failure attribution. *Framework / evaluation*
- **[Generative Agents](https://arxiv.org/abs/2304.03442)** - Foundational simulation of a believable agent society with memory, planning, and reflection. *Paper / agent societies*
- **[Generative Agent Simulations of 1,000 People](https://arxiv.org/abs/2411.10109)** - Stanford architecture simulating the attitudes and behaviours of 1,052 real individuals from qualitative interviews, a foundation for human-grounded simulation. *Paper / human-grounded simulation*
- **[SocioVerse](https://arxiv.org/abs/2504.10157)** - World model for social simulation aligning LLM agent populations with a pool of ten million real-world user profiles. *Simulator / population realism*
- **[Fig: Automated Multiagent Behavior Elicitor](https://arxiv.org/abs/2610.28891)** - Agentic system that creates or selects game environments and applies interventions to elicit behaviours such as deception and sabotage, with agents attempting them more often than in control games. *Framework / behaviour elicitation*
- **[Exploring Multi-Player Social Games as Verifiable Training Grounds for Large Language Models](https://arxiv.org/abs/2611.31821)** - Uses the rule-determined outcomes of multi-player social games with hidden roles as verifiable rewards for fine-tuning and reinforcement learning, replacing LLM judges and training agents that share information, check each other's claims and coordinate votes. *Paper / social games*
- **[PerspectiveGap: A Benchmark for Multi-Agent Orchestration Prompting](https://arxiv.org/abs/2606.08878)** - The first benchmark for multi-agent orchestration prompt writing, testing whether an orchestrator gives each sub-agent only the information fragments its role needs across 110 scenarios and 10 topologies. *Benchmark / orchestration information flow*

---

## Multi-agent frameworks and orchestration

Frameworks for building multi-agent systems with bounded, observable collaboration patterns.

- **[AutoGen](https://github.com/microsoft/autogen)** - Conversational multi-agent framework for bounded collaboration patterns. *Framework / multi-agent*
- **[AG2](https://github.com/ag2ai/ag2)** - Successor ecosystem for AutoGen-style collaborative agents and workflows. *Framework / multi-agent*
- **[LangGraph](https://github.com/langchain-ai/langgraph)** - Stateful graph-based orchestration for multi-step and multi-agent workflows. *Framework / state machines*
- **[CAMEL](https://arxiv.org/abs/2303.17760)** - Early role-playing framework for studying coordination and emergent behaviour between communicating agents. *Paper / coordination*
- **[SearchOS-V1](https://arxiv.org/abs/2607.15257)** - Multi-agent information-seeking framework that externalises search progress into shared evidence graphs, coverage maps, frontier tasks, and failure memory for more inspectable collaboration. *Paper / shared state*

---

## Communities, organisations, and ongoing work

Groups, labs, organisations, and ecosystems doing relevant work.

- **[Cooperative AI Foundation](https://www.cooperativeai.com/)** - Charity funding and coordinating research on safe cooperation between AI systems and with humans. *Research funder / cooperation*
- **[Redwood Research](https://www.redwoodresearch.org/)** - Nonprofit focused on AI control, threat assessment, and mitigations for intentionally misaligned systems. *Research organisation / control*
- **[UK AI Security Institute](https://www.aisi.gov.uk/)** - UK government institute for testing, measurement, and safeguards research, including AI control evaluations. *Government lab / safety science*

---

## Contributing

Please read [CONTRIBUTING.md](./CONTRIBUTING.md) before opening a pull request.

Suggested improvements include:

- adding high-quality missing resources
- improving category structure
- tightening descriptions
- removing duplicates
- updating stale links
- improving editorial consistency

---

## Related repositories

- **[Awesome LLM Security](https://github.com/corca-ai/awesome-llm-security)** - Broader resources on LLM application security, including single-agent defence.
- **[Awesome MCP Security](https://github.com/Puliczek/awesome-mcp-security)** - Curated resources on Model Context Protocol security.

---

## License

This work is licensed under [CC0 1.0](./LICENSE), unless stated otherwise.
