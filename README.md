Latent Space Visualization of Binary Images Using a TensorFlow Autoencoder

This project implements a deep autoencoder in TensorFlow that learns a latent-space representation of 4×4 binary images containing digits 0 and 1.
The goal is to:

Train an autoencoder with a 5-layer architecture

Compress 16-pixel images into a latent space with ≤ 8 nodes

Visualize the latent space using TensorBoard, PCA, and t-SNE

Demonstrate clustering behavior of digit classes in latent space


🚀 Features

✔ TensorFlow-based Deep Autoencoder
✔ 5-layer architecture with 8-dimensional latent vector
✔ Latent variable visualization using:

TensorBoard Embedding Projector

PCA (2D & 3D)

t-SNE (3D)

✔ Performance plots and clustering evaluation

🧠 Model Architecture Overview
Input (16 nodes)
      ↓
Dense Layer
      ↓
Dense Layer
      ↓
Latent Layer (8 nodes)
      ↓
Dense Layer
      ↓
Dense Layer
Output (16 nodes, reconstructed image)

🛠️ Requirements

Install dependencies:

pip install tensorflow matplotlib scikit-learn numpy

▶️ How to Run

Open the notebook:

jupyter notebook AutoEncoder.ipynb


Run all cells to:

Train the model

Export embeddings

Generate PCA & t-SNE visualizations

Launch TensorBoard

Start TensorBoard:

tensorboard --logdir=logs/

📊 Results & Visualizations

Screenshots of PCA, 3D projection, and t-SNE clustering are included:
📄 Output_Screenshots.docx (screenshots: 

Output_Screenshots
PCA projection 2D

<img width="612" height="547" alt="image" src="https://github.com/user-attachments/assets/7f5ed03f-1612-40ba-a086-5c5ebc02d5b3" />


PCA Projection 3D Graph

<img width="612" height="547" alt="image" src="https://github.com/user-attachments/assets/f65e3b83-376a-411f-ae39-461f11bfc093" />


t-SNE Projection(3D)

<img width="612" height="547" alt="image" src="https://github.com/user-attachments/assets/b26b9018-aaa5-4743-9fa4-0274d160f9c5" />





🧩 Latent Space

The latent space (8 features) shows clear clustering between digit classes (0 vs 1), demonstrating that the autoencoder successfully compressed meaningful semantic information.
