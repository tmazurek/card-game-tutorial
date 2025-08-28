# Phaser 3 Card Game Tutorial

## Overview

This tutorial will guide you step-by-step through building a simple **Magic: The Gathering-style** card game using **Phaser 3**. You’ll learn about scenes, handling user interaction, and implementing game logic like turns, resources, and an AI opponent.

Features you’ll implement:

- Two players (Player vs AI)
- Turn system
- Card drawing and playing
- Gold resource system
- Battlefield zones for each player
- Combat mechanics
- Simple AI opponent

---

## **Phase 1: Project Setup**

Before writing any game logic, we need to set up the project.

**Goal:** Initialize a Phaser 3 project with HTML, JavaScript, and an assets folder.

### Folder Structure

```
project/
  index.html
  main.js
  assets/
    card.png
```

### Why this structure?

- `index.html` will load Phaser and your main script.
- `main.js` will contain all the game logic.
- `assets/` will store images for cards and other UI elements.

### `index.html`

Create a minimal HTML file to load Phaser and your script:

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>Phaser Card Game</title>
  <script src="https://cdn.jsdelivr.net/npm/phaser@3/dist/phaser.js"></script>
  <script src="main.js"></script>
</head>
<body>
</body>
</html>
```

**Explanation:**

- We include Phaser via CDN.
- Then we include `main.js` where all game logic will reside.

---

## **Phase 2: Game State and Turn Logic**

A game needs state: health, gold, hands, and whose turn it is. We’ll create a global `gameState` object.

### Key decisions:

- Use a single scene for simplicity.
- Use text objects for UI (health, gold, turn label).

Add the Phaser configuration and scene setup in `main.js`:

```javascript
const config = {
    type: Phaser.AUTO,
    width: 800,
    height: 600,
    backgroundColor: '#2d2d2d',
    scene: { preload, create, update }
};

const game = new Phaser.Game(config);

let gameState = {
    currentPlayer: 1,
    player1: { health: 20, gold: 0, hand: [], battlefield: [] },
    player2: { health: 20, gold: 0, hand: [], battlefield: [] }
};

let ui = {};
```

### UI Setup in `create()`

Add text for turns, health, and gold. Also add placeholders for hands and battlefields using rectangles.

```javascript
function preload() {
    this.load.image('card', 'assets/card.png');
}

function create() {
    // UI elements
    ui.turnLabel = this.add.text(20, 20, 'Turn: Player 1', { fontSize: '20px', fill: '#fff' });
    ui.endTurnButton = this.add.text(650, 20, 'End Turn', { fontSize: '20px', fill: '#0f0' }).setInteractive();

    ui.p1Health = this.add.text(20, 500, 'P1 Health: 20', { fontSize: '16px', fill: '#fff' });
    ui.p1Gold = this.add.text(20, 520, 'Gold: 0', { fontSize: '16px', fill: '#ff0' });

    ui.p2Health = this.add.text(20, 60, 'P2 Health: 20', { fontSize: '16px', fill: '#fff' });
    ui.p2Gold = this.add.text(20, 80, 'Gold: 0', { fontSize: '16px', fill: '#ff0' });

    // Zones for visual guidance
    this.add.rectangle(400, 550, 700, 80, 0x444444); // Player 1 hand zone
    this.add.rectangle(400, 120, 700, 80, 0x444444); // Player 2 hand zone
    this.add.rectangle(400, 400, 700, 100, 0x333333); // Player 1 battlefield
    this.add.rectangle(400, 220, 700, 100, 0x333333); // Player 2 battlefield

    ui.endTurnButton.on('pointerdown', endTurn.bind(this));

    updateUI();

    // Draw starting hands
    for (let i = 0; i < 3; i++) drawCard(this, 1);
    for (let i = 0; i < 3; i++) drawCard(this, 2);
}
```

**What we did:**

- Created UI labels for health and gold.
- Added clickable “End Turn” button.
- Added simple rectangles as zones for cards.

---

## **Phase 3: Card Design**

We’ll create a reusable `Card` class for drawing cards.

**Why a class?** It makes it easy to manage each card’s sprite, text, and position.

```javascript
class Card {
    constructor(scene, data, x, y) {
        this.data = { ...data, currentHealth: data.health };
        this.sprite = scene.add.image(x, y, 'card').setInteractive().setScale(0.4);
        this.text = scene.add.text(x - 35, y - 60,
            `${data.name}\nCost:${data.cost}\nAtk:${data.attack}\nHP:${data.health}`,
            { fontSize: '14px', fill: '#fff' }
        );
        this.sprite.on('pointerdown', () => scene.events.emit('cardClicked', this));
    }

