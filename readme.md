# MultiPDF Chat App

## Introduction
------------
The MultiPDF Chat App is a Python-based tool that enables interactive conversations with multiple PDF documents. By asking questions in natural language, users can receive relevant answers derived directly from the content of the uploaded files. The application leverages a language model to generate accurate and context-aware responses. Note that responses are limited to the information contained within the loaded PDFs.
## How It Works
------------
The application processes your queries through the following steps:

1. PDF Loading: Multiple PDF files are uploaded, and their text content is extracted.
2. Text Chunking: The extracted text is split into smaller, manageable segments for efficient processing.
3. Embedding Generation: A language model converts these text segments into vector representations (embeddings).
4. Similarity Matching: When a question is asked, the system compares it with the stored embeddings to find the most relevant text segments.
5. Response Generation: The selected segments are passed back to the language model, which formulates a response based on the relevant content.
## Dependencies and Installation
----------------------------
To install the MultiPDF Chat App, please follow these steps:

1. Clone the repository to your local machine.

2. Install the required dependencies by running the following command:
   ```
   pip install -r requirements.txt
   ```

3. Obtain an API key from OpenAI and add it to the `.env` file in the project directory.
```commandline
OPENAI_API_KEY=your_secrit_api_key
```

## Usage
-----
To use the MultiPDF Chat App, follow these steps:

1. Ensure that you have installed the required dependencies and added the OpenAI API key to the `.env` file.

2. Run the `main.py` file using the Streamlit CLI. Execute the following command:
   ```
   streamlit run app.py
   ```

3. The application will launch in your default web browser, displaying the user interface.

4. Load multiple PDF documents into the app by following the provided instructions.

5. Ask questions in natural language about the loaded PDFs using the chat interface.

## Contributing
------------
This repository is intended for educational purposes and does not accept further contributions. It serves as supporting material for a YouTube tutorial that demonstrates how to build this project. Feel free to utilize and enhance the app based on your own requirements.

## License
-------
The MultiPDF Chat App is released under the [MIT License](https://opensource.org/licenses/MIT).