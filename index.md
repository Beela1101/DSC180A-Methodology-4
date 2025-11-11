---
title: DSC 180A – Methodology 4
---

**Name & Email**  
Bella Wang — yuw170@ucsd.edu

**Section & Mentor**  
A08, Zhiting Hu

**1. What is the most interesting topic covered in your domain this quarter?**  
GUI agents for real apps are the most interesting to me. They combine perception, grounding, and long-horizon planning . I’m especially intrigued by (1) how to encode intermediate progress so agents don’t stall, (2) how to represent state beyond pixels, and (3) how to evaluate reasoning quality beyond a single success/fail bit. The interplay between planning and grounding makes this area feel like a mini-ecosystem of vision, language, and RL.

**2. Describe a potential investigation you would like to pursue for your Quarter 2 Project.**  
I want to study **dense-reward RL for multi-run GUI tasks** using real app/web screens. Concretely, I’ll compare a simple behavioral-cloning baseline with an offline/online RL approach that uses intermediate rewards such as pointer-to-target proximity, OCR/text-match overlap, and penalties for invalid/looping actions. I’ll log trajectories and measure sample efficiency and generalization across tasks. 

**3. What is a potential change you’d make to the approach taken in your current Quarter 1 Project?**  
I would narrow the scope and define **crisper success criteria** earlier. Specifically: (a) lock in 5–10 representative tasks with unambiguous end conditions; (b) predefine metrics; (c) write the proposal like a mini-experiment plan—baselines, ablations, risk, and mitigation.

**4. What other techniques would you be interested in using in your project?**  
Docker + conda for stable envs; Hydra for configs; simple CI for eval scripts.  
