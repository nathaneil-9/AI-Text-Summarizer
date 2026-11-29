# AI Text Summarizer

A Python-based AI Text Summarizer that uses a pre-trained Transformer model to generate concise summaries from user-provided text.

## Project Overview

This project demonstrates how Generative AI and Large Language Models can be used for automatic text summarization. It uses the DistilBART model from Hugging Face to generate summaries of input text.

## Features

- Accepts user-provided text.
- Generates AI-powered text summaries.
- Supports short, medium, and long summary options.
- Handles empty input.
- Rejects excessively long input exceeding 10,000 characters.
- Validates summary-length selections.
- Provides an interactive interface using Jupyter widgets.
- Evaluates summarization quality using five sample passages.

## Technologies Used

- Python
- PyTorch
- Hugging Face Transformers
- DistilBART (distilbart-cnn-12-6)
- Jupyter Notebook
- IPyWidgets

## Project Structure

```text
AI-Text-Summarizer/
├── AI_Text_Summarizer.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Installation and Setup

1. Clone the repository:

   `git clone https://github.com/nathaneil-9/AI-Text-Summarizer`

2. Navigate to the project directory:

   `cd AI-Text-Summarizer`

3. Create a virtual environment:

   `python -m venv .venv`

4. Activate the environment:

   Windows PowerShell:

   `.venv\Scripts\Activate.ps1`

5. Install the required libraries:

   `pip install -r requirements.txt`

6. Open the notebook:

   `jupyter notebook AI_Text_Summarizer.ipynb`

7. Run the notebook cells in order.

The pre-trained model will be downloaded automatically from Hugging Face during its first execution.

## Model Information

**Model:** `sshleifer/distilbart-cnn-12-6`

The model is a pre-trained DistilBART summarization model available through Hugging Face Transformers. It is used to generate summaries without training a model from scratch.

## Evaluation

The model was evaluated using five text passages covering:

1. Photosynthesis
2. Cloud Computing
3. Industrial Revolution
4. Solar Energy
5. Online Learning

The evaluation focused on factual accuracy, preservation of important information, and the presence of unsupported information.

## Limitations

- Summary length options do not always produce noticeably different outputs.
- Some important details may be omitted during summarization.
- Short input passages may produce similar summaries across different length settings.
- Generated summaries should be reviewed for factual accuracy and completeness.

## Conclusion

This project demonstrates the use of a pre-trained Transformer model for automatic text summarization. It provides an interactive interface, input validation, and an evaluation of generated summaries across different topics.