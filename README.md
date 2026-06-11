# Legal Document Summarization Bot

A comprehensive legal document summarization system powered by advanced NLP models (MBART and fine-tuned Llama 3.8B with LoRA). This bot automatically generates concise, accurate summaries of legal documents using state-of-the-art language models.

## Features

✨ **Multi-Model Support**
- MBART (Many-to-One BART) for efficient cross-lingual summarization
- Fine-tuned Llama 3.8B with LoRA adapters for specialized legal document understanding
- Comparative analysis between different models

📊 **Evaluation Metrics**
- ROUGE Score (ROUGE-1, ROUGE-2, ROUGE-L) for summary quality assessment
- BERTScore for semantic similarity evaluation
- Comprehensive performance metrics tracking

⚙️ **Advanced Features**
- Document chunking for handling large legal documents
- Cached processing for faster inference
- API integration with Grok/xAI models
- CSV output for batch processing results

🎯 **Fine-Tuned Models Included**
- Pre-trained LoRA adapters for Llama 3.8B
- Multiple checkpoint versions (4200, 4308) for model experimentation
- Ready-to-use adapter configurations

## Project Structure

```
Legal-bot-Summarization-Bot/
├── README.md
├── SummarisationBotfinal.ipynb          # Main implementation with all models
├── MBART MODEL CODE.ipynb               # MBART-specific implementation
├── SUMMARIZATION BOT CODE (1).ipynb     # Alternative implementation
├── fine tune mbart.ipynb                # MBART fine-tuning notebook
├── Lora Finetuned model_llama3_8b/      # Fine-tuned Llama model directory
│   └── lora_finetuned_llama3_8b/
│       ├── adapter_config.json          # LoRA configuration
│       ├── adapter_model.safetensors    # Model weights
│       ├── checkpoint-4200/             # Training checkpoint 4200
│       └── checkpoint-4308/             # Training checkpoint 4308
├── Demo video of creating summary.mkv   # Video demonstration
├── INTERDISCIPLINARY FINAL PROJECT REPORT (2).pdf
└── [Various result images and metrics]
```

## Installation

### Requirements
- Python 3.8+
- PyTorch 2.0+
- Transformers library
- PEFT (Parameter-Efficient Fine-Tuning) library for LoRA support
- Additional dependencies: numpy, pandas, rouge, bert-score

### Setup

1. **Clone the repository**
```bash
git clone https://github.com/Vivek4528/Legal-bot-Summarization-Bot.git
cd Legal-bot-Summarization-Bot
```

2. **Install dependencies**
```bash
pip install -r requirements.txt
```

Or install manually:
```bash
pip install torch transformers peft peft-utils datasets rouge-score bert-score
pip install pandas numpy matplotlib scikit-learn
```

3. **Optional: Set up API Keys** (for Grok/xAI models)
```bash
export XAI_API_KEY=your_api_key_here
# or
export GROK_API_KEY=your_api_key_here
```

## Usage

### Using Jupyter Notebooks

1. **Main Implementation** - `SummarisationBotfinal.ipynb`
   - Complete implementation with MBART and Llama models
   - Includes evaluation metrics and comparison
   - Best for comprehensive testing

2. **Quick Start with MBART** - `MBART MODEL CODE.ipynb`
   - Fast MBART model implementation
   - Ideal for quick summaries

3. **Fine-tuning** - `fine tune mbart.ipynb`
   - Training notebook for custom model fine-tuning

### Basic Python Usage

```python
from transformers import pipeline

# Using MBART
summarizer = pipeline("summarization", model="facebook/mbart-large-cc25")
text = "Your legal document text here..."
summary = summarizer(text, max_length=150, min_length=50, do_sample=False)
print(summary[0]['summary_text'])
```

### Using Fine-tuned Llama Model with LoRA

```python
from peft import PeftModel
from transformers import AutoModelForCausalLM, AutoTokenizer

base_model_id = "meta-llama/Llama-2-7b-hf"
adapter_path = "Lora Finetuned model_llama3_8b/lora_finetuned_llama3_8b"

model = AutoModelForCausalLM.from_pretrained(base_model_id)
model = PeftModel.from_pretrained(model, adapter_path)
tokenizer = AutoTokenizer.from_pretrained(base_model_id)

# Use for inference
```

