# Are You Being Sarcastic? — Reddit Sarcasm Classifier

An independent machine learning project comparing embedding-based
neural networks against LLM-based approaches for sarcasm detection
in Reddit comments.

## Technologies

- Python
- PyTorch
- Sentence Transformers (MPNet)
- Hugging Face Transformers
- Scikit-learn
- Pandas
- Matplotlib

## Methodology

- Preprocessed a balanced dataset of 140,000 Reddit comments.
- Generated 768-dimensional embeddings using MPNet.
- Trained a custom multilayer perceptron (MLP).
- Evaluated zero-shot and few-shot prompting using Qwen3-VL-2B-Instruct.
- Investigated the impact of incorporating parent-comment context.

## Results

| Approach | Accuracy |
|---|---:|
| MPNet + MLP | 71.5% |
| Qwen LLM (Zero-Shot) | 62% |
| Qwen LLM (Few-Shot) | ~56% |

The trained embedding-based classifier achieved the highest accuracy.
Few-shot prompting and direct parent-comment concatenation did not
improve performance.

The MLP and LLM were evaluated on different sample sizes, limiting
direct comparisons.

## Research Poster

[View Research Poster (PDF)](Proj5Poster.pdf)

## Implementation

[View Jupyter Notebook](reddit_sarcasm.ipynb)

## Author

Vishnu Kuriseti
