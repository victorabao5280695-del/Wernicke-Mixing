# Anchoring Meaning, Controlling Linguistic Realization: Healthy-Control Mixing for Wernicke-Associated Transcript Generation

Can adding healthy-control examples improve generation under a Wernicke-associated condition? On held-out speakers, replacing 20% of the W training examples with H examples raised W BERTScore F1 from **0.779 to 0.822** on LLaMA 3 8B. The LoRA training budget stayed fixed.

## One question, two responses

For each interviewer turn, the model generates one response under the healthy-control corpus label (H) and another under the Wernicke-associated label (W). Comparing each response with its reference measures fidelity. Comparing the two outputs with each other shows how much content survives the change in condition.

![Five-seed reference similarity, response classifier confusion matrix and tests for reliance on surface cues](fig_confirmatory_diagnostics.png)

## How much H data helps?

Ratios give **W:H** training counts. The test split holds out entire participants. Scores are participant-level means, averaged across five seeds for adapted models.

| LLaMA 3 8B | H BERTScore F1 | W BERTScore F1 | Paired content F1 | Condition Δ logit |
|:--|--:|--:|--:|--:|
| Base model | 0.831 | 0.768 | 0.842 | 0.061 |
| W-only LoRA | 0.794 | 0.779 | 0.788 | 0.314 |
| Mix 1:1 | 0.825 | 0.814 | 0.815 | 0.382 |
| **Mix 4:1** | 0.829 | **0.822** | 0.826 | **0.421** |
| Mix 8:1 | 0.817 | 0.818 | 0.820 | 0.405 |

The base model has the highest content overlap but changes little when the label switches. A frozen classifier measures that shift from the responses alone. Among the three mixtures, 4:1 gives the largest mean shift and the highest mean W BERTScore. Its W BERTScore advantage over 8:1 is just 0.004.

Paired content F1 measures overlap in lemmatized content words. Two responses can share these words while reversing who did what.

## Does the result carry across models?

Compared with W-only training, the 4:1 mixture also improves W BERTScore on Qwen3.5-9B (+0.056) and Ministral-8B (+0.068).

![Content preservation versus condition separation and gains from mixing across three model families](fig_tradeoff_and_backbones.png)

## Data and scope

H and W identify corpus streams. Generated responses are synthetic research examples and cannot support clinical diagnosis or treatment decisions. This repository presents aggregate results only. Access to the underlying transcripts remains subject to AphasiaBank permissions.
