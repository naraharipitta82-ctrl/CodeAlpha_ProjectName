import random

def play_hangman():
    words = ['python', 'google', 'colab', 'coding', 'script']
    word = random.choice(words)
    guessed_letters = []
    attempts = 6

    print('Welcome to Hangman!')

    while attempts > 0:
        display_word = [letter if letter in guessed_letters else '_' for letter in word]
        print('\nWord: ' + ' '.join(display_word))
        print(f'Attempts remaining: {attempts}')
        print(f'Guessed letters: {", ".join(guessed_letters)}')

        if '_' not in display_word:
            print('Congratulations! You won!')
            break

        guess = input('Guess a letter: ').lower()

        if not guess.isalpha() or len(guess) != 1:
            print('Invalid input. Please enter a single letter.')
            continue

        if guess in guessed_letters:
            print(f'You already guessed "{guess}".')
            continue

        guessed_letters.append(guess)

        if guess in word:
            print(f'Good job! "{guess}" is in the word.')
        else:
            attempts -= 1
            print(f'Sorry, "{guess}" is not in the word.')

    if attempts == 0:
        print(f'\nGame over! The word was "{word}".')

play_hangman()
# CodeAlpha_ProjectName