AI-Based Web Content Extractor and Summarizer — Project Report



Tools used: n8n, LangChain (Basic LLM Chain), Groq API (Llama 3.3 70B)

Author: Osama Khan



Purpose of Each Node





When Chat Message Received (Chat Trigger): Captures the user's input — a webpage URL — through n8n's built-in chat interface, starting the workflow.

HTTP Request: Fetches the raw HTML of the webpage at the submitted URL using a GET request.

HTML (Extract HTML Content): Parses the fetched HTML and extracts the visible text content from the page body using a CSS selector.

Code (JavaScript): Cleans the extracted text by collapsing extra whitespace/line breaks and trimming it to a manageable length, preparing it for the language model.

Basic LLM Chain: Builds the summarization prompt, inserting the cleaned webpage text, and sends it to the connected chat model.

Groq Chat Model: Executes the actual summarization using Meta's Llama 3.3 70B model, hosted on Groq's low-latency inference API, and returns the result to the chat interface.





How the Data Is Extracted and Summarized



The user submits a URL through the chat interface. The HTTP Request node retrieves the page's raw HTML, which is then parsed by the HTML node to pull out visible text from the page body. Because the selector targets the entire body, this text can include navigation menus and sidebar links alongside the main article — a limitation addressed further below. The Code node then strips out excess whitespace and caps the text length to keep the payload efficient. This cleaned text is inserted into a fixed prompt template instructing the model to "summarize the following webpage content in 5 bullet points." Groq's Llama 3.3 70B model processes this prompt and returns a concise summary, which n8n automatically routes back into the chat interface as the final response.



What Was Learned During Implementation



Building this workflow required troubleshooting several real-world issues rather than following a purely linear tutorial. A local n8n install initially failed due to a Node.js version mismatch (v24 vs. n8n's supported v18–22), which was resolved by switching to a Dockerized deployment — a more reliable approach for isolating dependencies. Within the workflow itself, using expressions ({{ }}) correctly required care: prefixing a value with a stray = outside of expression mode caused an "Invalid URL" error. The most instructive bug was a default placeholder script left in the Code node, which silently passed through unmodified data instead of producing the expected cleanedText field — a reminder that "connected" doesn't always mean "correctly configured," and that verifying each node's actual output (not just its execution status) is essential before trusting a pipeline. Overall, the project reinforced the value of testing incrementally, node-by-node, rather than only running the full chain end-to-end.

