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

Open the `notebooks/` folder and work through the notebooks in order.

## Video chapters (for your step-by-step work)

| Time       | Topic |
|-----------|--------|
| 00:00     | Intro |
| 00:08     | micrograd overview |
| 00:08     | Derivative of a simple function (one input) |
| 00:14     | Derivative with multiple inputs |
| 00:19     | Value object + visualization |
| 00:32     | Manual backprop example #1: simple expression |
| 00:51     | Preview: single optimization step |
| 00:52     | Manual backprop example #2: a neuron |
| 01:09     | Implementing backward for each operation |
| 01:17     | Implementing backward for whole expression graph |
| 01:22     | Bug fix: node used multiple times |
| 01:27     | Breaking up tanh, more operations |
| 01:39     | Same thing in PyTorch |
| 01:43     | MLP (multi-layer perceptron) in micrograd |
| 01:51     | Tiny dataset, loss function |
| 01:57     | Collecting parameters |
| 02:01     | Gradient descent, training the network |
| 02:14     | Summary, towards modern nets |
| 02:16     | Full micrograd code walkthrough |
| 02:21     | PyTorch backward for tanh |
| 02:24     | Conclusion |

## Step-by-step GitHub commits

See **[COMMITS.md](COMMITS.md)** for a suggested commit after each major step so you can push to GitHub incrementally.
