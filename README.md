# AI Text Summarizer

A Python-based AI Text Summarizer that uses a pre-trained Transformer model to generate concise summaries from user-provided text.

## Project Overview

This project demonstrates how Generative AI and Transformer-based language models can be used for automatic text summarization. It uses the DistilBART model from Hugging Face to generate shorter versions of input passages while preserving their main ideas.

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
- DistilBART (`sshleifer/distilbart-cnn-12-6`)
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

   ```bash
   git clone https://github.com/nathaneil-9/AI-Text-Summarizer.git
   ```

2. Navigate to the project directory:

   ```bash
   cd AI-Text-Summarizer
   ```

3. Create a virtual environment:

   ```bash
   python -m venv .venv
   ```

4. Activate the environment:

   **Windows PowerShell:**

   ```powershell
   .venv\Scripts\Activate.ps1
   ```

5. Install the required libraries:

   ```bash
   pip install -r requirements.txt
   ```

6. Launch the Jupyter Notebook:

   ```bash
   jupyter notebook AI_Text_Summarizer.ipynb
   ```

7. Run the notebook cells in order.

The pre-trained model will be downloaded automatically from Hugging Face during its first execution. The current implementation uses CPU for model inference.

## Model Information

**Model:** `sshleifer/distilbart-cnn-12-6`

The project uses a pre-trained DistilBART summarization model available through Hugging Face Transformers. It generates summaries without requiring the model to be trained from scratch.

The summarization process uses generation parameters such as minimum length, maximum length, and deterministic decoding to control the generated output.

## Evaluation

The model was evaluated using five text passages covering:

1. Photosynthesis
2. Cloud Computing
3. Industrial Revolution
4. Solar Energy
5. Online Learning

The evaluation was performed manually by comparing the generated summaries with their original passages.

The evaluation focused on:

- Factual accuracy.
- Preservation of the main ideas.
- Identification of important omitted information.

The results and observations are documented in the Jupyter Notebook.

## Limitations

- Summary length options do not always produce noticeably different outputs.
- Some important details may be omitted during summarization.
- Short input passages may produce similar summaries across different length settings.
- Generated summaries should be reviewed for factual accuracy and completeness.

## Conclusion

This project demonstrates the use of a pre-trained Transformer model for automatic text summarization. It provides an interactive interface, input validation, and an evaluation of generated summaries across different topics.