    setPosition(x, y) {
        this.sprite.setPosition(x, y);
        this.text.setPosition(x - 35, y - 60);
    }

    destroy() {
        this.sprite.destroy();
        this.text.destroy();
    }
}
```

**Card Data Pool:**

```javascript
const cardPool = [
    { name: 'Goblin', cost: 1, attack: 2, health: 1 },
    { name: 'Knight', cost: 2, attack: 3, health: 2 },
    { name: 'Dragon', cost: 5, attack: 6, health: 6 }
];
```

---

## **Phase 4: Drawing and Playing Cards**

Players need a way to draw and play cards.

### Drawing a Card:

```javascript
function drawCard(scene, player) {
    const playerData = (player === 1) ? gameState.player1 : gameState.player2;
    const cardData = Phaser.Utils.Array.GetRandom(cardPool);

    const x = 150 + playerData.hand.length * 100;
    const y = (player === 1) ? 550 : 120;
    const newCard = new Card(scene, cardData, x, y);

    playerData.hand.push(newCard);
}
```

### Playing a Card:

Handle clicks using Phaser events:

```javascript
this.events.on('cardClicked', (card) => {
    let player = gameState.currentPlayer;
    let currentPlayerData = (player === 1) ? gameState.player1 : gameState.player2;

    if (currentPlayerData.gold < card.data.cost) {
        console.log("Not enough gold!");
        return;
    }

    // Move card from hand to battlefield
    currentPlayerData.gold -= card.data.cost;
    currentPlayerData.hand = currentPlayerData.hand.filter(c => c !== card);

    let battlefieldY = (player === 1) ? 400 : 220;
    card.setPosition(150 + currentPlayerData.battlefield.length * 100, battlefieldY);
    currentPlayerData.battlefield.push(card);

    updateUI();
});
```

**Why this logic?**

- Checks if the player has enough gold.
- Removes the card from the hand and repositions it on the battlefield.

---

## **Phase 5: Combat System**

Add an **Attack** button and handle battle resolution.

```javascript
ui.attackButton = this.add.text(650, 60, 'Attack', { fontSize: '20px', fill: '#f00' }).setInteractive();
ui.attackButton.on('pointerdown', attack.bind(this));

function attack() {
    const p1 = gameState.player1.battlefield;
    const p2 = gameState.player2.battlefield;

    p1.forEach(attacker => {
        if (p2.length > 0) {
            const defender = p2[0];
            attacker.data.currentHealth -= defender.data.attack;
            defender.data.currentHealth -= attacker.data.attack;

            if (attacker.data.currentHealth <= 0) attacker.destroy();
            if (defender.data.currentHealth <= 0) defender.destroy();
        } else {
            gameState.player2.health -= attacker.data.attack;
        }
    });

    checkGameOver();
    updateUI();
}

function checkGameOver() {
    if (gameState.player1.health <= 0) console.log("Player 2 Wins!");
    if (gameState.player2.health <= 0) console.log("Player 1 Wins!");
}
```

**Explanation:**

- Each attacker either fights the first defender or hits the opponent directly.
- Dead cards are removed.

---

## **Phase 6: AI Opponent**

AI should:

1. Draw a card if its hand isn’t full.
2. Play a card if affordable.
3. Attack.

```javascript
function aiTakeTurn() {
    let ai = gameState.player2;

    if (ai.hand.length < 5) drawCard(this, 2);

    let playableCard = ai.hand.find(c => ai.gold >= c.data.cost);
    if (playableCard) {
        this.events.emit('cardClicked', playableCard);
    }

    attack.call(this);
    endTurn.call(this);
}
```

---

## ✅ Next Steps

- Add a **deck system** with shuffling.
- Add **animations** for card movement.
- Add **sound effects** for feedback.
- Improve **AI decision-making**.
- Introduce **card effects** like healing or buffs.

---

You now have a complete two-player card game with basic AI in Phaser 3! This structure can be extended into a more complex game with advanced features.

