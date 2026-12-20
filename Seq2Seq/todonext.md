Build a basic encoder-decoder LSTM model in PyTorch.
- Encoder with 4 LSTM layers.
- Decoder with 4 LSTM layers.
- Pass encoder final states to decoder.
- Train on a parallel sentence dataset.
- Implement greedy decoding and beam search.
Phase 2 — Experiments

Run experiments to understand the paper's contributions.
- Experiment 1: Reversed vs. non-reversed input.
- Experiment 2: One-layer vs. multi-layer LSTM.
- Experiment 3: Greedy search vs. beam search.
- Experiment 4: Short vs. long input sentences.

Problem: A small business receives customer queries in English but needs to communicate with French-speaking customers.

Your application will:
- Accept a customer message in English.
- Translate it into French.
- Allow the support agent to review the translation.
- Keep a history of translated messages.
- Handle common customer support vocabulary.
