<img width="1013" height="723" alt="image" src="https://github.com/user-attachments/assets/b2f65d39-f5e9-4fbc-b574-2691e6faff25" /># Infinity-Dice-Game
 a simple dice game that stretches to infinity and lets you quit the game if you want.
 

import random
import time

print("🎲 Welcome to Infinity Dice 🎲")

def Rolldice(no_of_sides):
    tries = 0
    while tries < 3:   # 3 tries per round
        roll = random.randint(1, no_of_sides)
        print(f"👉 Roll {tries+1}: You rolled a {roll}")
        tries += 1
    return roll  # returning the last roll (optional)

# Main game loop
while True:
    no_of_sides = int(input("\nHow many sides should the dice have? "))

    if no_of_sides < 2:
        print("⚠️ Too low! A dice must have at least 2 sides.")
        continue
    elif no_of_sides > 1000000:
        print("⚠️ Whoa! That’s too many sides. Try something smaller.")
        continue
    
    print(f"\n🎲 Rolling a {no_of_sides}-sided dice... You get 3 tries this round!")
    Rolldice(no_of_sides)

    # Ask if user wants to play again
    play_again = input("\nDo you want to roll again? (yes/no): ").lower()
    if play_again != "yes":
        print("👋 Thanks for playing Infinity Dice! Come back soon!")
        break
    else:
        print("🔄 Starting a new round...")
        time.sleep(1)
