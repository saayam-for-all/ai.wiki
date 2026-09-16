> This page records the approach taken during the 2024 planning phase of the Generative AI microservice, when the intended direction was fine tuned Hugging Face models for named entity recognition and translation. It is kept as the design history of that phase. It does not describe the services now in production, which are specified in GenAI Services Specification.


![AI Life Cycle](https://github.com/saayam-for-all/ai/assets/36711143/c6294f2c-ee03-4d7d-8838-9b9ec5fb4ea7)

**Scope:**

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
1.	Understanding Translation:
o	Translation involves converting text from one language (source) to another (target) while preserving the meaning, context, and nuances.
o	Challenges include idiomatic expressions, cultural references, and context-specific meanings.
2.	Using LLMs for Translation:
o	LLMs, such as those based on the Transformer architecture, can perform translation by processing input text and generating equivalent output text in another language.
o	These models can handle various language pairs and are trained on large multilingual datasets to understand linguistic patterns.
Steps for Translation with LLMs
1.	Input Preparation:
o	Prepare the input text in the source language.
o	Specify the target language for translation.
2.	Model Invocation:
o	Use an LLM API or library to perform the translation.
o	Provide necessary parameters such as source and target languages, and input text.
3.	Output Handling:
o	Process the translated text output.
o	Handle post-processing if required for specific use cases (e.g., formatting).
Example Using Hugging Face Transformers
Hugging Face provides a convenient interface to use pre-trained transformer models for various NLP tasks, including translation.


**Adapt and align model:**

  There are base models which are pretrained on unstructured data provided by third party like Hugging Face and Open AI. These are generalized models for different task. 
   1.We can use these base models of Hugging Face and Fine tune these models with our data.
   2.  We can use Lang chain wrappers for these LLMs of Hugging Face/ Open AI and build our use case.

A demo of Hugging Face Models for Named Entity Recognition task and Translation is below.

<img width="1584" alt="image" src="https://github.com/saayam-for-all/ai/assets/36711143/238c8d32-9258-4e77-b96b-0659f3a4de05">
<img width="1293" alt="image" src="https://github.com/saayam-for-all/ai/assets/36711143/c129b2b4-7fbd-4056-8761-b6e51299805c">


**Evaluate:**

Evaluating NER models, especially those based on LLMs, involves calculating precision, recall, and F1-score to understand their performance comprehensively. These metrics provide insights into the model's accuracy in identifying entities, its ability to capture all relevant entities, and the balance between precision and recall. Using libraries like Hugging Face's datasets simplifies the computation of these metrics and allows for easy integration into the evaluation workflow.

Evaluation Tools and Libraries
•	Seqeval: A popular library for evaluating sequence labeling tasks such as NER.
•	Scikit-learn: Provides utilities for computing precision, recall, and F1-score.
•	Hugging Face Datasets: Offers integrated metrics for various NLP tasks.


<img width="1584" alt="image" src="https://github.com/saayam-for-all/ai/assets/36711143/9a0a654c-fd24-414c-95b6-8311a2cd56aa">


**Application Integration:**

1. Optimize and Deploy model for Inference: 


Optimizing a Gen AI model involves a combination of techniques including quantization, pruning, distillation, using sparse models, leveraging hardware accelerators, optimizing the data pipeline, and employing mixed precision training. By applying these strategies, you can significantly improve the efficiency and performance of your Generative AI models, making them suitable for deployment in production environments.

Distillation
Knowledge distillation transfers the knowledge from a large "teacher" model to a smaller "student" model, which is faster and requires fewer resources for inference.
Example:
1.	Train the teacher model (large model).
2.	Train the student model using the outputs of the teacher model.
Distillation Frameworks:
•	Hugging Face's transformers library provides tools for model distillation.

Hardware Acceleration
Leverage hardware accelerators like GPUs, TPUs, or custom AI accelerators for faster inference.


<img width="614" alt="image" src="https://github.com/saayam-for-all/ai/assets/36711143/78952af5-7e61-4d72-ade8-f3721d379108">

Deploying a Generative AI model on Kubernetes involves containerizing the model, creating Kubernetes resources, and managing the deployment. 

2.Augment Model


The Gen AI task for NER should be integrated with either ChatGPT or Google search.
Integrating a Gen AI application with ChatGPT involves setting up the Gen AI model, deploying it, and creating a seamless interface to communicate with both the Gen AI model and ChatGPT. By using REST APIs and web frameworks, you can create a robust and interactive LLM application that leverages the strengths of both ChatGPT and your custom Gen AI model.



