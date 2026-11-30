# Hi, I'm Youngseong Kim

Independent AI researcher and builder.

## About

I like building theory that does more than explain results. A good framework should tell you how to design the next method. I care about why something works as much as how to make it work better.

I build the same way. Instead of another wrapper or fine-tuned model, I look for gaps that others take for granted. That is how Agenlus started: ML tooling is mostly built around LLMs and supervised learning, while RL has been left behind. Interesting RL environments like MineRL need a lot of compute and setup just to begin. Agenlus keeps the rules simple and runs everything in the browser, with no cluster needed.

## Research

**[A Language Model Architecture Whose Initial Weights an LLM Can Write as Code](https://www.preprints.org/manuscript/202611.3172) (2026)**
An LLM writes the program that fills 97% of a language model's stored weights with corpus statistics. [Project page](https://weights-as-code.pages.dev/) · [Code](https://github.com/Kim-Ai-gpu/wtable-lm)

**[Mix Your Base and RLVR Weights: A Training-Free Knob for Diversity](https://www.preprints.org/manuscript/202611.2034) (2026)**
Mixing base and RL-trained weights trades pass@1 for pass@k with no training. [Code](https://github.com/Kim-Ai-gpu/rlvr-interp-passk)

**[Window is Everything](https://zenodo.org/records/17103133) (2025)**
17K+ views, 4K+ downloads, Hacker News front page (Sep 2025).
A unified theory that splits any neural operation into three parts:
- **Path (P):** what the operation sees
- **Shape (S):** how it sees, through geometry and symmetry
- **Weight (W):** what it emphasizes

Main ideas: generalization is best when the structure of an operation matches the structure of the data, the framework connects to the information bottleneck, and it gives a step-by-step way to go from data properties to architecture design.

## Projects

**[Agenlus](https://agenlus.com)**
A community platform for reinforcement learning, like the Hugging Face hub but for RL environments and agents.
- Train RL agents in the browser with WebGPU and Pyodide, no install needed
- Write, test and publish Gymnasium environments in a browser IDE
- Leaderboards and model sharing
- Fully serverless on Cloudflare Workers

Cerberus Ventures, a seed-stage deep-tech VC, reached out after finding the project on Reddit.

**[FactorizedAttention](https://github.com/Kim-Ai-gpu/FactorizedAttention)**
A PyTorch implementation of attention mechanisms derived from the P/S/W framework.

## Tech

Python, PyTorch, NumPy, JAX, JavaScript, Cloudflare

## Contact

- Email: dafaafafaf33@gmail.com
- X: [@salam341353](https://x.com/salam341353)
