 Text Generation Using Vanilla RNN, LSTM, and GRU
 Overview

This project implements and compares three recurrent neural network architectures for text generation:

* Vanilla RNN (SimpleRNN)
* Long Short-Term Memory (LSTM)
* Gated Recurrent Unit (GRU)

The models are trained on a custom text corpus to learn word sequences, contextual relationships, and language structure. After training, each model generates new text by predicting the next word from a given seed phrase.

Objectives

The main objectives of this project are:

1. Preprocess and tokenize a text corpus.
2. Generate n-gram sequences for next-word prediction.
3. Train Vanilla RNN, LSTM, and GRU models.
4. Compare training performance using cross-entropy loss.
5. Generate text using a common seed phrase.
6. Evaluate memory handling and long-term dependency learning across architectures.

 Dataset

A custom text corpus was created containing sentences related to:

* Machine Learning
* Deep Learning
* Artificial Intelligence
* Recurrent Neural Networks
* LSTM and GRU Architectures
* Text Generation

The corpus is tokenized and converted into integer sequences using Keras Tokenizer.

Data Preprocessing

Tokenization

Words are mapped to unique integer indices using:

```python
tokenizer = Tokenizer()
tokenizer.fit_on_texts([corpus])
```

 N-gram Sequence Generation

Progressive sliding-window sequences are created to train the models for next-word prediction.

Example:

Input sentence:

machine learning is transforming technology

Generated sequences:

* machine learning
* machine learning is
* machine learning is transforming
* machine learning is transforming technology

Padding

All sequences are padded to equal length using:

```python
pad_sequences()
```

This ensures consistent input dimensions for neural network training.

---

 Model Architectures

 1. Vanilla RNN

* Embedding Layer: 64 dimensions
* SimpleRNN Layer: 128 units
* Dense Output Layer with Softmax Activation

 2. LSTM

* Embedding Layer: 64 dimensions
* LSTM Layer: 128 units
* Dense Output Layer with Softmax Activation

 3. GRU

* Embedding Layer: 64 dimensions
* GRU Layer: 128 units
* Dense Output Layer with Softmax Activation

---

 Training Configuration

| Parameter           | Value                           |
| ------------------- | ------------------------------- |
| Optimizer           | Adam                            |
| Loss Function       | Sparse Categorical Crossentropy |
| Embedding Dimension | 64                              |
| Hidden Units        | 128                             |
| Epochs              | 200                             |
| Output Activation   | Softmax                         |

All models are trained using identical optimization settings to ensure a fair comparison.

---

Text Generation

The text generation process uses:

```python
np.argmax()
```

to select the most probable next word from the predicted probability distribution.

A common seed phrase is provided to all three models for comparison.

Example:

```python
generate_text(model, "machine learning", 10)
```

---

 Results

Training Loss Comparison

A line graph is plotted to compare cross-entropy loss reduction across training epochs for:

* Vanilla RNN
* LSTM
* GRU

 Generated Text Quality

The generated text outputs demonstrate how each architecture learns contextual relationships and sentence structure.

 Memory Handling

 Vanilla RNN

* Limited memory capacity
* Suffers from vanishing gradient problems

 LSTM

* Excellent memory retention
* Effectively captures long-term dependencies

GRU

* Efficient memory management
* Comparable performance to LSTM with fewer parameters

 Comparative Analysis

| Feature                       | Vanilla RNN | LSTM      | GRU              |
| ----------------------------- | ----------- | --------- | ---------------- |
| Training Speed                | Fast        | Slowest   | Faster than LSTM |
| Memory Handling               | Poor        | Excellent | Very Good        |
| Long-Term Dependency Learning | Weak        | Excellent | Very Good        |
| Generated Text Quality        | Basic       | Best      | Very Good        |
| Computational Cost            | Low         | High      | Medium           |


 Student Customization Tasks Completed

✔ Replaced boilerplate corpus with a custom paragraph

✔ Increased embedding dimension from 32 to 64

✔ Increased training epochs from 100 to 200

✔ Increased hidden units from 64 to 128

✔ Modified text generation to output 10 words

---

Technologies Used

* Python
* NumPy
* Matplotlib
* TensorFlow
* Keras

---

 Conclusion

This project demonstrates the effectiveness of recurrent neural network architectures for text generation. While Vanilla RNN serves as a baseline model, LSTM and GRU significantly improve contextual understanding and long-term dependency learning. Among the three models, LSTM generally produces the most coherent text, while GRU offers a strong balance between performance and computational efficiency.
