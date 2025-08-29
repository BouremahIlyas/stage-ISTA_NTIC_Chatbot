# ISTA NTIC Virtual Assistant

This project is a **Streamlit-based virtual assistant** for the ISTA NTIC Beni Mellal, designed to provide information about the institution, its programs, admission requirements, and other related queries. It integrates a **natural language processing (NLP) model** and a **MySQL database** to interact with users and generate responses dynamically.

## Key Features:
1. **Streamlit Interface**:
   - Provides a user-friendly chat interface for interaction.
   - Displays conversation history between the user and the assistant.

2. **Database Integration**:
   - Connects to a MySQL database using credentials from a `.env` file.
   - Retrieves data about programs, admission requirements, and other institutional details.

3. **Natural Language Processing**:
   - Uses **LangChain** and **Google Generative AI (Gemini)** to process user queries and generate responses.
   - Dynamically generates SQL queries based on user input to fetch relevant data from the database.

4. **Session Management**:
   - Maintains session state for database connections, the language model, and chat history.

5. **Error Handling**:
   - Logs errors to a file (`app.log`) for debugging.
   - Provides fallback responses in case of issues with the database or language model.

6. **Customizable Prompts**:
   - Uses templates to define how SQL queries and responses are generated.
   - Adapts responses to the user's language (English, French, or Arabic).

7. **Environment Configuration**:
   - Loads sensitive information (e.g., database credentials, API keys) from a `.env` file for security.

## Workflow:
1. **Initialization**:
   - Loads environment variables and initializes the database connection and language model.
   - Displays a welcome message to the user.

2. **User Interaction**:
   - The user inputs a query through the chat interface.
   - The system processes the query, generates an SQL query, retrieves data from the database, and formats the response.

3. **Response Generation**:
   - The assistant uses the retrieved data and the language model to generate a natural, user-friendly response.

4. **Error Handling**:
   - If any component fails (e.g., database connection, language model), the system logs the error and provides an appropriate fallback response.

## Use Cases:
- Providing information about ISTA NTIC programs and modules.
- Explaining admission requirements and procedures.
- Answering general questions about the institution.

This project is a robust and interactive tool for assisting users with queries related to ISTA NTIC Beni Mellal.