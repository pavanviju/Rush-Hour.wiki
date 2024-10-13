This guide will help you set up and run the "Rush Hour" game. Follow the steps below to ensure everything is installed correctly.

1. Clone the Repository
   To get started, clone the repository to your local machine using the following command: git clone https://github.com/pavanviju/Rush-Hour.git
   This command creates a local copy of the repository in a folder named "Rush Hour.

2. Navigate to the Project Directory
   Change to the project directory: cd Rush-Hour

3. Set Up a Virtual Environment (Optional but Recommended)
   Creating a virtual environment helps manage dependencies specific to this project. To create a virtual environment, run: python -m venv my_venv

4. Install Required Packages
   Before running the game, you need to install the necessary packages. The main packages required are pygame and Pillow. You can install them using pip 
   with the following commands: pip install pygame
   pip install Pillow

   pygame: This library is essential for running the game, as it handles graphics, sound, and user input.
   Pillow: This library is used for image processing and helps manage any images used in the game.

5. Directory Structure and Files
   The project includes the following directories and files:

   Rush Hour/: The main project folder.
   OS Game.py: The main code file for the game.
   Music/: This subdirectory contains the music files that will play during the game.
   Utility/: This folder includes utility files such as:
   heart.png: An image used in the game.
   words_dictionary.json: A JSON file containing words used in the game.
   These files are organized to ensure easy access and maintain a clean project structure.

6. Running the Game
   To run the game, ensure you are in the project directory and your virtual environment is activated. Use the following command: python "OS Game.py"

7. Additional Notes
   Ensure that all music files are placed in the Music/ folder, as the game will reference them during play.
   The Utility/ folder should include heart.png and words_dictionary.json, which are essential for the game's features.
   If you encounter any issues while running the game, double-check that all dependencies are installed and that the file structure is intact.







