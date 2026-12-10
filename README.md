## Matías Soto Mejías

AI engineer and researcher in Santiago, Chile. I build multi-agent systems and computer vision for production, and I do research on robots that learn to walk on rough terrain. MSc in Computer Science, Universidad Andrés Bello.

[Website](https://matiassotomejias.com/en/) · [Google Scholar](https://scholar.google.com/citations?user=q4YGpYsAAAAJ) · [ORCID](https://orcid.org/0009-0006-3196-9692) · [LinkedIn](https://linkedin.com/in/matias-soto-mejias-3204412a2)

### Now

**Hybrid biped locomotion in MuJoCo**, the continuation of my MSc thesis. A base gait optimized with CMA-ES, corrected by a residual PPO policy. A teacher with a privileged height map is distilled with DAgger into a student that only has proprioception and a depth camera on its head. In version 0.2 the student completes 100 % of the episodes on the easiest terrain and 33 % on level 3, as well as the teacher, while the gait alone always falls. [Project page](https://matiassotomejias.com/en/projects/hybrid-locomotion/)

<img src="assets/khr-teacher-student.gif" alt="Version 0.2 on terrain level 1: the base gait alone falls, while the teacher and the student keep walking the KHR-3HV biped in MuJoCo" width="100%">

### Research interests

- Agents that plan and split tasks across several robots, with checks before acting
- Control that adapts to terrain and task: reinforcement learning with structure such as CPGs
- Multimodal perception (RGB, depth, thermal, proprioception) turned into representations for decisions

### Publications

- **Dynamic Environment Adaptation in Biped Robots: A Reinforcement Learning Approach.** IEEE Access, 2025. [doi](https://doi.org/10.1109/ACCESS.2025.3604236) · [summary](https://matiassotomejias.com/en/research/biped/)
- **Offline UAV Inspection with Audited LLM-Assisted Analytics.** Signals, 2026. [doi](https://doi.org/10.3390/signals7040079) · [summary](https://matiassotomejias.com/en/research/drone-inspection/)
- **Monocular Estimation of Grape Berry Size (Caliber) Distributions.** Applied Sciences, 2026. [doi](https://doi.org/10.3390/app16126225) · [summary](https://matiassotomejias.com/en/research/grape-caliber/)
- **Mixture of LSTM Experts for Sales Prediction with Diverse Features.** CIARP, Springer, 2024. [doi](https://doi.org/10.1007/978-3-031-76604-6_19)

### Work

Most of my code lives in private repositories under NDA: a multi-agent system for a bank on AWS AgentCore, a WhatsApp sales agent on Azure, and multimodal pipelines (thermal, RGB and 3D). The architecture of each is on [my website](https://matiassotomejias.com/en/#proyectos).

**Stack:** Python, PyTorch, Stable-Baselines3, MuJoCo, Webots, FastAPI, Docker, ONNX Runtime, TensorRT, MCP, AWS, Azure, TypeScript.
