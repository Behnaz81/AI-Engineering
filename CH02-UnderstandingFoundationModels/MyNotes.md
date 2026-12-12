# Chapter 2. Understanding Foundation Models

Differences in foundation models can be traced back to decisions about training data, model architecture and size, and how they are post-trained to align with human preferences.

## Training Data

If you want a model to improve on certain task, you might want to include more data for that task in the training data. However providing suffcient data for training a large model isn't easy and it can be expensive. Therefore model developers often rely on available data, even if this data doesn't exactly meet their needs.

Using available data may lead to models that perform well on tasks present in the training data but not necessarily on the tasks you care. To address this issue it's crucial to curate datasets that align with your specific needs.

### Multilanguage Models

Reasons that LLMs can not perform well on some languages:
1. Under-representation in some datasets like Common Crawl
2. The language's structure makes it a hard language for a model to learn

NewsGaurd found that ChatGPT is more willing to produce misinformation in Chinese than in English.

Models may be slower and more expensive for non-English languages.

To address this, many models have been trained to focus on non-English languages like Chinese.

---

### Domain-Specific Models

Even though general-purpose foundation models can answer everyday questions about different domains, they are unlikely to perform well on domain-specific tasks, especially if they never saw these tasks during training. Two examples of domain-specific tasks are drug discovery and cancer screening which need much more private data like X-rays. For such usecases you may need to train specific-domain models.

## Modeling

Before training a model the architecture to be used should be determined.

### Model Architecture

The most dominant architecture for language-based foundation models: transformer which is based on the attention mechanism.

#### Transformer architecture

**Seq2seq** models contain:
1. An *encoder* that processes inputs and generates a final hidden state which is a summary of all inputs.
2. A *decoder* that processes the final hidden state and generates outputs sequentially.
Outputs and inputs are sequences of tokens.

Classical seq2seq models, use RNNs as their encoder and decoder.

There are 2 problems with seq2seq:

1. The output is generated using only the final hidden state of the input. This limits the quality of the generated outputs.

2. Because of using RNNs both input processing and output generation are done sequentially, making it slow for long sequences.

Tramsformers solved this issue by removing RNNs and using attention mechanism. The *attention* mechanism allows the model to weigh the importance of different input tokens when generating each output token. The attention mechanism can also be used with other architectures.

Steps of inference for transformer-based language models:
1. *Prefill*: The model processes the input tokens in parallel and generates the intermediate state necessary to generate the first output token.

2. *Decode*: The model generates one output token at a time.
