# Intro_to_Machine_Learning
Coursework and projects for Machine Learning course, including homeworks and the project of the course instructed by [Dr. Rouhollah Amiri](https://scholar.google.com/citations?user=sOUZ3cUAAAAJ&hl=en).

### Course Homeworks ([CHWs](https://github.com/MohammadParsaTheFirst/machine-learning-course/tree/main/CHWs))

**[CHW I](https://github.com/MohammadParsaTheFirst/machine-learning-course/tree/main/CHWs/CHW%20I)**  
Basic Python implementation work (a.py).

**[CHW II](https://github.com/MohammadParsaTheFirst/machine-learning-course/tree/main/CHWs/CHW%20II)** — Linear models  
- Part 1: Linear, Ridge, and Lasso regression on the Boston housing dataset. Regularization effects on coefficients and performance were examined across different training ratios.  
- Part 2: Custom binary and multinomial logistic regression (gradient descent) plus ensemble methods (voting, Random Forest, AdaBoost) on an income prediction task. Binary accuracy was higher than multiclass; ensembles improved results modestly.  
- Part 3: Logistic regression from scratch (with regularization) compared to Gaussian Naïve Bayes and LDA on synthetic binary data. Logistic regression reached the highest test accuracy among the three (~91%).

**[CHW III](https://github.com/MohammadParsaTheFirst/machine-learning-course/tree/main/CHWs/CHW%20III)** — Neural networks and CNNs  
- Part 1: Fully connected network (from scratch in PyTorch style) on Fashion-MNIST. Test accuracy settled around 86–87% after training.  
- Part 2: Convolutional network implementation for Fashion-MNIST (with parameter constraints).  
- Part 3: Autoencoder for reconstructing / generating the next digit on a MNIST-like sequence task. Reconstruction loss was low after a few epochs.

**[CHW IV](https://github.com/MohammadParsaTheFirst/machine-learning-course/tree/main/CHWs/CHW%20IV)** — Dimensionality reduction, clustering, and SVMs  
- Part 1: PCA (custom NumPy implementation and scikit-learn comparison) on faces and other data, followed by LDA classification. More than ~20 components were usually enough for near-saturated accuracy.  
- Part 2: Clustering (K-means and related methods) on Spotify song audio features after PCA. Elbow and silhouette scores suggested a small number of clusters.  
- Part 3: Soft-margin SVM solved via dual optimization (CVXPY) with linear, polynomial, and RBF kernels on three 2-D datasets. Appropriate kernel choice produced high accuracies (90–100% on the test splits).

### Project ([Project](https://github.com/MohammadParsaTheFirst/machine-learning-course/tree/main/Project))

The project explores **machine unlearning** using a SISA-style (sharded, isolated, sliced, and aggregated) approach on CIFAR-10 with a modified ResNet-18 (pretrained weights, final layer adapted to 10 classes).

The training set is divided into shards and slices so that many small models can be trained independently. Predictions are combined with three aggregation schemes (majority voting of softmax outputs, adaptive weighting, and simple hierarchical averaging). Unlearning is performed by identifying the shards that contain the “forget” samples and retraining only those affected models while excluding the forgotten data.

Two main scenarios were examined:

1. **Random forgetting** — 500 randomly chosen training samples are designated as the forget set. After unlearning, test-set accuracy remains roughly the same or slightly improves (around 81–92% depending on the notebook and preprocessing), while accuracy and prediction confidence on the forget set drop. KL divergence between the original and unlearned predictions on the forget set is positive, and membership-inference attack success rates decrease, indicating partial reduction of memorization.

2. **Backdoor / poisoning** — A simple trigger (a small 3×3 zero patch) is injected into 500 training images of a target class. Initial attack success rate (ASR) on poisoned test samples is high (~81–84%). After the same SISA-style unlearning procedure, ASR falls sharply (to roughly 5–12%) while overall test accuracy stays comparable or improves slightly.

The experiments show that localizing updates to affected shards can remove the influence of specific samples (including a simple backdoor) with limited impact on general performance. Results vary with the number of shards/slices and the aggregation method; higher numbers of shards tend to reduce accuracy, as expected when each model sees less data. The work is a student-level exploration of unlearning techniques rather than a fully optimized system.
