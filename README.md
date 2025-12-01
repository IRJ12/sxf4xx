import random
r = random.randint(1, 1000)
print("Welcome to number guessing game!!!")
while True:
    guess = int(input("Guess a number from 1 to 1000: "))
    if (guess == r):
        print("Yay!! You got it right.")
        break
    elif(guess> r):
        print("Oh no!! Too high. Try again.")
    else:
        print("Oh no!! Too low. Give another guess.")
        
