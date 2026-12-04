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

## Planning AI Applications

### Use Case Evaluation

*Why do you want to build this application?* The decision is often a response to risks and opportunities.

A few levels of risks, ordered from high to low:
1. *If you don't do this, competitors with AI can make you obsolete.* More common for businesses involving document processing and information aggregation. Also common for creative work such as advertising, web design and image production.

2. *If you don't do this, you'll miss opportunities to boost profits and productivity.* AI can customize user experience, help with internal communication, market research, and competitor tracking.

3. *You're unsure where AI will fit into your business yet, but you don't want to be left behind.* If you can afford it you should invest resources into understanding how a new technology can impact your business.

Once you found a reason to develope this use case, you might consider whether you have to build it yourself.
- If AI poses an existential threat to your business → do it in-house.
- If it is used to boost profits → you may have buy options that can save you time and money while giving you better performance.

---

#### The role of AI and humans in the application

3 different ways AI can be used in a product:

1. *Critical or complementary*: If an app can still work without AI. The more critical AI is to the application, the more accurate and reliable the AI part has to be.

2. *Reactive or proactive*: A reactive feature shows its responses in reaction to users' requests or specific actions so they usually, but not always, need to happen fast. A proactive feature shows its responses when there's an opportunity for it. They can be precomputed and shown opportunistically.

3. *Dynamic or static*: Dynamic features are updated continually with user feedback, whereas static features are updated periodically.

*Human-in-the-loop*: Involving humans in AI's decision-making processes.

---

#### AI product defensibility

In AI, there are generally three types of competitive advantages: technology, data, and distribution.

---

### Setting Expectations

The next step is to figure out what success looks like. Use latency metrics and cost metrics.

---

### Milestone Planning

Now you need a plan to achieve these goals. The stronger the off-the-shelf models, the less work you'll have to do.

---

### Maintenance

Maintenance of an AI product has the added challenge of AI's fast pace of change.

Many changes are good. The limitations of many models are being addressed. 

However, even these good changes can cause friction in your workflows. You'll have to constantly be on your gaurd and run a cost-benefit analysis of each technology investment.

Some changes are easier to adapt to like converging to the same API.

Some changes are harder to adapt to like compute availability.

Some changes can be fatal. If you build your product on top of a model trained using other people's data, can you be certain that your product's IP will always belong to you?

## The AI Engineering Stack

To best understand AI engineering and how it differs from traditional ML engineering, the following section breaks down different layers of the AI application building process.

### Three Lyers of the AI Stack

There are three layers to any AI application stack. When developing an AI application, you'll likely start from the top layer and move down as needed:

1. *Application development* It involves providing a model with good prompts and necessary context.

2. *Model development* This layer provides tooling for developing models, including frameworks for modeling, training, finetuning, and inference optimization.

3. *Infrastructure* It includes tooling for model serving, managing data and compute, and monitoring.

---

### AI Engineering vs. ML Engineering

At a high level, it differs in 3 major ways:
1. AI engineering focuses less on modeling and training, and more on model adaptation.
2. AI engineering works with models that are bigger and consume more compute resources.
3. AI engineering works with models that can produce open-ended outputs which are harder to evaluate.

Model adaptation techniques can be divided into two categories, depending on whether they require updating model weights.
1. *Prompt-based techniques* which adapt a model by giving it instructions and context instead of changing the model itself. It might not be enough for complex tasks or applications with strict performance requirements.
2. *Finetuning* requires updating model weights.

Let's see how each application development layer has changed with AI engineering.

---

#### Model development

Model development is the layer most commonly associated with traditional ML engineering. It has 3 main responsibilities:

1. *Modeling and training* Developing ML models requires specialized ML knowledge like different types of ML algorithms, etc. Although with the availability of foundation models, ML knowledge is no longer a must-have for building AI applications.

    *Pre-training* refers to training a model from scratch. Takes a long time and a small mistake can incure a significant financial loss.

    *Finetuning* means continuing to train a previously trained model. Requires fewer resources.

    *Post-training* and finetuning are the same and can be used interchangeably. It's usually post-training when it's done by the model developers and finetuning when it's done by application developers.

    If you teach a model what to do via the context input into the model, you're doing prompt engineering, not training.

2. *Dataset engineering* refers to curating, generating, and annotating the data needed for training and adapting AI models. 

    In traditional ML engineering, most cases are close-ended--a model's output can be among predefined values. Foundationa models, however, are open-ended. So data annotations is a much bigger challenge for AI engineering.

    ML engineering works more with tabular data, whereas foundation models work with unstructured data.

    How much data you need in each technique:

    Training a model from scratch > finetuning > prompt engineering

3. *Inference optimization* means making models faster and cheaper. 

---

#### Application development

With traditional ML engineering the model quality was a differentiation. With foundation models differentiation must be gained throught the application development process.

The application development layer consists of these responsibilites:

1. *Evaluation* is needed to select models, to benchmark progress, to determine whether an application is ready for deployment. 

    The challenges of evaluating foundation models arise from their open-ended nature and expanded capabilities.

    Also a system that performs poorly with one technique might perform much better with another and this also makes evaluation harder.

2. *Prompt engineering* is about getting AI models to express the desirable behaviors from the input alone, without changing the model weights.

    For complex task with long context, you might also need to provide the model with a memory management system so that the model can keep track of its history.

3. *AI interface* means creating an interface for end users to interact with your AI application.

    You can serve your AI applications as standalone products or embed them into other products, including products developed by other people.

---

### AI Engineering vs. Full-Stack Engineering

The increased emphasis on application development, especially on interfaces, brings AI engineering closer to full-stack development. 

An advantage that full-stack engineers have over traditional ML engineers is their ability to quickly turn ideas into deoms, get feedback, and iterate.

**ML Engineering**: Data → Model → Product

**AI Engineering**: Product → Data → Model

In traditional ML engineering, model development and product development are often disjointed processes. However, with foundation models, AI engineers tend to be much more involved in building the product.
