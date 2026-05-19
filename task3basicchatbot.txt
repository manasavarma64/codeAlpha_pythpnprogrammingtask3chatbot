# Basic Chatbot

print("Hello! I am your chatbot. Type 'bye' to exit.")

while True:
    user_input = input("You: ").lower()

    if user_input == "hello":
        print("Chatbot: Hi there! How are you?")
    elif user_input == "how are you":
        print("Chatbot: I'm just a program, but I'm doing great! How about you?")
    elif user_input == "what is your name":
        print("Chatbot: I'm a simple Python chatbot.")
    elif user_input == "bye":
        print("Chatbot: Goodbye! Have a nice day.")
        break
    else:
        print("Chatbot: Sorry, I don't understand that.")
