# Local LLM VRAM & Offload Guide Chart (December 8, 2026)

### Baseline Settings & Assumptions:
- Context Length: 8K
- KV Cache: Q8
- Batch Size: 512
- System RAM Offload: Assumes up to 4GB of free system RAM available for layer offloading (not 4GB of total system RAM). For example, a 16GB Windows PC typically uses 6-8GB at idle or under light loads, leaving plenty of headroom (Linux often uses even less).
- Use Case Split: Gemma 4 is recommended for general tasks, while Qwen and Inkling are recommended for coding.

---
### Model Recommendations by GPU VRAM

#### 4GB:
- Gemma 4 E2B IT (Q4_K_M, Q4_K_XL)
- Qwen 3.5 2B (Q8_0)
#### 6GB:
- Gemma 4 E4B IT (IQ4_XS)
- Qwen 3.5 4B (Q6_K_M)
#### 8GB:
- Gemma 4 E4B IT (Q4_K_M, Q4_K_XL)
- Qwen 3.5 9B (Q4_K_M, Q4_K_XL)
#### 10GB:
- Gemma 4 12B IT (Q4_K_M, Google's QAT 4-bit / Q4_K_XL)
- Qwen 3.5 9B (Q5_K_M, Q5_K_XL, Q6_K)
#### 12GB:
- Gemma 4 12B IT (Q5_K_M, Google's QAT 4-bit / UD-Q4_K_XL)
- Qwen 3.5 9B (Q6_K, Q6_K_XL, Q8_0)
#### 16GB:
- Gemma 4 12B IT (Q6_K, Q6_K_XL)
- Gemma 4 26B A4B IT (IQ4_XS - requires memory offload)
- Gemma 4 31B IT (IQ3_S - potential memory offload)
- Qwen 3.5 9B (Q8_0)
#### 20GB:
- Gemma 4 26B A4B IT (Q4_K_M, Q4_K_XL)
- Gemma 4 31B IT (IQ4_XS, Google's QAT 4-bit / Q4_K_XL)
- Qwen 3.6 35B A3B (IQ4_XS)
- Inkling 2 Mini (Q4_K_M, Q4_K_XL)
- Qwen 3.8 27B (Q4_K_M, Q4_K_XL)
#### 24GB:
- Gemma 4 26B A4B IT (Q6_K, Q8_0)
- Gemma 4 31B IT (Q4_K_M, Google's QAT 4-bit / Q4_K_XL)
- Qwen 3.6 35B A3B (Q4_K_M)
- Inkling 2 Mini (Q5_K_M)
- Qwen 3.8 27B (Q4_K_M, Q4_K_XL)
#### 32GB:
- Gemma 4 31B IT (Google's QAT 4-bit / Q4_K_XL, Q6_K)
- Inkling 2 Mini (Q8_K_XL)
- Qwen 3.8 27B (Q6_K, Q6_K_XL)
- Qwen 4 35B A3B (IQ4_XS - guaranteed memory offload)

---

### Additional Notes & Tips
- Use Imatrix Quants Below 5-Bit: For anything under 5 bits (e.g., Q4_K_M or more aggressive quants like IQ3_S), it is generally recommended to use an imatrix version, typically provided by mradermacher (i1 GGUF), bartowski, or Unsloth (UD).
- Scaling Up with Extra System RAM (MoE vs. Dense): If you have more spare system memory available (e.g., 8GB free), you can step up to higher quantizations, larger context windows, or both. This works best with MoE models (dense models can do this too, though offloading hurts generation speed much more). Always leave at least 2GB of free system RAM as breathing room to prevent Out-of-Memory (OOM) errors or random freezes.
- Excluded Overhead: All VRAM calculations exclude MTP (Multi-Token Prediction) and mmproj (multimodal vision projector) files.
- Q*_K_XL vs. Q*_K_M: Grab the Q*_K_XL build if it is available, or opt for Q*_K_M if you want extra VRAM headroom for a larger context window.
- Roleplay KV Cache Tip: For roleplay, keep the K Cache at Q8 and lower the V Cache to Q4. However, if you notice any odd behavior or coherence drops at longer context lengths, set both back to Q8.
