#include <stdio.h>
#include <string.h>
#include <stdlib.h>
#include <time.h>

#define MAX_INPUT 100
#define MAX_NAME 50


void respond(const char *input, const char *userName) {
    // Random response selection
    const char *greetings[] = {
        "Hello! How can I help you today?",
        "Hi there! What can I do for you?",
        "Greetings! How may I assist you?",
        "Hey! What's on your mind?",
        "Howdy! How can I help you?"
    };

    const char *feelings[] = {
        "I'm just a program, but thanks for asking! How about you?",
        "I don't have feelings, but I'm here to help you!",
        "I'm doing well, thank you! What about you?",
        "I'm here and ready to chat! How are you?",
        "Feeling great, thanks for asking! What about you?"
    };

    const char *nameResponses[] = {
        "I am a simple chatbot created in C.",
        "You can call me Chatbot!",
        "I don't have a name, but you can call me whatever you like!",
        "I'm just a friendly program here to assist you!",
        "You can think of me as your virtual assistant!"
    };

    const char *relationshipResponses[] = {
        /*"No, I don't have a girlfriend. I'm just a chatbot!",
        "I don't have personal relationships, but I'm here for you!",
        "Nope, I'm single and focused on chatting with you!",
        "I'm all about helping you, no time for relationships!",
        "I'm just a chatbot, so no romantic interests here!"*/
        "I have one , but i dont think you have one!!"
    };

    const char *hobbyResponses[] = {
        "I enjoy learning about different hobbies! What about you?",
        "I think reading is a great hobby! Do you like to read?",
        "I don't have hobbies, but I love chatting with you about yours!",
        "Hobbies are fascinating! What do you enjoy doing?",
        "I find it interesting to hear about people's hobbies!"
    };

    const char *foodResponses[] = {
        "I don't eat, but I hear pizza is quite popular!",
        "I love hearing about food! What's your favorite dish?",
        "I think sushi is fascinating! Do you like it?",
        "Food is a great topic! What do you enjoy eating?",
        "I can't taste food, but I love to hear about it!"
    };

    const char *weatherResponses[] = {
        "I don't experience weather, but I hope it's nice where you are!",
        "Weather can be so interesting! How's it looking today?",
        "I can't feel the weather, but I hope it's pleasant for you!",
        "Weather talk is always fun! What's the forecast?",
        "I love hearing about the weather! Is it sunny or rainy?"
    };

    const char *jokes[] = {
       "You are the joke!!",
       "you don't have a girlfriend and thats the joke!!",
       "ENGINEERING!!"
    };
    const char *darkJokes[] = {
    "Why don't skeletons fight each other? They don't have the guts.",
    "Why don't some couples go to the gym? Because some relationships don't work out.",
    "I have a joke about a funeral, but it's dead on arrival.",
    "I have a joke about procrastination, but I'll tell you later.",
};

    const char *colorResponses[] = {
        "I don't see colors, but I hear blue is quite calming! What's your favorite color?",
        "Colors are fascinating! Do you have a favorite?",
        "I think colors can express so much! What's yours?",
        "I love hearing about colors! What's your favorite one?",
        "Colors are interesting! Do you prefer warm or cool colors?"
    };

    const char *movieResponses[] = {
        "I don't watch movies, but I've heard 'Inception' is a mind-bender! What's your favorite?",
        "Movies can be so entertaining! Do you have a favorite genre?",
        "I think 'The Matrix' is a classic! What about you?",
        "I love hearing about movies! What's the last one you watched?",
        "I can't watch movies, but I enjoy hearing about them! What's your favorite?"
    };

    const char *purposeResponses[] = {
        "My purpose is to assist you and provide information!",
        "I'm here to chat and help you with your questions!",
        "I exist to make your day a little brighter!",
        "My goal is to provide you with a friendly conversation!",
        "I'm designed to assist and entertain you!"
    };

    const char *interestingFactResponses[] = {
        "Did you know that honey never spoils? Archaeologists have found pots of honey in ancient Egyptian tombs that are over 3000 years old and still perfectly edible!",
        "Here's a fun fact: octopuses have three hearts and blue blood!",
        "Did you know that a group of flamingos is called a 'flamboyance'?",
        "Here's something interesting: bananas are berries, but strawberries aren't!",
        "Did you know that wombat poop is cube-shaped? It helps them mark their territory!"
    };

    // Check for user input and respond accordingly
    if (strstr(input, "hello") != NULL || strstr(input, "hi") != NULL || strstr(input, "greetings") != NULL) {
        printf("Chatbot: %s\n", greetings[rand() % (sizeof(greetings) / sizeof(greetings[0]))]);
    } else if (strstr(input, "how are you") != NULL || strstr(input, "how do you feel") != NULL || strstr(input, "what's up") != NULL) {
        printf("Chatbot: %s\n", feelings[rand() % (sizeof(feelings) / sizeof(feelings[0]))]);
    } else if (strstr(input, "what is your name") != NULL || strstr(input, "do you have a name") != NULL || strstr(input, "what should I call you") != NULL) {
        printf("Chatbot: %s\n", nameResponses[rand() % (sizeof(nameResponses) / sizeof(nameResponses[0]))]);
    } else if (strstr(input, "do you have a girlfriend") != NULL || strstr(input, "are you in a relationship") != NULL || strstr(input, "do you have a partner") != NULL) {
        printf("Chatbot: %s\n", relationshipResponses[rand() % (sizeof(relationshipResponses) / sizeof(relationshipResponses[0]))]);
    } else if (strstr(input, "what is your favorite hobby") != NULL ||
               strstr(input, "what hobbies do you have") != NULL ||
               strstr(input, "do you have any hobbies") != NULL ||
               strstr(input, "what do you like to do in your free time") != NULL) {
        printf("Chatbot: %s\n", hobbyResponses[rand() % (sizeof(hobbyResponses) / sizeof(hobbyResponses[0]))]);
    } else if (strstr(input, "what is your favorite food") != NULL ||
               strstr(input, "what do you like to eat") != NULL ||
               strstr(input, "what is your favorite dish") != NULL ||
               strstr(input, "do you have a favorite meal") != NULL) {
        printf("Chatbot: %s\n", foodResponses[rand() % (sizeof(foodResponses) / sizeof(foodResponses[0]))]);
    } else if (strstr(input, "what is the weather like") != NULL ||
               strstr(input, "how is the weather") != NULL ||
               strstr(input, "is it sunny today") != NULL ||
               strstr(input, "what is the forecast") != NULL) {
        printf("Chatbot: %s\n", weatherResponses[rand() % (sizeof(weatherResponses) / sizeof(weatherResponses[0]))]);
    } else if (strstr(input, "tell me a joke") != NULL ||
               strstr(input, "make me laugh") != NULL ||
               strstr(input, "do you know any jokes") != NULL) {
        printf("Chatbot: %s\n", jokes[rand() % (sizeof(jokes) / sizeof(jokes[0]))]);
    } else if (strstr(input, "what is your favorite color") != NULL ||
               strstr(input, "do you have a favorite color") != NULL ||
               strstr(input, "what color do you like") != NULL) {
        printf("Chatbot: %s\n", colorResponses[rand() % (sizeof(colorResponses) / sizeof(colorResponses[0]))]);
            }else if (strstr(input, "tell me a dank joke") != NULL ||
             strstr(input, "do you know any dank jokes") != NULL ||
             strstr(input, "give me a dank joke") != NULL ||
                    strstr(input, "tell me a dark joke") != NULL ||
             strstr(input, "do you know any dark jokes") != NULL ||
             strstr(input, "give me a dark joke") != NULL) {
        printf("Chatbot: %s\n", darkJokes[rand() % (sizeof(darkJokes) / sizeof(darkJokes[0]))]);
    } else if (strstr(input, "what is your favorite movie") != NULL ||
               strstr(input, "do you like movies") != NULL ||
               strstr(input, "what is a good movie") != NULL) {
        printf("Chatbot: %s\n", movieResponses[rand() % (sizeof(movieResponses) / sizeof(movieResponses[0]))]);
    } else if (strstr(input, "what is your purpose") != NULL ||
               strstr(input, "why do you exist") != NULL ||
               strstr(input, "what can you do") != NULL) {
        printf("Chatbot: %s\n", purposeResponses[rand() % (sizeof(purposeResponses) / sizeof(purposeResponses[0]))]);
    } else if (strstr(input, "tell me something interesting") != NULL ||
               strstr(input, "do you have any fun facts") != NULL ||
 strstr(input, "share an interesting fact") != NULL) {
        printf("Chatbot: %s\n", interestingFactResponses[rand() % (sizeof(interestingFactResponses) / sizeof(interestingFactResponses[0]))]);
    } else {
        printf("Chatbot: I'm sorry, I didn't understand that. Can you ask me something else?\n");
    }
}

int main() {
    char input[MAX_INPUT];
    char userName[MAX_NAME];

    srand(time(NULL)); // Seed for random number generation

    printf("Chatbot: Hello! What's your name?\n");
    fgets(userName, sizeof(userName), stdin);
    userName[strcspn(userName, "\n")] = 0; // Remove newline character

    printf("Chatbot: Nice to meet you, %s! How can I assist you today?\n", userName);

    while (1) {
        printf("You: ");
        fgets(input, sizeof(input), stdin);
        input[strcspn(input, "\n")] = 0; // Remove newline character

        if (strcmp(input, "exit") == 0) {
            printf("Chatbot: Goodbye! Have a great day!\n");
            break;
        }

        respond(input, userName);
    }

    return 0;
}
