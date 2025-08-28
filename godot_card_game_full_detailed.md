
# Godot 4 Card Game Tutorial – Beginner Friendly Guide

Welcome! In this tutorial, we’ll build a **Magic: The Gathering-style card game** using **Godot 4**.  
We’ll start from zero and explain **every step in detail** so you understand not just *what to do*, but *why* we do it.  
By the end, you’ll have a working **turn-based card game with an AI opponent**.

---

## ✅ What We’ll Build
- Two players: You vs AI
- Each player has:
  - **Health**
  - **Gold** (like mana)
  - **Deck**, **Hand**, **Battlefield**
- You can:
  - Draw cards
  - Play cards (creatures)
  - Attack opponent
- **Win condition:** Reduce opponent’s health to **0**

![UI Diagram](not-provided)

---

## ✅ Phases of Development
1. **Project Setup & UI Layout**
2. **Game State & Turn System**
3. **Card Data & Resource System**
4. **Playing Cards**
5. **Combat System**
6. **AI Opponent**

At the end, we’ll discuss **Future Extensions (Phases 7–8)**.

---

# 🔍 Before We Start: Godot Concepts You’ll Learn
- **Scene & Node system** – Godot builds everything from Nodes arranged in Scenes.
- **Signals** – Godot’s event system (like a messenger between objects).
- **Resources** – Data containers (.tres files) for reusable info like cards.
- **Autoload Singletons** – Global scripts to store shared game data.

---

# ✅ Phase 1: Project Setup & UI Layout

### 🎯 Goal:
Create the **game board UI** where players see:
- Health, gold, and turn info
- Player hand and battlefield areas
- Buttons for actions (End Turn, Attack)

---

### 🧠 Why This Matters?
A clear layout makes it easier to add game logic later. We separate **UI (visual)** from **Game Logic (scripts)**.

---

### 🛠 Steps:

#### 1. Create the Project & Folder Structure
In Godot, create a new project named `CardGame`.

**Folder Structure:**
```
res://
|-- scenes/
|   |-- card.tscn       # Card UI
|   |-- game.tscn       # Main Game Scene
|-- scripts/
|   |-- CardData.gd     # Resource for card info
|   |-- Card.gd         # Card behavior
|   |-- Game.gd         # Main game logic
|   |-- GameState.gd    # Global game state
|-- cards/
|   |-- goblin.tres     # Example card data
```

---

#### 2. Build the Main UI (`game.tscn`)
- Root Node: **Control** (good for UI)
- Add children:
  - **VBoxContainer** (vertical layout)
    - **Label** (Turn Info)
    - **HBoxContainer** (Player 1 row)
      - **Label** (HP & Gold)
      - **HBoxContainer** (Hand)
      - **HBoxContainer** (Battlefield)
    - **Button** (“End Turn”)
    - **Button** (“Attack”)
    - **HBoxContainer** (Player 2 row)

**Why VBox & HBox?**  
They auto-arrange UI elements and adapt to screen size.

**ASCII Sketch:**
```
[ Turn: Player 1 ]
[ P1 HP:20 Gold:10 ][ Hand ][ Battlefield ]
[ End Turn ][ Attack ]
[ P2 HP:20 Gold:10 ][ Hand ][ Battlefield ]
```

---

#### ✅ Common Mistake:
New Godot users often **hardcode positions** instead of using containers.  
Tip: Use containers for responsive design.

---

# ✅ Phase 2: Game State & Turn System

### 🎯 Goal:
Create a **global state** to store player health, gold, decks, and current turn.

---

### 🧠 Why Use Singleton?
If we keep this in one scene, it will reset when we change scenes.  
**Singleton (Autoload)** = Always in memory and accessible from any script.

---

### 🛠 Steps:

Create `GameState.gd` in `scripts/`:
```gdscript
extends Node

var player1_health = 20
var player2_health = 20
var player1_gold = 10
var player2_gold = 10

var player1_hand = []
var player2_hand = []
var player1_battlefield = []
var player2_battlefield = []

var current_player = 1
```

Add it as **Autoload** in Project Settings → AutoLoad → Add `GameState.gd` → Name: `GameState`.

---