## Models

### MBART
- **Type**: Sequence-to-sequence transformer
- **Size**: Large (600M parameters)
- **Advantage**: Efficient, fast inference, good for multilingual text
- **Output**: Abstractive summaries

### Llama 3.8B (Fine-tuned with LoRA)
- **Type**: Large Language Model with Parameter-Efficient Fine-Tuning
- **Size**: 8B parameters (reduced to ~1% trainable with LoRA)
- **Advantage**: Better semantic understanding, specialized for legal text
- **Training**: Fine-tuned on legal document dataset
- **Checkpoints**: 
  - checkpoint-4200: Mid-training checkpoint
  - checkpoint-4308: Final training checkpoint

## Evaluation Metrics

The system evaluates summarization quality using:

### ROUGE Metrics
- **ROUGE-1**: Unigram overlap between reference and generated summary
- **ROUGE-2**: Bigram overlap (captures word pair consistency)
- **ROUGE-L**: Longest common subsequence (measures overall structure)

### BERTScore
- Semantic similarity based on contextual embeddings
- Better correlation with human judgment than ROUGE

### Typical Performance
- ROUGE-1 F-score: ~45-55%
- ROUGE-2 F-score: ~20-30%
- ROUGE-L F-score: ~42-50%

## Results

The notebook includes:
- Summary generation examples with visualization
- Performance metrics across different models
- Comparison charts and analysis
- Example outputs with reference summaries

**Sample Output Images:**
- `chunks and their summaries.png` - Document chunks and corresponding summaries
- `fine tuned llama model.png` - Model performance visualization
- `fine tuning.png` - Training progress
- `llama model metric 2.png` - Evaluation metrics

## Demo

A demo video is included (`Demo video of creating summary.mkv`) showing:
- End-to-end summarization workflow
- Model comparison
- Output quality demonstration

## API Integration

The system supports integration with:
- **Grok/xAI API**: For advanced LLM-based summarization
- Configuration options in code for API selection

## Performance Tips

1. **Batch Processing**: Process multiple documents efficiently using batch mode
2. **Caching**: Enable caching to avoid reprocessing same documents
3. **Device Selection**: Use GPU for faster inference
4. **Quantization**: Use model quantization for reduced memory usage

## File Size Notes

⚠️ Large files in repository:
- `checkpoint-4200/optimizer.pt`: 52.10 MB
- `checkpoint-4308/optimizer.pt`: 52.10 MB

These exceed GitHub's 50 MB recommendation but are included for reproducibility.

## Citation

If you use this project in your research, please cite:

```bibtex
@misc{legalbotsum2024,
  title={Legal Document Summarization Bot},
  author={Your Name},
  year={2024},
  publisher={GitHub},
  howpublished={\url{https://github.com/Vivek4528/Legal-bot-Summarization-Bot}}
}
```

## License

This project is open source and available under the MIT License.

## Contributors

- **Project Lead**: Vivek4528
- **Institution**: [Your Institution/Project]
- **Report**: See `INTERDISCIPLINARY FINAL PROJECT REPORT (2).pdf` for detailed documentation

## References

- MBART: [Multilingual Denoising Pre-training for Neural Machine Translation](https://arxiv.org/abs/2001.08210)
- Llama: [LLaMA: Open and Efficient Foundation Language Models](https://arxiv.org/abs/2302.13971)
- LoRA: [LoRA: Low-Rank Adaptation of Large Language Models](https://arxiv.org/abs/2106.09685)
- ROUGE: [ROUGE: A Package for Automatic Evaluation of Summaries](https://www.aclweb.org/anthology/W04-1013.pdf)

## Support & Questions

For issues, questions, or suggestions:
1. Open an issue on GitHub
2. Check existing documentation
3. Review the Jupyter notebooks for implementation details

## Roadmap

- [ ] REST API endpoint for easy integration
- [ ] Web interface for document upload
- [ ] Support for more legal document types
- [ ] Multi-language support enhancement
- [ ] Real-time summarization pipeline
- [ ] Integration with legal databases

---

**Last Updated**: June 2024
**Repository**: https://github.com/Vivek4528/Legal-bot-Summarization-Bot
