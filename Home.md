
<img width="601" alt="titolo2" src="https://github.com/MarvinTheMoodLifter/escape-from-Dahshur/assets/103639413/5b3fad36-1f3a-4dc1-9c17-f79f7c92b80f">

# 🐫 Escape from Dahshur

Escape from Dahshur is an exciting text-based adventure game written in Java.

Immerse yourself in the enigmatic depths of an Egyptian pyramid as you embark on a quest for the treasure of the lost pyramid of Dahshur. But beware, the path is perilous, each room is unique and hides secrets, artefacts, and deadly traps!

# 📒 User Manual

## 🎮 How to play

In Escape from Dahshur, players interact with the game through **commands displayed on the screen**. Various prompts will guide you throughout the pyramid exploration and the search for treasures.

### How to Win

Your main objective is to find a way to escape the pyramid that you're stuck in and maybe bring back some valuables. **Your total score** is based on the **items** you pick up and the **enemies you fight** during the course of the game.

Depending on your total score, your hero goes through a different ending. Your main goal is not only to find a way to escape but also get **as much score as possible**.

### Health Points

If your health reaches zero or if an interaction kills you, you lose. Beware, **you cannot heal**, so keep an eye on your health.

### Other Game Mechanics

- For an interaction that allows an item to be used, you must first equip your desired item to use it effectively.
- There's a weight system: if the weight you're carrying is too high, you can't take any more items until you drop one.
- When in combat, you can't do anything but fight. You must prepare yourself beforehand as you are unable to equip or use items during combat.

### Saves
There are two possible ways to save your progress: local and cloud.
You can set your preference on the configuration file in the root folder of the project.

Default config.json:
```json
{
  "save_location": "local_or_cloud",
  "project_id": "your-project-id",
  "bucket_name": "your-unique-bucket-name"
}
```
| Field | Description |
| ----- | ----------- |
| `save_location` | Set `"cloud"` to save the game on a Google Cloud Bucket, otherwise `"local"` to keep the savefiles on your machine. |
| `project_id` | Your Google Cloud Bucket project ID. |
| `bucket_name` | The name of your Google Cloud Bucket. |

> If you want to store your files locally you do not need to set the `project_id` and `bucket_name` parameters, leave it as default and just set `save_location` to local.

### Environment

You should make sure your terminal is as large as possible as this game uses ASCII images that take up a large portion of the screen. Make sure your terminal can show UTF-8 characters.

### Controls

| Command | Description |
| --- | --- |
| `move [direction]` | Use directional commands `up` (north), `down` (south), `right` (east), and `left` (west) to navigate between the different rooms of the pyramid. |
| `inspect [item_name]` | Gather information about items. |
| `talk to [npc_name]` | Talk to NPCs. Allows for further interaction with NPCs if available. |
| `attack [npc_name]` | Attack NPCs, forcing you into combat and preventing all other interactions. |
| `view inventory` | View the items in your inventory and player statistics. Allows for further interaction with owned items. |
| `exit` | Quit the game. |
| `look around` | Gather information about the room the player is in. |
| `save game [hero_name]` | Save the game. |
| `load game [hero_name]` | Load a saved game. |

*Some interactions are room/action dependent and will be displayed as available upon meeting the requirements.*

## 🛠️ Installation

Ensure you have Java installed on your system. The project has been written and tested with Java 21.

This project also needs Maven to be installed on your system.

### Build Instructions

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

## ☕ Execution Environment and Java Version Constraints

