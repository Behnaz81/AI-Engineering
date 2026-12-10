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