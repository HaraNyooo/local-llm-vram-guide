<h5 align="center"><i>(December 8, 2026)</i></h5>
<h3 align="center">Local LLM - VRAM & Offload Guide Chart</h3> 
<h5 align="center"><i>- This is half-baked, YMMV :D -</i></h5>

---

### Baseline Settings & Assumptions:
- Context Length: 8K
- Flash Attention: Enabled
- KV Cache: Q8
- Batch Size: 512
- System RAM Offload: Assumes up to 4GB of free system RAM available for layer offloading (not 4GB of total system RAM). For example, a 16GB Windows PC typically uses 6-8GB at idle or under light loads, leaving plenty of headroom (Linux often uses even less).
- Use Case Split: Gemma 4 is recommended for general tasks, while Qwen and Inkling are recommended for coding.

---
### Model Recommendations by GPU VRAM - December 8, 2026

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
- Gemma 4 12B IT (Q5_K_M, Google's QAT 4-bit / Q4_K_XL)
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
### 24GB:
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

### About Mixture of Experts (MoE)
A Mixture of Experts (MoE) LLM is a language model architecture that splits parts of the network into smaller sub-networks called experts and uses a router (or gating network) to send each token to only a few of them. Instead of running every single parameter for every word, it activates a small subset per token—giving you huge overall knowledge capacity at a fraction of the compute cost.

#### 1.Models that are MoE
- Gemma 4: E2B, E4B, 26B-A4B
- Qwen 3.6: 35B-A3B
- Qwen 4: 35B-A3B
- Inkling 2 Mini

#### 2. About "A" in MoE models name
`A` stands for "Active"

*For example: 26B A4B = 4 billion parameters are activated/used per token during inference, even though the full model holds roughly 26 billion total parameters.*

#### 3. About "E" in MoE models name
`E` stands for "Effective"

*Explanation: Effective parameters (E models like E2B and E4B) measure the core compute footprint of smaller on-device models when extra embedding weights are kept out of active compute/VRAM, whereas active parameters (A models like 26B A4B) measure how many parameters out of a large Mixture-of-Experts (MoE) pool actually run per token during inference.*
*Qwen used the similar thing in Qwen 3.8 Flash and Qwen 4 MoE, it's called 'n-gram' but to put simply it is similar to Gemma's PLE (per layer embeddings) / effective parameters.*

---

### How to optimize MoE models
###### (! This Requires Trials and Error ! - Due to Not every user having same specs/memory capacity !)
Apply this optimization only when your MoE models exceed the vram you have and have no option but offload to system memory, You can adjust the number of layers for which to force MoE weights onto CPU.
#### 1. Keep GPU Layers at 99.
#### 2. Add some layers onto CPU:
- In **Llama.cpp**, run llama-server and include these flags: `-ngl 99` and `--n-cpu-moe 0`
- In **LM Studio**, Under the Advanced Settings; Find a slider of `Number of layers for which to force MoE weights onto CPU: 0` It's the setting to adjust how many layers onto CPU.
- In **Koboldcpp**, Under the Category of `Context -> MoE CPU = 0`

Depending on what device/hardware you have and what model and quant you use, But start with the `MoE CPU layers` about 50% of the total amount layers the model has.

For Example: Gemma 4 26B-A4B IT has 30 Layers, then use `MoE CPU Layers to 15`

#### 3. After Successfully loaded, Check your VRAM Usage:
   
   a) If your vram still had a headroom for about 2gb unused -> Decrease the MoE CPU Layers by 1 or 2 (Decrease the `MoE CPU Layers` until you make the vram only have 1GB free.)
   
   b) If your vram fully used by your backend/model -> Increase the MoE CPU Layers by 2 (Increase the `MoE CPU Layers` until you make the vram have atleast 1GB free.)

- ***Generally it is fine to use all the vram but only if the entire model fits onto GPU and already have ~1gb VRAM Headroom out of the box, You don't have to do all of these "MoE CPU Layers" stuff.***

- ***But when using `MoE CPU Layer`.. there will be a potential issue as the context grows; such as OOM (Out-of-Memory) OR If you push MoE CPU Layers too low and fill 99% of your VRAM; Your card silently spill allocations into Shared GPU Memory (system RAM over PCIe) and it'll creates a massive speed bottleneck.***
 
---

### About Dense Models
A dense LLM is a large language model architecture where every parameter in the model is used to process every single token (word or subword). Unlike Mixture-of-Experts (MoE) models that route tokens to only a few specialized "expert" networks, a dense model activates its entire network for every prompt.

#### Models that are Dense
- Gemma 4: 12B, 31B
- Qwen 3.5: 2B, 4B, 9B
- Qwen 3.8: 27B

If using Dense models -> it is recommended to pick the model, quantization, and a reasonable context window that fully fits into GPU only (`GPU Layers: 99` / `-ngl 99`)  for maximum speed to quality and avoid OOM, but it is generally okay to offload some to system memory for context window; but less gpu layers = slower.

---

### Additional Notes & Tips
- Use Imatrix Quants Below 5-Bit: For anything under 5 bits (e.g., Q4_K_M or more aggressive quants like IQ3_S), it is generally recommended to use an imatrix version, typically provided by mradermacher (i1 GGUF), bartowski, or Unsloth (UD).
- Scaling Up with Extra System RAM (MoE vs. Dense): If you have more spare system memory available (e.g., 8GB free), you can step up to higher quantizations, larger context windows, or both. This works best with MoE models (dense models can do this too, though offloading hurts speed much more). Always leave at least 2GB of free system RAM as breathing room to prevent Out-of-Memory (OOM) errors or random freezes.
- Excluded Overhead: All VRAM calculations exclude MTP (Multi-Token Prediction) and mmproj (multimodal vision projector) files.
- Q*_K_XL vs. Q*_K_M: Grab the Q*_K_XL build if it is available, or opt for Q*_K_M if you want extra VRAM headroom for a larger context window.
- Roleplay KV Cache Tip: For roleplay, keep the K Cache at Q8 and lower the V Cache to Q4. However, if you notice any odd behavior or coherence drops at longer context lengths, set both back to Q8.

---
### Feel free to tell me if there's incorrect information.
