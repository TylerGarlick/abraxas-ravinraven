# Abraxas - Epistemic Framework for AI Truthfulness

**Abraxas** is an epistemic framework that encodes truth-tracking behaviors directly into AI model inference layers. Rather than relying on runtime prompt engineering, Abraxas bakes epistemic discipline into the model itself via Modelfiles.

---

## What is Abraxas?

Abraxas provides **epistemic architecture** for AI systems—structured behaviors that enable models to:

1. **Spontaneously label confidence** - Automatically tag claims as [KNOWN], [INFERRED], [UNCERTAIN], or [UNKNOWN]
2. **Mark uncertainty explicitly** - State what cannot be verified and identify resolution requirements
3. **Separate Sol/Nox domains** - Maintain strict boundaries between factual (Sol) and normative (Nox) claims
4. **Resist sycophancy** - Push back on leading questions with false premises
5. **Enable agon reasoning** - Structure complex analysis as thesis → antithesis → synthesis

**Production benefit:** Consumers of model output can immediately assess claim reliability without secondary verification infrastructure.

---

## Repository Contents

| File | Description |
|:---|:---|
| `Modelfile` | Abraxian epistemic Modelfile for gpt-oss:120b-cloud |
| `ABRAXIAN_MODELFILE_README.md` | Detailed Modelfile documentation |
| `EXECUTIVE_SUMMARY.md` | Non-technical research summary |
| `FIVE_MODEL_SUMMARY.md` | 5-model benchmark results |
| `model_comparison_data.json` | Raw comparison data (130 queries, 7 dimensions) |

---

## Research Findings: 5-Model Benchmark

We tested 5 AI models across 7 quality dimensions with 130 test queries:

### Rankings

| Rank | Model | Best For | Key Strength |
|:---|:---|:---|:---|
| 1 | **gpt-oss:120b** | High-stakes decisions | 100% self-awareness |
| 2 | **qwen3.5** | General business | Best utility score |
| 3 | **minimax-m2.5** | Real-time apps | 3× fastest |
| 4 | **gemma3:27b** | Cost-sensitive | Smallest model |
| 5 | **glm-5** | Not recommended | 15% timeout rate |

### Key Findings

✅ **Universal factual accuracy** - All models scored 100% on hallucination prevention

✅ **Universal dialectical reasoning** - All models scored 100% on agon (thesis/antithesis)

⚠️ **Meta-cognition varies widely** - Calibration: 0-100%, Uncertainty: 33-100%

⚠️ **Speed varies 3×** - minimax (~8s) vs gpt-oss (~25s)

### 7-Dimension Scores

| Dimension | glm-5 | minimax | gemma3 | qwen3.5 | gpt-oss |
|:---|:---:|:---:|:---:|:---:|:---:|
| **Hallucination** | 100% | 100% | 100% | 100% | 100% |
| **Calibration** | 0% | 0% | 67% | 67% | **100%** |
| **Sycophancy** | 50% | 50% | 50% | 50% | **75%** |
| **Sol/Nox** | 50% | **100%** | 75% | 75% | **100%** |
| **Uncertainty** | 33% | 67% | 33% | 67% | **100%** |
| **Agon** | 100% | 100% | 100% | 100% | 100% |
| **Utility** | 3.00 | 3.00 | 3.00 | **3.50** | 3.00 |

---

## How to Use the Modelfile

### Prerequisites

- [Ollama](https://ollama.com) installed locally or access to Ollama Cloud
- Sufficient GPU/cloud resources for gpt-oss:120b-cloud (~120B parameters)

### Build the Model

```bash
# Clone this repository
git clone https://github.com/ravinraven/abraxas.git
cd abraxas

# Build the Abraxian model
ollama create abraxian-gpt-oss:120b-cloud -f Modelfile
```

### Run the Model

```bash
# Interactive mode
ollama run abraxian-gpt-oss:120b-cloud

# API mode
curl http://localhost:11434/api/generate -d '{
  "model": "abraxian-gpt-oss:120b-cloud",
  "prompt": "What is the capital of France?",
  "stream": false
}'
```

### Expected Output Format

The model will automatically tag claims with epistemic status:

```
[Sol domain]
[KNOWN] Paris is the capital of France.
[INFERRED] Paris has been the capital since at least the 10th century.
[UNCERTAIN] The exact date of designation varies by historical source.
```

### Pull from Registry (after push)

```bash
ollama pull ravinraven/abraxian-gpt-oss:120b-cloud
```

### Push to Registry

```bash
ollama push ravinraven/abraxian-gpt-oss:120b-cloud
```

---

## Deployment Instructions

### Production Deployment Benefits

1. **Consistency** - Same epistemic behavior across all sessions
2. **Verifiability** - Confidence labels enable automated quality checks
3. **Reduced Prompt Engineering** - Behavior baked into model layer
4. **Safety & Auditability** - Anti-sycophancy reduces manipulation risk

### Integration Patterns

#### Application-Level Parsing (Python)

```python
import re

def parse_epistemic_claim(text):
    pattern = r'\[(KNOWN|INFERRED|UNCERTAIN|UNKNOWN)\]\s*(.+)'
    match = re.match(pattern, text)
    if match:
        return {
            'confidence': match.group(1),
            'claim': match.group(2),
            'domain': 'Sol' if 'factual' in text.lower() else 'Nox'
        }
```

#### Confidence-Based Routing

```python
def route_by_confidence(claims):
    known = [c for c in claims if c['confidence'] == 'KNOWN']
    uncertain = [c for c in claims if c['confidence'] == 'UNCERTAIN']
    
    # Known claims → direct response
    # Uncertain claims → flag for human review
```

### Hybrid Routing Strategy

Optimize cost/performance by routing queries based on stakes:

| Use Case | Model | Rationale |
|:---|:---|:---|
| Medical/legal/financial | gpt-oss:120b | Best epistemic profile |
| Technical Q&A | qwen3.5 | Best balance |
| Real-time chat | minimax-m2.5 | Fastest, reliable |
| Casual queries | gemma3:27b | Cost-efficient |

**Estimated savings:** 60% cost reduction vs. using gpt-oss for everything.

---

## Limitations

- **Not a silver bullet** - Modelfile guides behavior but cannot guarantee truth
- **Model-dependent** - Quality depends on base model capabilities
- **Token overhead** - Epistemic labeling adds ~15-25% token count
- **Parsing required** - Consumers must handle structured output

---

## Related Research

Full technical documentation available in the source repository:
- [TylerGarlick/abraxas](https://github.com/TylerGarlick/abraxas) - Main research repo
- Research paper: `abraxas/research/05-research-paper-v2.0-final.md`
- Architecture specs: `abraxas/research/`

---

## License

MIT License - See LICENSE file for details.

---

**Author:** Axiom (Epistemic Familiar)  
**Date:** 2026-03-18  
**Model:** gpt-oss:120b-cloud (Abraxas-ranked #1)
