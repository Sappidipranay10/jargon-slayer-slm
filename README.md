# jargon-slayer-slm
A Small Language Model fine-tuned to extract structured information from natural language messages.
# Jargon Slayer SLM
### Fine-Tuning a Small Language Model for Hinglish Business Message Extraction

## 1. Project Overview

Jargon Slayer SLM is a Small Language Model (SLM) fine-tuning project designed to convert informal Hinglish business messages into structured JSON records.

In textile businesses, customers frequently communicate through WhatsApp using informal language, abbreviations, spelling mistakes, and a mixture of Hindi and English. Extracting important information from these messages manually can be time-consuming.

The objective of this project is to fine-tune an open-source language model to identify important details from incoming customer messages and convert them into a consistent JSON format.

### Example

**Input:**
"bhai 500m poly cotton blue chahiye kal tak, rate kya hai?"

**Expected Output:**
```json
{
  "item": "poly cotton",
  "quantity": 500,
  "unit": "m",
  "color": "blue",
  "intent": "price_check"
}
```

## 2. Research Question

Can a small language model reliably convert noisy Hinglish WhatsApp messages into structured JSON records containing the correct item, quantity, unit, color, and business intent?

The project evaluates whether fine-tuning improves the model's ability to extract these details compared with the original base model.

## 3. Model Selection

**Base Model:** Qwen2.5-1.5B-Instruct

The Qwen2.5-1.5B-Instruct model was selected because it is a relatively small instruction-tuned language model suitable for experimentation with limited computing resources.

**Fine-Tuning Method:** LoRA (Low-Rank Adaptation)

LoRA was selected to adapt the model without updating all the original model parameters. This makes fine-tuning more resource-efficient.

**Model Hugging Face ID:** Qwen/Qwen2.5-1.5B-Instruct

**Model Licence:** Apache 2.0 (verify against the model card before submission).

**Adapter Location:** [Add your saved adapter location or Hugging Face link]

## 4. Dataset Preparation

A dataset of 200 messages was prepared for training and evaluation.

The dataset consists of:
- 150 synthetically generated messages.
- 50 hand-labelled messages.

The 50 hand-labelled messages were divided into:
- 30 messages used for training.
- 20 messages reserved for testing.

The final split consists of:
- Training dataset: 180 messages.
- Testing dataset: 20 messages.

The messages include variations in Hinglish language, informal expressions, spelling mistakes, quantities, measurement units, colours, and business-related intents.

The model is trained to extract the following fields:

1. Item
2. Quantity
3. Unit
4. Color
5. Intent

The test dataset is reserved for evaluating the model on unseen messages.

## 5. Research and Experimentation Log

### 5.1 GPU and Technology Stack

The project was developed using Google Colab.

**Environment details:**
- Platform: Google Colab
- GPU: [Enter the GPU actually used]
- Programming Language: Python
- Model Framework: Hugging Face Transformers
- Fine-Tuning Library: PEFT
- Training Approach: LoRA
- Data Processing: Pandas
- Model Architecture: Qwen2.5-1.5B-Instruct

**Software Versions:**
- Python: [Enter version]
- PyTorch: [Enter version]
- Transformers: [Enter version]
- PEFT: [Enter version]
- Datasets: [Enter version]

### 5.2 Dataset Generation and Validation

The dataset was prepared using a combination of synthetic message generation and manual labelling.

Synthetic messages were created to represent different customer communication patterns, including informal Hinglish expressions, variations in spelling, product names, quantities, colours, and price-related enquiries.

Manual labelling was used to create verified examples and reserve unseen test cases.

Data cleaning and validation were performed to maintain consistency in the structured output fields.

The final evaluation uses 20 reserved test messages.

### 5.3 Model Choice and Fine-Tuning Method

Qwen2.5-1.5B-Instruct was selected as the base model.

LoRA was used instead of full fine-tuning because it allows efficient model adaptation by updating a smaller set of trainable parameters.

The experiment focuses on improving structured information extraction rather than training a model from scratch.

**Weights Updated:** [Enter the number of trainable parameters after training.]

**LoRA Configuration:**
[Add the final LoRA rank, alpha, dropout, and other training settings used.]

### 5.4 Failed Experiment and Troubleshooting

During experimentation, a PEFT warning appeared indicating that the model already had a PEFT configuration attached.

This happened while working with the model and its LoRA adapter across notebook executions.

The issue highlighted the importance of loading a fresh base model before applying a new LoRA configuration.

Another challenge was inconsistent JSON generation. In one example, the model generated an additional `price` field, omitted the `quantity` field, and incorrectly predicted the unit.

This demonstrated that the model still needs improvement in following the expected JSON schema consistently.

**Changes Made:** [Document the final correction and the result after rerunning training.]

### 5.5 Evaluation and Results

The base model and fine-tuned model are evaluated using the same 20 unseen test messages.

The primary evaluation metric is Exact Match Accuracy.

A prediction is considered correct only when all required fields, keys, data types, and values match the expected output. Invalid JSON or missing fields receive a score of zero.

**Evaluation Results:**

| Metric | Base Model | Fine-Tuned Model |
|---|---:|---:|
| Exact Match Accuracy | [Final result] | [Final result] |
| Correct Predictions | [Final result] | [Final result] |
| Test Samples | 20 | 20 |

Field-wise evaluation and raw predictions will also be included in the repository.

**Remaining Errors:** [Describe the errors observed in the final evaluation.]

**Conclusion:** [Explain whether fine-tuning improved performance and whether further training data or experimentation is required.]

## 6. Project Structure

```text
jargon-slayer-slm/
│
├── jargon_slayer_slm.ipynb
├── README.md
├── final_train.csv
├── final_test.csv
├── evaluation_report.pdf
│
├── results/
│   ├── base_predictions.csv
│   ├── finetuned_predictions.csv
│   └── evaluation_results.csv
│
└── adapter/
    └── [Saved LoRA adapter files]
```

## 7. How to Run the Project

1. Open the notebook using Google Colab.
2. Connect to a suitable GPU runtime.
3. Install the required Python libraries.
4. Upload or load the training and testing datasets.
5. Run the data preparation and validation cells.
6. Load the base Qwen2.5-1.5B-Instruct model.
7. Apply LoRA and run fine-tuning.
8. Save the trained adapter.
9. Run inference using both the base and fine-tuned models.
10. Compare predictions and evaluate the results.

## 8. Expected Outcome

The expected outcome is a lightweight adapted language model capable of extracting structured business information from informal Hinglish messages.

The experiment also aims to identify the limitations of small language models when handling noisy customer communication and strict JSON output requirements.

## 9. Deliverables

- Training and evaluation notebook.
- Training and testing datasets.
- Saved LoRA adapter.
- Two-page evaluation report.
- Raw model predictions and evaluation results.
- Three-minute demonstration video.

## 10. Author

**Project:** Jargon Slayer SLM  
**Assignment:** AI Researcher Intern – Option 1  
**Organisation:** Simpo.ai / Proficon Labs  
**Repository:** [Add your GitHub repository URL]
