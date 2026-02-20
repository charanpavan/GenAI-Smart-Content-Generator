# ==============================
# AI Smart Content Generator
# Using Gemini 2.5 Flash
# ==============================

import google.generativeai as genai
from getpass import getpass
import sys

# Secure API key input
api_key = getpass("Enter your Gemini API Key: ")

try:
    genai.configure(api_key=api_key)
except Exception as e:
    print("API configuration failed:", e)
    sys.exit()

# Use Gemini 2.5 Flash (latest stable fast model)
MODEL_NAME = "models/gemini-2.5-flash"

try:
    model = genai.GenerativeModel(MODEL_NAME)
except Exception as e:
    print("Model loading failed:", e)
    sys.exit()

def generate(prompt):
    try:
        response = model.generate_content(prompt)
        return response.text
    except Exception as e:
        return f"Error: {e}"

def main():
    print("="*50)
    print(" AI SMART CONTENT GENERATOR - GEMINI 2.5 ")
    print("="*50)

    while True:
        print("\n1. Explain a Topic")
        print("2. Summarize a Topic")
        print("3. Generate Quiz Questions")
        print("4. Exit")

        choice = input("Enter choice (1/2/3/4): ").strip()

        if choice == "4":
            print("Exiting program. Thank you!")
            break

        if choice not in ["1", "2", "3"]:
            print("Invalid choice. Try again.")
            continue

        topic = input("Enter topic: ").strip()

        if not topic:
            print("Topic cannot be empty.")
            continue

        if choice == "1":
            prompt = f"Explain {topic} clearly for a college student with simple examples."
        elif choice == "2":
            prompt = f"Summarize {topic} in 5 concise bullet points."
        elif choice == "3":
            prompt = f"Create 5 multiple-choice quiz questions with answers about {topic}."

        print("\nGenerating response...\n")
        result = generate(prompt)

        print("-"*60)
        print(result)
        print("-"*60)

if __name__ == "__main__":
    main()
