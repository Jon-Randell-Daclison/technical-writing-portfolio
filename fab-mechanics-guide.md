# Flesh and Blood Mechanics Guide

## Introduction
Flesh and Blood (FAB) is a hero-centric trading card game where players engage in a simulated combat cycle. Unlike many games where resources reset every turn, FAB uses a **pitch system** and a **combat chain** to model the physical exhaustion and tactical positioning of a duel.

## Core Concepts: The Combat Chain
The "Combat Chain" is the technical engine of the game. It is a state machine where each "link" represents a discrete attack or defense action.

## Featured Case Study: Command and Conquer
To illustrate how complex rules interact with structured data, this guide uses the card **Command and Conquer** (referenced in our [`fab-api-reference.md`](./fab-api-reference.md)) as a primary example.

| Game Term | Definition for Non-Players |
| :--- | :--- |
| **Hero** | The player's avatar; the game ends when their life total reaches zero. |
| **The Arsenal** | A specialized card slot representing "prepared" tactical options. |
| **Defense Reaction** | A specific card type used to mitigate incoming damage during the opponent's turn. |

### Visual Anatomy of the Card
To understand the mechanics, one must first understand the data points provided by the API:

*   **Cost (Red Circle):** The number of "Resource Points" required to play the card.
*   **Attack (Yellow Bottom-Left):** The amount of physical damage the card threatens.
*   **Defense (Grey Bottom-Right):** The amount of damage this card can block if used defensively.

## The Logic Flow: Executing an Attack
When a player "resolves" a card like Command and Conquer, the game engine processes the following steps:

1.  **The Layer of Restriction:** Upon being played, the card's text creates a "Static Effect." For this specific combat link, the opponent is forbidden from playing cards with the **Defense Reaction** subtype.
2.  **The Damage Step:** The system compares the attacker's **Attack** value against the defender's total **Defense** value.
3.  **The "On-Hit" Trigger:** If the damage dealt is greater than zero ($Damage > 0$), a conditional event triggers. The card in the opponent’s **Arsenal** is destroyed and moved to the graveyard.

## Resource Management: The Pitch System
To pay the **Cost** of a card, players do not use "land" or "mana." Instead, they perform a **Pitch** action:

*   **The Pitch Zone:** Cards are moved from the hand to a temporary Pitch Zone.
*   **Resource Generation:** Each card provides 1, 2, or 3 resources based on its "color strip" (Red, Yellow, or Blue).
*   **Cycle Logic:** At the end of the turn, cards in the Pitch Zone are placed at the bottom of the deck in any order, creating a predictable, recurring late-game state.

## Game State: Zone Management
Understanding the flow of a card like Command and Conquer requires a clear map of the game's zones.

| Zone | Description | Technical Function |
| :--- | :--- | :--- |
| **The Hand** | Active tactical options. | Primary source of "Pitch" resources and "Attack" actions. |
| **The Deck** | The data repository. | A randomized stack; cards are drawn here at the end of every turn. |
| **The Arsenal** | A specialized buffer. | Allows a player to "save" a card for a future turn. Command and Conquer explicitly targets this zone. |
| **The Graveyard** | The "Null" or discarded state. | Cards destroyed or fully resolved are moved here. |

## Conclusion
The interaction between structured card data and the rule engine creates the strategic depth of *Flesh and Blood*. By maintaining a strict adherence to the **Combat Chain** and **Pitch System** logic, the game ensures that every action is a balanced exchange of resources and positioning.

---
[← Back to API Reference](./fab-api-reference.md)