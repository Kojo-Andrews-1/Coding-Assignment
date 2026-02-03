#include <iostream>
#include <cstdlib> // for rand() and srand()
#include <ctime>   // for time()

int main() {
    // Seed the random number generator with the current time
    std::srand(static_cast<unsigned>(std::time(0)));

    // Generate a random number between 1 and 100
    int secretNumber = std::rand() % 100 + 1;
    int guess = 0;
    int numberOfTries = 0;

    std::cout << "Welcome to the Number Guessing Game!" << std::endl;
    std::cout << "I've selected a number between 1 and 100." << std::endl;

    // Game loop
    do {
        std::cout << "Enter your guess: ";
        std::cin >> guess;
        numberOfTries++;

        if (guess < secretNumber) {
            std::cout << "Too Low! Try again." << std::endl;
        } else if (guess > secretNumber) {
            std::cout << "Too High! Try again." << std::endl;
        } else {
            std::cout << "Congratulations! You've guessed the number " << secretNumber 
                      << " in " << numberOfTries << " tries!" << std::endl;
        }

    } while (guess != secretNumber);

    return 0;
}
