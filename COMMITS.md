# Step-by-step GitHub commits

Use this as a checklist. After each step (or small group of steps), commit and optionally push.

---

## 1. Initial setup

- [ ] Create repo on GitHub (empty, no README).
- [ ] Locally: `git init`, add `.gitignore`, `README.md`, `requirements.txt`, `COMMITS.md`.
- [ ] Commit: `git add . && git commit -m "chore: project setup, venv deps, README and commit plan"`
- [ ] Add remote: `git remote add origin https://github.com/YOUR_USERNAME/gpt-from-scratch.git`
- [ ] Push: `git push -u origin main` (or `master`)

---

## 2. Environment ready

- [ ] Create `.venv`, install deps, optionally add a short "Run" section to README.
- [ ] Commit: `"chore: document/set up Python venv and Jupyter"`

---

## 3. Derivatives (video ~00:08–00:19)

- [ ] Notebook: derivative of a function with one input, then multiple inputs.
- [ ] Commit: `"notebook: derivatives (one and multiple inputs)"`

---

## 4. Value object and visualization (video ~00:19–00:32)

- [ ] Notebook: start the `Value` class, build expression graph, add `draw_dot` (or simple viz).
- [ ] Commit: `"notebook: Value object and expression graph visualization"`

---

## 5. Manual backprop (video ~00:32–01:09)

- [ ] Notebook: manual backprop example #1 (simple expression).
- [ ] Notebook: manual backprop example #2 (a neuron).
- [ ] Commit: `"notebook: manual backprop examples (expression + neuron)"`

---

## 6. Backward implementation (video ~01:09–01:27)

- [ ] Notebook or `micrograd/engine.py`: implement `backward()` for each op (+, *, **, relu, etc.).
- [ ] Run backward over a full expression graph; fix the “node used multiple times” bug.
- [ ] Add tanh (broken into pieces) and any extra ops you try.
- [ ] Commit: `"feat: backward for all ops and full graph; fix repeated-node bug; add tanh"`

---

## 7. PyTorch comparison (video ~01:39)

- [ ] Notebook: same forward/backward in PyTorch (small example).
- [ ] Commit: `"notebook: PyTorch comparison"`

---

## 8. MLP and training (video ~01:43–02:14)

- [ ] Build MLP in micrograd (or in notebook).
- [ ] Create tiny dataset and loss function; collect parameters.
- [ ] Implement gradient descent loop and train the network.
- [ ] Commit: `"feat: MLP, dataset, loss, and gradient descent training"`

---

## 9. Summary and polish

- [ ] Add a short “what we learned” and “next steps” in a notebook or README.
- [ ] Commit: `"docs: summary and next steps"`
- [ ] Push: `git push`

---

**Tip:** Commit often with clear messages. You can always squash later; small commits make it easy to revert or share progress.
