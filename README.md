# GPT from scratch — Micrograd (NN Zero to Hero)

Following [Neural Networks: Zero to Hero](https://www.youtube.com/watch?v=VMj-3S1tku0) — the step-by-step backpropagation and training tutorial by Andrej Karpathy.

## Links

- **Video:** [YouTube — The spelled-out intro to neural networks and backpropagation](https://www.youtube.com/watch?v=VMj-3S1tku0)
- **micrograd:** [github.com/karpathy/micrograd](https://github.com/karpathy/micrograd)
- **Lecture notebooks:** [github.com/karpathy/nn-zero-to-hero](https://github.com/karpathy/nn-zero-to-hero) → `lectures/micrograd/`

## Setup

```bash
# Create and activate virtual environment
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# (Optional) For graph visualization: install system Graphviz
# macOS:
brew install graphviz
# Ubuntu/Debian: sudo apt install graphviz
```

## Running the notebooks

```bash
source .venv/bin/activate
jupyter notebook
# or: jupyter lab
```

