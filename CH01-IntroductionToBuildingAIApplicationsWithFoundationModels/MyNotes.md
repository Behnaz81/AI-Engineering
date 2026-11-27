# Chapter 1. Introduction to Building AI Applications with Foundation Models

Training LLMs require data, compute resources, and specialized talent that only a few organizations can afford. 

*Models as a service*: models developed by these few organizations are made available for others to use as a service.

*AI engineering*: The process of building applications on top of readily available models.

## The Rise of AI Engineering

### From Language Models to Large Language Models

#### Language models

A *language model* encodes statistical information about one or more languages. This information tells us how likely a word is to appear in a given context.

*Token*: The basic unit of a language model. A token can be a character, a word or a part of a word (like -tion), depending on the model.

*Tokenization*: The process of breaking the original text into tokens.

*Model's vocabulary*: The set of all tokens a model can work with.

The tokenization method and vocabulary size are decided by model developers.

Why do language models use *token* as their unit instead of *word* or *character*?
1. Tokens allow the model to break words into meaningful components.
2. There are fewer unique tokens than uniqe words.
3. Tokens help the model process unknown words.

Types of language models based on what information they can use to predict a token:
|Type|Prediction based on... | Application | Example |
|----|-----------------------|-------------|---------|
|**Masked language model**|context from both before and after the missing tokens| non-generative tasks such as sentiment analysis and text classification | BERT|
|**Autoagressive language models**|only the preceding tokens|text generation||

*Generative model*: A model that can generate open-ended outputs, meaning a system can construct infinite possible responses using its fixed, finite vocabulary.

#### Self-supervision

*What makes the LLMs so special that made them the center of scaling approach?* LMs can be trained using self-supervision, while many other models require supervision.

Supervision refers to the process of training ML algorithms using labeled data, which can be expensive and slow to obtain.

In self-supervised learning, labels are inferred from the input data. Language models can learn from text sequences without requiring any labeling.

A model's size is typically measured by its number of parameters. A *parameter* is a variable within an ML model that is updated through the training process.

*Why do larger models need more data?* Larger models have more capacity to learn, and, therefore, would need more training data to maximize their performance. You can train a large model on a small dataset too, but it'd be a waste of compute.

---

### From Large Language Models to Foundation Models

*Foundation models*: They can be built upon for different needs like Gemini and GPT-4V. 

*Multimodal model*: A model that can work with more than one data modality. A generative multimodal model is also called a large multimodal model (LMM).

*Embedding models*: They are vectors that aim to capture the meanings of the original data.

3 common AI engineering techniques that you can use to adapt a model to your needs: Prompt engineering, RAG, finetuning.

*Prompt engineering*: Crafting detailed instructions with examples of the desirable product descriptions.

*Retrieval-augmented generation (RAG)*: Using a database to supplement the instructions.

---

### From Foundation Models to AI Engineering

Factors for the rapid growth of AI engineering:
1. General-purpose AI capabilities
2. Increased AI investments
3. Low entrance barrier to building AI applications

## Foundation Model Use Cases

46

68