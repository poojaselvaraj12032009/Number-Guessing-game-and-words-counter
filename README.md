
import random
from collections import Counter
import string

def number_guessing_game():
    print("\n--- Number Guessing Game ---")
    number = random.randint(1, 100)
    attempts = 0
    score = 100

    while True:
        guess = int(input("Guess a number (1-100): "))
        attempts += 1

        if guess == number:
            print("Correct! You won!")
            print("Attempts:", attempts)
            print("Your Score:", score)
            break
        elif guess < number:
            print("Too low!")
        else:
            print("Too high!")

        score -= 10

        if attempts == 10:
            print("Game Over! Number was:", number)
            print("Your Score:", max(score, 0))
            break


def word_counter():
    print("\n--- Word Counter ---")
    filename = input("Enter text file name: ")

    try:
        with open(filename, "r") as file:
            text = file.read().lower()

        words = text.split()
        words = [word.strip(string.punctuation) for word in words]
        words = [word for word in words if word]

        frequency = Counter(words)

        print("Total Words:", len(words))
        print("Word Frequency:")

        for word, count in frequency.items():
            print(word, ":", count)

    except FileNotFoundError:
        print("File not found!")


while True:
    print("\n1. Number Guessing Game")
    print("2. Word Counter")
    print("3. Exit")

    choice = input("Enter your choice: ")

    if choice == "1":
        number_guessing_game()
    elif choice == "2":
        word_counter()
    elif choice == "3":
        print("Thank you!")
        break
    else:
        print("Invalid choice!")
# Number-Guessing-game-and-words-counter