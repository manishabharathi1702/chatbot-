# Simple AI Chatbot in Google Colab

import random

# Predefined responses
responses = {
    "greeting": [
        "Hi there! 👋",
        "Hello! How can I help you?",
        "Hey! What's up?"
    ],
    "farewell": [
        "Goodbye! 👋",
        "See you later!",
        "Take care!"
    ],
    "how_are_you": [
        "I'm just a bot, but I'm doing great! How about you?",
        "Feeling chatty today 😄, how about you?",
        "All systems operational 🚀"
    ],
    "default": [
        "I'm not sure I understand 🤔",
        "Could you say that another way?",
        "Interesting... tell me more!"
    ]
}

# Keywords for detecting intents
keywords = {
    "greeting": ["hi", "hello", "hey"],
    "farewell": ["bye", "goodbye", "see you"],
    "how_are_you": ["how are you", "how's it going", "how r u"]
}

# Intent detection function
def get_intent(user_input):
    user_input = user_input.lower()
    for intent, keys in keywords.items():
        for word in keys:
            if word in user_input:
                return intent
    return "default"

# Chatbot loop for Colab
def chatbot():
    print("Chatbot 🤖: Hi! I'm your AI friend. Type 'quit' to exit.")
    while True:
        user_input = input("You: ")
        if user_input.lower() in ["quit", "exit", "bye"]:
            print("Chatbot 🤖:", random.choice(responses["farewell"]))
            break

        intent = get_intent(user_input)
        print("Chatbot 🤖:", random.choice(responses[intent]))

# Run chatbot
chatbot()
