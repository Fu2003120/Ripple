# Ripple: Exposing Backdoor Poisoning Risks from Generalization in Reinforcement Learning from Human Feedback

> **Code release:** We are preparing the code for public release. This repository currently contains the project overview and citation.

## Overview

Does a language model retain a learned preference when a single token in a prompt changes? We study what happens when the replacement token is nearby in the model’s embedding space. In our experiments, models preserved their preferences more often after direct preference optimization (DPO) than after supervised fine-tuning (SFT), and most often after reinforcement learning from human feedback (RLHF).

Ripple shows why this matters for safety. A backdoor associated with one token can also affect prompts containing neighboring tokens that were never used in the poisoned examples. The three defenses we evaluated reduced this effect, but none brought it down to the level of the clean model. These results suggest that safety evaluations should test beyond the original trigger.
