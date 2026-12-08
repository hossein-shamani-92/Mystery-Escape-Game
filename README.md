# Mystery Escape Game

![Static Badge](https://img.shields.io/badge/python-3.12-blue)

An immersive, text-based escape adventure where every decision matters. Trapped inside a mysterious locked room, you must investigate your surroundings, uncover hidden clues, and solve the mystery to find your way out. Explore carefully, make strategic choices, and see if you have what it takes to escape.

## Table of Contents

* [Features](#features)
* [Project Structure](#project-structure)
* [Requirements](#requirements)
* [Installation](#installation)
* [Usage](#usage)
* [Example Output](#example-output)
* [ScreenShot](#screenshot)
* [Roadmap](#roadmap)
* [Contributing](#contributing)
* [License](#license)
* [Author](#author)

## Features

* Escape Room System

  * Starts the game in a locked room
  * Allows the player to explore different objects
  * Provides multiple choices for the player

* Key System

  * Allows the player to search under the table
  * Gives the player a key
  * Checks if the player has the key before opening the door

* Interactive Gameplay

  * Uses player input to control the game
  * Displays different messages based on player choices
  * Uses a loop to keep the game running until the player escapes or makes an invalid choice

* Escape Mechanism

  * Checks if the player has the key
  * Opens the door when the correct conditions are met
  * Ends the game after a successful escape

## Project Structure

```text
mystery_escape_game/

│   Starter.py
│   README.md
│   .gitignore
│   screenshot/screenshot1.png
```

### File Description

| File | Description |
| --------------------------- | ----------------------------------------------- |
| `Starter.py` | Main file used to run the game |
| `README.md` | Contains the project documentation |
| `.gitignore` | Hide files for git |
| `screenshot/screenshot1.png` | screenshot of run |

## Requirements

Before running the project, make sure you have:

* `Python 3`

No external Python packages are required.

## Installation

1. Make sure Python is installed on your computer.

2. Check your Python version:

```bash
python --version
```

3. Clone the repository:

```bash
git clone https://github.com/hossein-shamani-92/Mystery-Escape-Game.git
```

4. Open the project folder:

```bash
cd Mystery-Escape-Game
```

## Usage

1. Open a terminal in the project folder.

2. Run the game:

```bash
python Starter.py
```

3. Read the game introduction.

4. Choose one of the available actions:

   * Enter `1` to check the door.
   * Enter `2` to look under the table.
   * Enter `3` to look at the window.

5. Find the key under the table.

6. Check the door again to use the key.

7. Escape from the room!

## Example Output

```text
==============================
     MYSTERY ESCAPE GAME
==============================

You wake up in a locked room.
You need to find a way to escape.


What do you want to do?
1. Check the door
2. Look under the table
3. Look at the window

Choose 1, 2, or 3: 2

You found a small key!

What do you want to do?
1. Check the door
2. Look under the table
3. Look at the window

Choose 1, 2, or 3: 1

You use the key.
The door opens!
You escaped the room!
```
## ScreenShot
![screenshot1](screenshot/screenshot1.png)
## Roadmap

* [x] Add the game introduction
* [x] Create the locked room
* [x] Add interactive player choices
* [x] Add the key system
* [x] Add the door unlocking mechanism
* [x] Add the escape ending
* [ ] Add more rooms
* [ ] Add more puzzles
* [ ] Add an inventory system
* [ ] Add a health system
* [ ] Add a timer
* [ ] Add multiple endings

## Contributing

Contributions, suggestions, and ideas are welcome!

Feel free to fork this repository and submit a pull request.

## License

This project is open-source and available under the MIT License.

## Author

Created by [Hossein Shamani](https://github.com/hossein-shamani-92)
