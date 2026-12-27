# Experimental Comparison of CTC and RNN-T

A controlled comparison of a pretrained CTC model and a pretrained RNN-T model for English speech recognition, using greedy decoding.

**Author:** Ahmed B. Jaafar

## Setup

| Item | Setting |
|---|---|
| Dataset | LibriSpeech test-clean, first 100 utterances sorted by utterance ID |
| CTC model | `nvidia/stt_en_fastconformer_ctc_large` (115.60M parameters) |
| RNN-T model | `nvidia/stt_en_fastconformer_transducer_large` (114.10M parameters) |
| Decoding | Greedy, no beam search, no external language model |
| Batch size | 1 |
| Hardware | Google Colab, Tesla T4 GPU |
| Software | Python 3.13.18, PyTorch 2.14.1, NeMo 3.1.0 |

## Results

| Metric | CTC | RNN-T |
|---|---|---|
| WER (%) | 1.75 | **1.62** |
| CER (%) | 0.56 | **0.40** |
| Average inference time (ms) | **34.97** | 51.00 |
| Real-time factor | **0.00388** | 0.00566 |

- CTC was faster. Most of the time difference comes from RNN-T decoding.
- RNN-T had three fewer word errors out of 2,346 words. The 95% confidence interval of the WER difference (−0.29 to 0.55 points) includes zero, so the accuracy difference is not conclusive.
- The 100 samples contain only two speakers, so the results may not generalize.

## Files

- `CTC_vs_RNNT.ipynb`: the full experiment
- `CTC_vs_RNNT_Report.docx`: the written report

## How to run

1. Open `CTC_vs_RNNT.ipynb` in Google Colab.
2. Select **Runtime > Change runtime type > T4 GPU**.
3. Run all cells in order. The notebook downloads the dataset and the models.

If Colab asks for a restart after the installation, restart and continue from Section 1.2. Timing values vary slightly between runs.

## Sources

- Dataset: [LibriSpeech ASR Corpus](https://www.openslr.org/12)
- Models: [FastConformer-CTC Large](https://huggingface.co/nvidia/stt_en_fastconformer_ctc_large) and [FastConformer-Transducer Large](https://huggingface.co/nvidia/stt_en_fastconformer_transducer_large), NVIDIA, CC-BY-4.0
