
![AI Life Cycle](https://github.com/saayam-for-all/ai/assets/36711143/c6294f2c-ee03-4d7d-8838-9b9ec5fb4ea7)

**Scope: **

Case 1

There are cases when help request is of type getting different URLs such as getting recipes of dishes- “How to prepare eggless cake?”

User enters the type of request in the system through text. The System’s Gen AI micro service extracts the keywords for search and uses search engine as Google search or Chat GPT to get relevant information.

This task can be enhanced by converting voice to text and feeding to search engine/ chat GPT.

Case 3: We need to support text translation into different language. Further enhance our service from text based to voiced based.

Case 2: We can have a chat bot for general enquiry through text. Further we can have voice to text conversion.


**Select:** 

Named Entity Recognition

Named Entity Recognition (NER) using Large Language Models (LLMs) is an effective way to identify and classify named entities within text. Leveraging pre-trained models like those available in the Hugging Face library makes this process straightforward. Here's a detailed guide on how to perform NER tasks using LLMs.

Applications of NER:
1.	Information Retrieval: Improving search engines and recommendation systems by understanding entities within queries and documents.
2.	Content Categorization: Automatically categorizing and tagging content.
3.	Customer Support: Extracting key information from customer inquiries to provide better responses.

This use case arises when help request is not physically available and the system needs to give valid response to the questions asked. The NER task of ML extract key words and supply this to search engine like Google or Chat GPT to get different response pertaining to the request.


Large Language Models (LLMs) like GPT-4 can perform translation tasks by leveraging their extensive training on multilingual text data. 
Translation with LLMs

1.Understanding Translation:Translation involves converting text from one language (source) to another (target) while preserving the       meaning, context, and nuances.Challenges include idiomatic expressions, cultural references, and context-specific meanings.

2.Using LLMs for Translation:LLMs, such as those based on the Transformer architecture, can perform translation by processing input       text and generating equivalent output text in another language.These models can handle various language pairs and are trained on       large multilingual datasets to understand linguistic patterns.

Steps for Translation with LLMs
1.	Input Preparation:Prepare the input text in the source language.Specify the target language for translation.
2.	Model Invocation:Use an LLM API or library to perform the translation.Provide necessary parameters such as source and target         languages, and input text.
3.	Output Handling:Process the translated text output.Handle post-processing if required for specific use cases (e.g.,         formatting).Example Using Hugging Face Transformers.Hugging Face provides a convenient interface to use pre-trained transformer         models for various NLP tasks, including translation.


