# python-chatbox
#An interactive AI chatbot built using Python and LangChain with OpenAI's GPT model. It allows users to ask questions and receive intelligent, real-time responses directly through the terminal.
import os
from dotenv import load_dotenv
from langchain_openai import ChatOpenAI

# Load environment variables
load_dotenv()

# Get API key
api_key = os.getenv("OPENAI_API_KEY")

if not api_key:
    print("Error: OPENAI_API_KEY not found!")
    print("Please add your API key to the .env file.")
    exit()

# Initialize AI model
llm = ChatOpenAI(
    model="gpt-4.1-mini",
    api_key=api_key,
    temperature=0.7
)

print("=" * 40)
print("       AI PYTHON CHATBOT")
print("=" * 40)
print("Type 'exit' to stop the chatbot.\n")

# Chat loop
while True:
    user_query = input("You: ").strip()

    if user_query.lower() == "exit":
        print("AI: Goodbye! 👋")
        break

    if not user_query:
        continue

    try:
        response = llm.invoke(user_query)
        print("AI:", response.content)

    except Exception as e:
        print("Error:", e)
