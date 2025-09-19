# word-guess[word_guess.py](https://github.com/user-attachments/files/22418924/word_guess.py)
# word_guess.py
import random
words = ["python", "kitob", "talaba", "kompyuter", "oyin"]
word = random.choice(words)
print("So'z topish o'yini!")
guessed = "_" * len(word)
attempts = 5

while attempts > 0 and guessed != word:
    print("So'z:", guessed)
    letter = input("Harf kiriting: ")
    if letter in word:
        new = ""
        for i in range(len(word)):
            if word[i] == letter:
                new += letter
            else:
                new += guessed[i]
        guessed = new
        print("To'g'ri harf!")
    else:
        attempts -= 1
        print("Xato! Qolgan urinishlar:", attempts)

if guessed == word:
    print("Tabriklaymiz! So'z:", word)
else:
    print("Yutqazdingiz! So'z:", word)
