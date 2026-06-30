# Awesome-Agentic-Robot-Learning  [![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome) [![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-green.svg)](https://GitHub.com/Naereen/StrapDown.js/graphs/commit-activity) [![PR's Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat)](http://makeapullrequest.com)

**Basic Info.** This repo collects academic papers about **agentic robot learning** — using LLM / VLM **agents** (coding agents, planners, evaluators) as a closed loop that *proposes tasks, writes code-as-policy, runs rollouts, verifies outcomes, and self-improves* robot behavior with minimal human supervision. It is the agent-centric complement to end-to-end VLA policy learning: instead of one forward pass, an agent reasons, acts, and refines over many steps. Papers are categorized by topic. The papers with **real robot experiments** are preferred in this list. The papers with **open-sourced code** are added with a star🌟.

Feel free to pull a request for new papers/codes about agentic robot learning.

![Word Cloud](assets/wordcloud.png)

- [Awesome-Agentic-Robot-Learning](#awesome-agentic-robot-learning--)
  - [Coding Agents and Code-as-Policy](#coding-agents-and-code-as-policy)
  - [Agentic Self-Improvement, Play and Lifelong Learning](#agentic-self-improvement-play-and-lifelong-learning)
  - [Agentic Reward and Task / Curriculum Design](#agentic-reward-and-task--curriculum-design)
  - [Agentic Planning and Reasoning](#agentic-planning-and-reasoning)
  - [Generative Simulation and Environment Synthesis](#generative-simulation-and-environment-synthesis)
  - [Foundation-Model and VLM Agents for Embodiment](#foundation-model-and-vlm-agents-for-embodiment)
  - [Benchmarks and Surveys](#benchmarks-and-surveys)
- [Contact](#contact)

---

## Coding Agents and Code-as-Policy
> Agents that synthesize and execute code as the robot policy or controller, often improving it through multi-turn interaction with the environment.
- [website 2026](https://research.nvidia.com/labs/gear/aspire/), ASPIRE: Agentic Skill Programming through Iterative Robot Exploration, [website](https://research.nvidia.com/labs/gear/aspire/)
- [arXiv 2026.03](https://arxiv.org/abs/2603.22435), CaP-X: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation
- [arXiv 2026.03](https://arxiv.org/abs/2603.11558), RoboClaw: An Agentic Framework for Scalable Long-Horizon Robotic Tasks
- [arXiv 2026.03](https://arxiv.org/abs/2603.04466), Act-Observe-Rewrite: Multimodal Coding Agents as In-Context Policy Learners for Robot Manipulation
- [arXiv 2024.02](https://arxiv.org/abs/2402.16117), RoboCodeX: Multimodal Code Generation for Robotic Behavior Synthesis
- [arXiv 2023.06](https://arxiv.org/abs/2306.17840), Statler: State-Maintaining Language Models for Embodied Reasoning, [website](https://statler-lm.github.io/)
- [arXiv 2023.05](https://arxiv.org/abs/2305.16744), Demo2Code: From Summarizing Demonstrations to Synthesizing Code via Extended Chain-of-Thought
- [arXiv 2023.05](https://arxiv.org/abs/2305.11176), Instruct2Act: Mapping Multi-modality Instructions to Robotic Actions with Large Language Model
- 🌟 [arXiv 2022.09](https://arxiv.org/abs/2209.11302), ProgPrompt: Generating Situated Robot Task Plans using Large Language Models, [website](https://progprompt.github.io/)
- 🌟 [arXiv 2022.09](https://arxiv.org/abs/2209.07753), Code as Policies: Language Model Programs for Embodied Control, [website](https://code-as-policies.github.io/)

## Agentic Self-Improvement, Play and Lifelong Learning
> Agents that autonomously practice, evaluate themselves, diagnose failures, and accumulate reusable skills over time — turning real-world or simulated learning into an automated optimization loop.
- [website 2026](https://research.nvidia.com/labs/gear/aspire/), ASPIRE: Agentic Skill Programming through Iterative Robot Exploration, [website](https://research.nvidia.com/labs/gear/aspire/)
- 🌟 [arXiv 2026.06](https://arxiv.org/abs/2606.19419), RATs: Playful Agentic Robot Learning, [website](https://playful-rats.github.io/) / [code](https://github.com/Playful-RATs/rats)
- [website 2026](https://research.nvidia.com/labs/gear/enpire/), ENPIRE: Agentic Robot Policy Self-Improvement in the Real World
- [arXiv 2025.09](https://arxiv.org/abs/2509.15155), Self-Improving Embodied Foundation Models
- [arXiv 2025.03](https://arxiv.org/abs/2503.04280), Towards Autonomous Reinforcement Learning for Real-World Robotic Manipulation with Large Language Models
- [arXiv 2023.06](https://arxiv.org/abs/2306.11706), RoboCat: A Self-Improving Generalist Agent for Robotic Manipulation
- 🌟 [arXiv 2023.05](https://arxiv.org/abs/2305.16291), Voyager: An Open-Ended Embodied Agent with Large Language Models, [website](https://voyager.minedojo.org/) / [code](https://github.com/MineDojo/Voyager)

## Agentic Reward and Task / Curriculum Design
> Agents that author the learning signal itself — writing reward code, proposing tasks, and generating curricula for downstream RL.
- 🌟 [arXiv 2024.11](https://arxiv.org/abs/2411.01775), Eurekaverse: Environment Curriculum Generation via Large Language Models, [website](https://eureka-research.github.io/eurekaverse/)
- [arXiv 2024.10](https://arxiv.org/abs/2410.23022), ONI: Online Intrinsic Rewards for Decision Making Agents from Large Language Model Feedback
- 🌟 [arXiv 2024.06](https://arxiv.org/abs/2406.01967), DrEureka: Language Model Guided Sim-To-Real Transfer, [website](https://eureka-research.github.io/dr-eureka/)
- [arXiv 2025.02](https://arxiv.org/abs/2502.08643), A Real-to-Sim-to-Real Approach to Robotic Manipulation with VLM-Generated Iterative Keypoint Rewards
- 🌟 [arXiv 2023.10](https://arxiv.org/abs/2310.12931), Eureka: Human-Level Reward Design via Coding Large Language Models, [website](https://eureka-research.github.io/) / [code](https://github.com/eureka-research/Eureka)
- [arXiv 2023.09](https://arxiv.org/abs/2309.11489), Text2Reward: Reward Shaping with Language Models for Reinforcement Learning
- [arXiv 2023.06](https://arxiv.org/abs/2306.08647), Language to Rewards for Robotic Skill Synthesis, [website](https://language-to-reward.github.io/)

## Agentic Planning and Reasoning
> Agents that decompose long-horizon instructions, ground them in affordances/feedback, and orchestrate skills or solvers.
- [arXiv 2026.04](https://arxiv.org/abs/2604.02734), Aligning Progress and Feasibility: A Neuro-Symbolic Dual Memory Framework for Long-Horizon LLM Agents
- [arXiv 2024.09](https://arxiv.org/abs/2409.01652), ReKep: Spatio-Temporal Reasoning of Relational Keypoint Constraints for Robotic Manipulation, [website](https://rekep-robot.github.io/)
- [arXiv 2024.01](https://arxiv.org/abs/2401.12963), AutoRT: Embodied Foundation Models for Large Scale Orchestration of Robotic Agents, [website](https://auto-rt.github.io/)
- [arXiv 2023.04](https://arxiv.org/abs/2304.11477), LLM+P: Empowering Large Language Models with Optimal Planning Proficiency
- 🌟 [arXiv 2022.07](https://arxiv.org/abs/2207.05608), Inner Monologue: Embodied Reasoning through Planning with Language Models, [website](https://innermonologue.github.io/)
- 🌟 [arXiv 2022.04](https://arxiv.org/abs/2204.01691), Do As I Can, Not As I Say (SayCan): Grounding Language in Robotic Affordances, [website](https://say-can.github.io/)

## Generative Simulation and Environment Synthesis
> Agents that author the data engine — generating tasks, assets, scenes, and demonstrations in simulation to train downstream policies.
- [arXiv 2026.05](https://arxiv.org/abs/2605.14700), SR-Platform: An Agentic Pipeline for Natural Language-Driven Robot Simulation Environment Synthesis
- 🌟 [arXiv 2023.11](https://arxiv.org/abs/2311.01455), RoboGen: Towards Unleashing Infinite Data for Automated Robot Learning via Generative Simulation, [website](https://robogen-ai.github.io/) / [code](https://github.com/Genesis-Embodied-AI/RoboGen)
- [arXiv 2023.10](https://arxiv.org/abs/2310.18308), Gen2Sim: Scaling up Robot Learning in Simulation with Generative Models
- 🌟 [arXiv 2023.10](https://arxiv.org/abs/2310.01361), GenSim: Generating Robotic Simulation Tasks via Large Language Models, [code](https://github.com/liruiw/GenSim)
- 🌟 [arXiv 2023.07](https://arxiv.org/abs/2307.14535), Scaling Up and Distilling Down: Language-Guided Robot Skill Acquisition, [website](https://www.cs.columbia.edu/~huy/scalingup/)

## Foundation-Model and VLM Agents for Embodiment
> Turning pretrained VLMs/LLMs into embodied agents that perceive, decide, and act, often combined with online RL.
- [arXiv 2025.10](https://arxiv.org/abs/2510.12693), ERA: Transforming VLMs into Embodied Agents via Embodied Prior Learning and Online Reinforcement Learning

## Benchmarks and Surveys
- [arXiv 2026.01](https://arxiv.org/abs/2601.21570), EmboCoach-Bench: Benchmarking AI Agents on Developing Embodied Robots
- [arXiv 2024.04](https://arxiv.org/abs/2404.18201), What Foundation Models can Bring for Robot Learning in Manipulation: A Survey
- [arXiv 2024.02](https://arxiv.org/abs/2402.02385), A Survey on Robotics with Foundation Models: toward Embodied AI
- [arXiv 2023.12](https://arxiv.org/abs/2312.07843), Foundation Models in Robotics: Applications, Challenges, and the Future

---
# Contact
If you have questions/suggestions, or want to add a paper, feel free to open an issue or pull request.
