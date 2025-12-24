# Python_Number_Guessing_Game
import random

print('🎮 Welcome to the Number Guessing Game! 🎮')

while True:
    print("\nChoose difficulty level:")
    print("1 - Easy (1 to 10, 5 attempts)   💚")
    print("2 - Medium (1 to 50, 7 attempts) ⭐")
    print("3 - Hard (1 to 100, 10 attempts) 🔴")

    difficulty = input("\n💥Enter 1, 2, or 3: ")

    if difficulty == '1':
        max_number = 10
        max_attempts = 5
        print(f"You chose easy!💚\nThe secret number is between 1 - {max_number}, and you have {max_attempts} attempts.\nGood luck!")
    elif difficulty == '2':
        max_number = 50
        max_attempts = 7
        print(f"You chose medium!⭐\nThe secret number is between 1 - {max_number}, and you have {max_attempts} attempts.\nGood luck!")
    elif difficulty == '3':
        max_number = 100
        max_attempts = 10
        print(f"You chose hard!🔴\nThe secret number is between 1 - {max_number}, and you have {max_attempts} attempts.\nGood luck!")
    else:
        max_number = 10
        max_attempts = 5
        print("Invalid choice. Defaulting to Easy.\nThe secret number is between 1 - {max_number}, and you have {max_attempts} attempts.\nGood luck!")

    number = random.randint(1, max_number)
    attempts = 0

    print(f"\nI'm thinking a number between 1 and {max_number}.")

    while attempts < max_attempts:
        user_input = input("Make a guess: 🤞\n")

        try:
            guess = int(user_input)
        except ValueError:
            print("😒 Invalid value! Please insert only a number.")
            continue

        attempts += 1

        if guess > number:
           print("Too high! Try again!")
        elif guess < number:
           print("Too low! Try again!")
        else:
           print(f"Correct! You guessed it in {attempts} attempts. 🎆🥇")
           break

        print(f"Attempts left: {max_attempts-attempts} left")

        if attempts == max_attempts and guess != number:
            print(f"\n💥 Game over! The number was {number}")

    play_again = input("\nDo you want to play again? (y/n): ").lower()
    if play_again != 'y':
        print("Thanks for playing! 🤗")
        print("Bye! 👋")
        break
