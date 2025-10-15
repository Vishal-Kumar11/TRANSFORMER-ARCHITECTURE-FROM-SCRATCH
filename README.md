# TRANSFORMER-ARCHITECTURE-FROM-SCRATCH

This repository contains an educational implementation of a **Transformer architecture** built entirely from scratch using **PyTorch**, inspired by the *Attention Is All You Need* paper. The model was trained on the **Multi30k dataset** for German-to-English translation and demonstrates a complete sequence-to-sequence pipeline using self-attention mechanisms.

---

## Features
- Custom tokenizer for text preprocessing using spaCy
- Positional encoding for sequence order
- Multi-head self-attention and feed-forward layers implemented from first principles
- Transformer encoder-decoder stack for sequence-to-sequence tasks
- Fully implemented forward and backward propagation in PyTorch
- Training setup with teacher forcing and gradient clipping
- Greedy decoding and beam search for inference

---

## Project Structure
```markdown
TRANSFORMER-ARCHITECTURE-FROM-SCRATCH/
│
├── transformer_architecture_from_scratch.ipynb  # Main Jupyter Notebook (complete implementation)
├── requirements.txt                              # Python dependencies
└── README.md                                    # Project documentation
```

---

## Installation
Clone this repository and install the required packages.

```bash
git clone https://github.com/vkumarrai66-code/TRANSFORMER-ARCHITECTURE-FROM-SCRATCH.git
cd TRANSFORMER-ARCHITECTURE-FROM-SCRATCH
pip install -r requirements.txt
```

**Recommended Environment:**
- Python >= 3.9
- PyTorch >= 2.0
- TorchText, NumPy, Matplotlib (for visualization)

---

## Model Overview
The model follows a transformer encoder-decoder architecture for machine translation.

```markdown
Input → Token Embedding → Positional Encoding → Multi-Head Attention → Feed Forward
       → Residual + Layer Normalization → Cross-Attention → Output Projection
```

**Key components implemented manually:**
- Scaled Dot-Product Attention
- Multi-Head Attention (Self & Cross)
- Position-wise Feed Forward Networks
- Layer Normalization
- Causal Masking for autoregressive generation
- Source and Target Masking for translation tasks

---

## Training
You can train the model on the Multi30k dataset using the notebook.

```python
# Inside Jupyter Notebook
# The model trains for 20 epochs with Adam optimizer
# Uses teacher forcing during training
```

The model learns sequence-to-sequence translation using cross-entropy loss and the Adam optimizer.

---

## Example Output
```markdown
Input:  "Ein kleiner Junge spielt draußen mit einem Ball."
Output: "A young boy is playing with a toy ball in the air ."

Input:  "Das Wetter ist heute schön."
Output: "A crowd of people are playing a game ."
```
*(Output may vary depending on training duration and hyperparameters.)*

---

## Results
| Metric | Value |
|---------|--------|
| Training Loss (20 epochs) | ~2.864 |
| Validation Loss | ~3.152 |
| Translation Quality | Coherent for short sequences |
| Model Architecture | 6-layer encoder-decoder, 8 attention heads |

---

## Future Improvements
- Train on larger translation corpora (e.g., WMT, OPUS)
- Implement Byte Pair Encoding (BPE) tokenizer
- Add attention visualization capabilities
- Fine-tune for specific domain translation tasks
- Experiment with different decoding strategies

---

## Author
**Vishal Kumar**  
Master's in Data Science, Northeastern University  
Boston, MA  
[LinkedIn](https://www.linkedin.com/in/vishalkds)