#### ✅ Checkpoint:
In the Godot console, try:
```gdscript
print(GameState.player1_health)
```
If it prints `20`, you’re good.

---

# ✅ Phase 3: Card Data & Resource System

### 🎯 Goal:
Make a **Card Resource** to store:
- Name
- Cost
- Attack
- Health

---

### 🧠 Why Resources?
They let us reuse data without hardcoding in scripts.

---

Create `CardData.gd`:
```gdscript
extends Resource
class_name CardData

@export var name: String
@export var cost: int
@export var attack: int
@export var health: int
```

Create a card resource `goblin.tres`:
- Right-click → New Resource → CardData
- Name: `Goblin`
- Cost: 3
- Attack: 2
- Health: 2

---

# ✅ Phase 4: Playing Cards

### 🎯 Goal:
- Click card in hand → Move to battlefield (if enough gold)
- Reduce gold

---

### 🛠 Steps:

Create `card.tscn`:
- Root: **Button**
- Add child: **VBoxContainer**
  - Labels for Name, Cost, Attack, Health

Attach `Card.gd`:
```gdscript
extends Button

var data: CardData

func set_card(d: CardData):
    data = d
    text = d.name + " (Cost: " + str(d.cost) + ")"
```

In `Game.gd` (attached to `game.tscn`):
```gdscript
func create_card(card_data: CardData, parent: Node, owner: int):
    var card_scene = preload("res://scenes/card.tscn").instantiate()
    card_scene.set_card(card_data)
    parent.add_child(card_scene)
    card_scene.connect("pressed", Callable(self, "_on_card_clicked").bind(card_scene, owner))

func _on_card_clicked(card, owner):
    if GameState.current_player != owner:
        return

    var cost = card.data.cost
    if owner == 1 and GameState.player1_gold >= cost:
        GameState.player1_gold -= cost
        GameState.player1_battlefield.append(card)
        $Player1Battlefield.add_child(card)
    elif owner == 2 and GameState.player2_gold >= cost:
        GameState.player2_gold -= cost
        GameState.player2_battlefield.append(card)
        $Player2Battlefield.add_child(card)
```

---

# ✅ Phase 5: Combat System

### 🎯 Goal:
Click **Attack** → All creatures attack opponent’s HP.

---

### 🛠 Steps:
In `Game.gd`:
```gdscript
func _on_attack_pressed():
    if GameState.current_player == 1:
        var dmg = 0
        for c in GameState.player1_battlefield:
            dmg += c.data.attack
        GameState.player2_health -= dmg
    else:
        var dmg = 0
        for c in GameState.player2_battlefield:
            dmg += c.data.attack
        GameState.player1_health -= dmg
    update_ui()
```

**Why like this?**  
Simple loop for total damage → subtract from opponent HP.

---

# ✅ Phase 6: AI Opponent

### 🎯 Goal:
Make Player 2 (AI) play automatically:
- Draw a card
- Play if possible
- Attack
- End turn

---

### 🛠 Steps:
Add this in `Game.gd`:
```gdscript
func ai_take_turn():
    if GameState.current_player != 2:
        return

    # Draw card
    var goblin = preload("res://cards/goblin.tres")
    GameState.player2_hand.append(goblin)
    create_card(goblin, $Player2Hand, 2)

    # Play first affordable card
    for c in $Player2Hand.get_children():
        if GameState.player2_gold >= c.data.cost:
            _on_card_clicked(c, 2)
            break

    # Attack
    _on_attack_pressed()
```

Update `end_turn()`:
```gdscript
func end_turn():
    GameState.current_player = (GameState.current_player == 1) ? 2 : 1
    update_ui()

    if GameState.current_player == 2:
        await get_tree().create_timer(1).timeout
        ai_take_turn()
        end_turn()
```

---

# ✅ Future Extensions (Phases 7–8)
- **Phase 7:** Add **special effects** (heal, draw extra cards, buffs)
- **Phase 8:** Add **animations & UI polish** (card flips, attack animations)

---

# ✅ Common Pitfalls
- Forgetting to Autoload GameState → crashes.
- Hardcoding positions → layout breaks.
- Not checking current_player → AI plays during your turn.

---

Congratulations! You’ve built a **working card game** in Godot 4.

