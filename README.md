
## Pre-trained L1-L2 Identification Model

We release a fine-tuned RoBERTa model for classifying L1 and L2 English texts, developed as part of this project.

**Hugging Face Model:** [LLMMHL2/roberta-l1-l2-classifier](https://huggingface.co/LLMMHL2/roberta-l1-l2-classifier)

**Model Architecture:** RoBERTa-base, fine-tuned for text classification.
**Dataset and Reproducibility:** Detailed information about the datasets, data preprocessing, experimental configurations, and reproducibility instructions is provided in the (./DATASET_REPRODUCIBILITY.md).

The model is based on `FacebookAI/roberta-base` and fine-tuned for text classification.

*See the Hugging Face model card for evaluation details.*

### Load the Model

```python
from transformers import (
    AutoTokenizer,
    AutoModelForSequenceClassification,
    pipeline
)

model_name = "LLMMHL2/roberta-l1-l2-classifier"

classifier = pipeline(
    "text-classification",
    model=model_name,
    tokenizer=model_name
)

text = "Your input text here."
prediction = classifier(text)

print(prediction)
```
