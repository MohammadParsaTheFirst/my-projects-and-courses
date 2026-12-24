# Deep-learning-course
A collection of homework assignments from a deep learning course. The repository contains theoretical notes and practical implementations (mostly PyTorch / Jupyter notebooks) covering classical methods through more recent architectures.

### Homeworks

**[HW1](https://github.com/MohammadParsaTheFirst/Deep-learning-course/tree/main/HW1)** — Dimensionality reduction and generative modeling  
- PCA applied to a brain-tumor MRI dataset (manual implementation + comparison with an SVM classifier).  
- Restricted Boltzmann Machine (RBM) trained on MNIST, with visual inspection of reconstructions and generated samples.  
Results were modest; PCA reduced accuracy relative to the original features, which is expected when unsupervised reduction discards label-relevant information.

**[HW2](https://github.com/MohammadParsaTheFirst/Deep-learning-course/tree/main/HW2)** — Convolutional networks  
- Part 1: Simple CNNs (including hand-crafted filters) on EMNIST letters (X vs O) and comparison with an MLP.  
- Part 2: CNNs on Fashion-MNIST (binary T-shirt / shirt task) with experiments on dropout, batch normalization, data augmentation, and different optimizers.  
Test accuracies were high on EMNIST (~99%) and in the high-80% range on the binary Fashion-MNIST task.

**[HW3](https://github.com/MohammadParsaTheFirst/Deep-learning-course/tree/main/HW3)** — Recurrent networks  
- Part 1: RNN and GRU for univariate time-series forecasting on the airline passengers dataset (windowed sequences, early stopping).  
- Part 2: LSTM-based encoder-decoder (seq2seq) for abstractive summarization on a subset of XSum.  
RMSE on the passenger series was reasonable for a simple recurrent model; the summarization model was a basic implementation without attention.

**[HW4](https://github.com/MohammadParsaTheFirst/Deep-learning-course/tree/main/HW4)** — Adversarial attacks  
- White-box attacks (FGSM and adversarial patches) on a pretrained ResNet-34 evaluated on Tiny-ImageNet / ImageNet-style images.  
Demonstrates how small perturbations or localized patches can substantially increase error rates.

**[HW5](https://github.com/MohammadParsaTheFirst/Deep-learning-course/tree/main/HW5)** — Transformers  
- Text: Transformer encoder (from scratch) for binary sentiment classification on IMDb.  
- Vision: Vision Transformer (ViT) from scratch on CIFAR-10, with experiments on patch size and positional encodings.  
The sentiment model stayed near chance; the ViT reached roughly 66–70% on CIFAR-10 depending on the configuration.

**[HW6](https://github.com/MohammadParsaTheFirst/Deep-learning-course/tree/main/HW6)** — Parameter-efficient fine-tuning  
- LoRA adaptation of mT5-base for informal-to-formal Persian style transfer on the ParsMap corpus.  
Covers tokenization statistics, LoRA configuration, training, and decoding variants (greedy vs. sampling).

**[HW7](https://github.com/MohammadParsaTheFirst/Deep-learning-course/tree/main/HW7)** — Graph neural networks  
- Implementations of GCN and GraphSAGE (mean / sum / max aggregation) in PyTorch Geometric.  
- Semi-supervised node classification on Cora.  
Typical test accuracies were in the high-70% range (GCN and mean-aggregation GraphSAGE performed similarly).

**[HW8](https://github.com/MohammadParsaTheFirst/Deep-learning-course/tree/main/HW8)** — Reinforcement learning  
- Deep Q-Network (DQN) with experience replay and ε-greedy exploration.  
- Soft Actor-Critic (SAC) adapted for discrete actions.  
Both agents were trained and evaluated on CartPole-v1 across multiple seeds.

---
