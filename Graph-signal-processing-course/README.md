# Graph-Signal-Processing
Coursework and projects for Graph Signal Processing(GSP) course(Graduate), including theoretical homework solutions/problems, final solution/problems and the project of the course instructed by [Dr. Arash Amini](https://scholar.google.com/citations?user=3ekS0ucAAAAJ&hl=en).

### Theoretical Homeworks

**[HW1](https://github.com/MohammadParsaTheFirst/Graph-Signal-Processing/tree/main/HW1)**  
Theory and problems on foundational GSP concepts (graph Laplacian, Fourier basis, basic filtering). Includes the assignment PDF and theoretical solutions.

**[HW2](https://github.com/MohammadParsaTheFirst/Graph-Signal-Processing/tree/main/HW2)**  
Further theoretical problems on graph filters, shift operators, and related spectral properties. Assignment and solutions PDFs.

**[HW3](https://github.com/MohammadParsaTheFirst/Graph-Signal-Processing/tree/main/HW3)**  
Theory covering sampling, downsampling, and multiresolution ideas on graphs. Assignment and solutions PDFs.

**[HW4](https://github.com/MohammadParsaTheFirst/Graph-Signal-Processing/tree/main/HW4)**  
Additional theoretical problems (assignment and solutions PDFs).

### Computational Homeworks / Projects

**[CHW1](https://github.com/MohammadParsaTheFirst/Graph-Signal-Processing/tree/main/CHW1)** — Graph products, signals, and community detection  
- MATLAB scripts for graph construction (including Kronecker and Cartesian products), signal definition, Graph Fourier Transform, and eigenvector visualization.  
- Stochastic Block Model (SBM) graphs: generation with two communities, spectral clustering using Laplacian eigenvectors (normalized and unnormalized), and accuracy analysis versus a detectability criterion involving connection probabilities.  
Results include plots of clustering accuracy as a function of the criterion; perfect recovery appears above a certain threshold in the simulations.

**[CHW2](https://github.com/MohammadParsaTheFirst/Graph-Signal-Processing/tree/main/CHW2)** — Filtering and graph learning from signals  
- Filtering of noisy signals on a small custom graph using different shift operators (normalized Laplacian vs. normalized adjacency), including FIR approximations.  
- On SBM graphs: generation of smooth signals, estimation of the eigenbasis from the covariance of the observed signals (when the graph is unknown), and subsequent k-means clustering. Accuracy is examined for different numbers of snapshots and filter orders.  
Images of intermediate results and the report PDF are included.

**[CHW3](https://github.com/MohammadParsaTheFirst/Graph-Signal-Processing/tree/main/CHW3)** — Multiresolution analysis and pyramid decomposition  
- MATLAB and Jupyter implementations of a graph pyramid: vertex selection based on the largest-eigenvalue eigenvector, spectral Kron reduction, downsampling, and interpolation (two variants: spectral truncation and a Green’s-function / regularization approach).  
- Applied to a geographic graph of Iranian cities with a temperature signal. Analysis and synthesis stages, with interpolation error tracked across levels.  
The notebook and MATLAB script demonstrate the pipeline on both synthetic and real geographic data.

### Notes

**[Notes](https://github.com/MohammadParsaTheFirst/Graph-Signal-Processing/tree/main/Notes)**  
Contains the book *Introduction to Graph Signal Processing* by Antonio Ortega (reference material) and a short readme.

---

