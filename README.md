# Reddit Sarcasm Detection

A machine learning project investigating sarcasm detection
in Reddit comments using sentence transformer embeddings, a custom
neural network, and LLM-based classification.

## Technologies Used

- Python
- PyTorch
- Sentence Transformers (MPNet)
- Hugging Face Transformers
- Scikit-learn
- Pandas
- Matplotlib

## Methodology

- Preprocessed and sampled a large-scale Reddit sarcasm dataset.
- Generated 768-dimensional sentence embeddings using MPNet.
- Trained a custom multilayer perceptron (MLP) for binary classification.
- Evaluated zero-shot classification using Qwen3-VL-2B-Instruct.
- Analyzed model performance, confusion matrices, and misclassifications.

## Results

| Model | Accuracy | Macro-F1 | Test Samples |
|---|---:|---:|---:|
| MPNet + MLP | 71.46% | 0.7145 | 20,000 |
| Qwen3-VL | 62.00% | 0.6052 | 150 |

Note: The models were evaluated on different sample sizes, limiting
direct performance comparisons.

## Project Files

- [Jupyter Notebook](sarcasm_detection.ipynb)
- [Research Poster (PDF)](Proj5Poster.pdf)

## Research Poster

![Research Poster](research_poster.png)

## Author

Vishnu Kuriseti
