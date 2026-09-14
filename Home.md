## GenAI Team Leads

Candidates can refer to this page for the GenAI team's current leads, including when filling in supervisor details on the supervisor portal.

- **Sameer Nagar**
- **Mustakim Shikalgar**

---

Welcome to the ai wiki!

Our Generative AI micro service uses all the previous historical data about the requests served and also comes up with a good prompt to interact with the latest generative AI tools/services like ChatGPT, BARD etc to come up with the helpful content that would be shown to the requestor of help and/or to the volunteers who are helping the requestor of the help.

Please refer to the Use Cases document in the Docs repo under the Wiki tab.

Since we prefer to use free resources, we plan to build a Langchain chatbot/agent that combines Huggingfaces free LLMs, Google latest information and also our custom data from our AWS S3. End user submitted help request will be used to generate the response. Initially we plant to take text based help request as the prompt and return a text based response. We need to support I18N in this process. Later on, we plan to take a voice based message and generate voice based response.
