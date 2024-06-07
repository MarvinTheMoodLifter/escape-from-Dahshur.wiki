# 🐫 Escape from Dahshur

Escape from Dahshur is an exciting text-based adventure game written in Java.

Immerse yourself in the enigmatic depths of an Egyptian pyramid as you embark on a quest for the treasure of the lost pyramid of Dahshur. But beware, the path is perillous, each room is unique and hides secrets, artefacts, and deadly traps!

# 📒 User Manual

## 🎮 How to play

In Escape from Dahshur players interact with the game through **commands displayed on the screen.** Throughout the game, various prompts will guide the player throughout the pyramid exploration and the search for treasures.

### How to win
Your main objective is to find a way to escape the pyramid that you're stuck in and maybe bring back some valuables.
***Your total score*** is based on the **items** you pick up and the **enemies you fight** during the course of the game.

Depending on your total score your hero goes through a different ending, your main goal is not only to find a way to escape but also get ***as much score as possible.***

### Health points
If your health reaches zero or if an interaction kills you, you lose. Beware **you cannot heal** so keep an eye on your health.

### Other game mechanics
- For an interaction that allows an item to be used, you must first equip your desired item to effectively use it.
- There's a weight system, if the weight you're carrying is too high you can't take any more items until you drop one.
- When in combat you can't do anything but fight, you must prepare yourself beforehand as you are unable to equip or use items as well.

### Environment
You should make sure your terminal is as large as possible as this game uses ascii images which take up a large portion of the screen.
Make sure your terminal can show utf8 characters.

### Controls

| Command | Description |
| --- | --- |
| `move [direction]` | Use directional commands `up`(north), `down`(south), `right`(east), and `left`(west) to navigate between the different rooms of the pyramid. |
| `inspect [item_name]` | gather information about items. |
| `talk to [npc_name]` | talk to NPCs, upon usage allows for further interaction with npcs if available. |
| `attack [npc_name]` | attack NPCs, prevents all possible interactions with that npc and forced user to fight. |
| `view inventory` | view the items in your inventory and the player statistics, upon usage allows for further interaction with owned items. |
| `exit` | quit the game. |
| `look around` | gather information about the room the player is in. |
| `save game [hero_name]` | save the game. |
| `load game [hero_name]` | load a saved game. |

*Some interactions are room/action dependant and will be displayed as available upon meeting the requirements.*

## 🛠️ Installation
Ensure you have Java installed on you system. The project has been written and tested with Java 21.

This project also needs maven to be installed on your system.

### Build instructions
To install the game on your machine, follow these steps:

```bash
# Clone the project from the GitHub repository
git clone https://github.com/MarvinTheMoodLifter/escape-from-Dahshur
# Enter the project directory
cd escape-from-Dahshur
# Compile the project
mvn package
```

To start the game, run the following command:

```bash
java -jar target/escape-from-dahshur-0.8.jar
```

## ☕ Execution environment and Java version constraints

The project has been developed and tested on Windows and Linux. It is compatible with [Java 21](https://www.oracle.com/java/technologies/downloads/) and later versions. It is recommended to use an updated version of Java to ensure the game will function properly.

## 📚 Libraries and dependencies

The project makes extensive use of Java's native functionalities; however, some external libraries have been used to simplify certain operations. To learn more about these libraries, please refer to the following links:
- [Maven](https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html)
- [JUnit5](https://junit.org/junit5/docs/current/user-guide/)
- [Gson](https://www.baeldung.com/java-gson)

## 🚀 Team
| Chellin Davide | Ferro Simone | Lupu Roberto | Perin Marco |
| -------------- | ------------ | ----------- | ------ |
| [Saffottiglia](https://github.com/Saffottiglia) | [acquanaturaleminerale](https://github.com/acquanaturaleminerale) | [RobertoLupuC](https://github.com/RobertoLupuC) | [MarvinTheMoodLifter](https://github.com/MarvinTheMoodLifter) |