The project has been developed and tested on Windows and Linux. It is compatible with [Java 21](https://www.oracle.com/java/technologies/downloads/) and later versions. It is recommended to use an updated version of Java to ensure the game will function properly.

## 📚 Libraries and Dependencies

The project makes extensive use of Java's native functionalities; however, some external libraries have been used to simplify certain operations. To learn more about these libraries, please refer to the following links:
- [Maven](https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html)
- [JUnit5](https://junit.org/junit5/docs/current/user-guide/)
- [Gson](https://www.baeldung.com/java-json#gson)
- [Google Cloud Storage](https://cloud.google.com/storage/docs/introduction)

---

## 📖 Game Classes

### Main Character (MC.java)

#### Description
This class represents the main character controlled by the player. It contains attributes like health, attack power, defense, and methods for interacting with the game environment.

#### Key Methods
- `move(Pyramid pyramid, String direction)`: Moves the character in the specified direction within the pyramid.
- `attack(NPC npc)`: Attacks the specified NPC.
- `takeItem(Item item, Room room)`: Adds the specified item to the character's inventory.
- `dropItem(Item item, Room room)`: Removes the specified item from the character's inventory and drops it in the current room.
- `equipItem(String itemName)`: Equips an item from the inventory.
- `unequipItem(Room room)`: Unequips the currently equipped item.
- `inspectItemByName(Room room, String itemName)`: Inspects an item by name in the current room.

### Non-Player Character (NPC.java)

#### Description
This class represents non-player characters (NPCs) in the game. NPCs can have various interactions with the player, including combat.

#### Key Methods
- `attack(Main_Character hero, int power)`: Attacks the main character.
- `describe()`: Provides a description of the NPC.
- `NpcInteraction(String npcName, String action, Main_Character hero, Room room)`: Handles interactions between the NPC and the main character.

### Item (Item.java)

#### Description
This class represents items that can be found and used within the game. Items have attributes such as name, weight, value, and description.

#### Key Methods
- `printItemDesc()`: Prints the description of the item.

### Landscape Entity (Landscape_Entity.java)

#### Description
This class represents interactive objects or landmarks within the game environment, such as chests or holes.

#### Key Methods
- `describeLandscape()`: Provides a description of the landscape entity.
- `landmarkInteraction(String landmarkName, String action, Main_Character hero, Room room)`: Handles interactions between the main character and the landscape entity.

### Room (Room.java)

#### Description
This class represents a room within the pyramid. Rooms can contain items, NPCs, and landscape entities.

#### Key Methods
- `addItem(Item groundItem)`: Adds an item to the room.
- `removeItem(Item target)`: Removes an item from the room.
- `addEntity(NPC addednpc)`: Adds an NPC to the room.
- `removeEntity(NPC target)`: Removes an NPC from the room.
- `addLandmark(Landscape_Entity addedlandmark)`: Adds a landmark to the room.
- `removeLandmark(Landscape_Entity target)`: Removes a landmark from the room.
- `describeEntities()`: Describes the entities present in the room.
- `describeLandmarks()`: Describes the landmarks present in the room.
- `talkToNPC(String npcName)`: Initiates a conversation with the specified NPC.
- `findNPCByName(String name)`: Finds an NPC in the room by name.
- `findItemByName(String name)`: Finds an item in the room by name.
- `findLandmarkByName(String name)`: Finds a landmark in the room by name.

### Pyramid (Pyramid.java)

#### Description
This class represents the pyramid, which is the main setting of the game. It contains a grid of rooms and methods for initializing and interacting with the pyramid layout.

#### Key Methods
- `getRoom(int posx, int posy)`: Retrieves a room at the specified coordinates.
- `describeRoom(int x, int y)`: Describes the room at the specified coordinates.
- `updateFrom(Pyramid other)`: Updates the current pyramid state from another pyramid instance.
- `printRoomLayout()`: Prints the layout of the pyramid.

---
## Story

The game is set in Egypt, specifically in the necropolis of Dahshur located in the desert, on the western bank of the Nile, about forty kilometers from Giza.
Starting from a real setting, the story then develops towards the supernatural. It takes inspiration from classic films of the genre such as "The Mummy" from 1999
There are also some references to Italian and foreigner videogames and film pop culture, like the game "Fear and Hunger".

The protagonist finds himself trapped inside a pyramid while exploring it. What initially seems like an accident that can be solved with a little elbow grease and exploration takes a disturbing twist by putting our hero to the test and confronting him with challenges and obstacles that he would not have imagined. He will have to face things beyond his comprehension and find a way to escape.

The lack of an accurate description of the protagonist is preceded by a rich description of his surroundings, catapulting the player into the game environment and enhancing his experience.

---
## ArtBook

### Game Arts

The game's graphics are technically limited as everything is shown on a terminal, but we chose to use this weakness to our advantage. We tried to create a series of simple but clear images that could help the understanding of the story and give an idea of the spatiality of the structures described without showing too many details in the drawings so as to leave room for the reader's imagination. The approach was similar to that of a game book, also in common with that of text adventures.

#### Title
<img width="361" alt="titolo" src="https://github.com/MarvinTheMoodLifter/escape-from-Dahshur/assets/103639413/49486b81-d007-4989-a649-7ccc5d4d0c9a">

In game the title is followed by a short description that defines the scene.

#### Room
<img width="357" alt="facciata" src="https://github.com/MarvinTheMoodLifter/escape-from-Dahshur/assets/103639413/4b862903-c624-44f2-97ca-f2a29535bad9">

In game example: "This room has a strange shape, the walls are tapered downwards, and each have a passage, the ceilings are very very high and decorated with painted geometric elements, in the center of the room there is a strange hole, surrounded by beautiful painted tiles of bright colors."

#### Item
##### book of the dead
<img width="185" alt="book" src="https://github.com/MarvinTheMoodLifter/escape-from-Dahshur/assets/103639413/4b60b5c3-aec7-4f00-9214-acf577eb81e0">

In game example: "an ancient papyrus filled with magical formulas whose original, its purpose was to aid the deceased on their journey to the afterlife"

##### khol
<img width="86" alt="profumo" src="https://github.com/MarvinTheMoodLifter/escape-from-Dahshur/assets/103639413/d740dd21-a868-4972-b484-458970924afc">

In game example: "it kind of looks like a modern eyeliner, it's still used as eye makeup. The small wooden object is carved in the shape of a deity and is fully painted"

---


## 🚀 Team
| Chellin Davide | Ferro Simone | Lupu Roberto | Perin Marco |
| -------------- | ------------ | ----------- | ------ |
| [Saffottiglia](https://github.com/Saffottiglia) | [acquanaturaleminerale](https://github.com/acquanaturaleminerale) | [RobertoLupuC](https://github.com/RobertoLupuC) | [MarvinTheMoodLifter](https://github.com/MarvinTheMoodLifter) |
---