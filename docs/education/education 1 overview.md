---
sidebar_position: 1
---

import useBaseUrl from '@docusaurus/useBaseUrl';

# NLP Overview

**Definitions:**
1.  **Low resource language**: generally lost, historical, or uncommonly written languages with a limited amount of available digital data, making standard data-heavy ML techniques difficult. 
2.  **Pretraining**: the initial stages of training on massive, unlabeled datasets. 
3.  **Subwords**: smaller textual units like roots, prefixes, or common letter combinations/sounds that can be used to identify rare or unknown words.
4.  **Akkadian**: an ancient extinct Semitic language written using a cuneiform script; classic example of a low-resource language challenge for linguistic computational research.
5.  **Dependency parsing**: certain words may modify or relate to others, so this task maps out these grammatical combinations, such as adjectives _depending_ on nouns (objects). 
6.  **Lemmatization**: reduced inflected word forms to their **lemma**. 
7.  **Lemma**: The standardized dictionary form of a word from which its various inflected forms are derived. 
8. **Stemming**: The process of reducing words to a common stem, typically by removing prefixes or suffixes without necessarily considering grammatical context. Unlike lemmatization, stemming does not always produce a valid dictionary word. 
9. **Corpus**: A collection of written or spoken linguistic data used for computational analysis or model training
10. **Transfer learning**: A machine learning technique in which knowledge acquired during previous training is applied to a new task or dataset
11. **Fine-tuning**: The process of further training a pretrained model on a more specialized dataset to improve its performance on a particular language or task
12. **Transliteration**: The representation of text from one writing system using the characters of another writing system without necessarily translating its meaning.

## What is Natural Language Processing (NLP)?

**Natural Language Processing** (NLP) is an aspect of artificial intelligence that allows computers to read, “understand”, and write human language without relying on specific keywords or a predetermined script. It is the primary tool that allows machines to bridge the gap between how people talk and how computers “think” or calculate. **Large Language Models** (LLMs) like Claude, ChatGPT, Gemini, or DeepSeak heavily rely on this technology. Virtual assistants including Apple’s Siri have also used NLP since 2011, and it is also what allows translation tools to function properly. NLP, notably, does not necessarily include the creation of novel content as generative AI does, and is rather a broader field of computer science focused primarily on understanding or interpreting language through analyzing existing data. 

## How are NLP models trained?

Within **pretraining**, models must initially discover words and **subwords** using data-driven algorithms in a process known as **tokenization.** 

Rather than being “given” a form of a traditional dictionary, algorithms build vocabulary purely on statistics and frequency. This ability to find meanings even for novel words or words with previously unknown meanings is what allows NLP to be effective even when processing ancient or lost languages, including **Akkadian**. 

## How does NLP work? 

The mandatory generic processes for a trained NLP model to function are as follows:

Tokenization occurs first, where the system breaks the inputted text down.

**Vectorization** occurs next. Since computers cannot read the words embedded in data directly, the tokens are converted into numerical vectors that correspond to meaning and/or context.

Grammar analysis analyzes the sentence structure in order to break down grammatical rules. This could include something like classifying words as equivalent to modern concepts of subject/verb/objects in context and where in each sentence each classification is commonly placed. It also performs **dependency parsing.** They must also reduce words to root forms via **stemming** or **lemmatization**. 

Semantic analysis follows, where the meaning for these root words are derived in context. This may involve techniques like _word sense disambiguation_ (in cases of words having multiple meanings, deriving which one is most accurate to the context). _Named Entity Recognition_ spots recurring names, dates, and locations, which assists in context identification.

In modeling and inference, transformer neural networks are used to learn patterns from data to classify text or provide translations. In other cases, it may be used to detect sentiment or answer questions directly.

Transformer neural networks primarily utilize a computational mechanism known as attention. Rather than treating every surrounding token as equally significant, an attention mechanism allows the model to assign different mathematical weights to tokens based on their relevance to one another. 

Natural Language Generation (**NLG**) can then be used to convert calculated data back into human language and respond to a prompt.

## How does NLP work with low-resource languages?

One of the primary limitations of NLP is its reliance on available linguistic data. While languages such as English possess extensive digital corpora, low-resource languages often lack sufficient data for conventional training methods.

One solution is **transfer learning**, in which a previously trained model undergoes fine-tuning using a smaller, specialized corpus, allowing it to utilize previously acquired linguistic knowledge.

**Multilingual training** may also be utilized, particularly when languages share grammatical or morphological similarities. In the case of Akkadian, other Semitic languages, such as Hebrew and Arabic, may provide useful comparative information.

**Subword tokenization** additionally allows models to recognize recurring linguistic patterns within unfamiliar words by dividing them into smaller computational units.

## How can NLP be applied to ancient languages?

<img src={useBaseUrl('/img/tablet_example.webp')} style={{ width: 300 }} alt="Tablet Example" />
<img src={useBaseUrl('/img/transliteration_example.webp')} style={{ width: 500 }} alt="Transliteration Example" />

Before NLP can analyze ancient languages, surviving written records must be digitized or transliterated into a computationally accessible format.

Akkadian presents a particularly complex challenge because individual cuneiform signs may represent entire words, syllables, or semantic categories, with their interpretations often depending on context.

Once a sufficient corpus has been gained, NLP may be used for: 

*   **Automated transliteration**: converting ancient written signs into another writing system.
*   **Machine translation**: translating ancient texts into modern languages.
*   **Grammatical reconstruction**: identifying recurring syntactic and morphological patterns.
*   **Textual restoration**: predicting missing words or characters within damaged inscriptions.
*   **Semantic analysis**: identifying potential meanings of unfamiliar words through context.

## What are the limitations of NLP in reconstructing ancient languages?

Statistical relationships do not necessarily constitute linguistic understanding. Although NLP can identify recurring contextual patterns, it cannot completely decipher the historical meanings of unknown words. 

Surviving ancient texts may also be incomplete, physically damaged, or unrepresentative of everyday language, limiting the accuracy of computational interpretations.

Moreover, a distinction must be made between translation and decipherment. Translating a previously understood language is considerably easier than establishing the meaning of an unknown language or writing system.