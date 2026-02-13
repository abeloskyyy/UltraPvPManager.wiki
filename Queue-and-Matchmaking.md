# Matchmaking & Queues

## The Queue System
Ultra PvP Manager uses a specific queue system based on **Arena + Kit** combinations.

1. **Selection:** A player selects an Arena and then a Kit from the GUI (`/1v1`).
2. **Waiting:** The player enters a waiting queue.
3. **Matching:** The system constantly checks for other players in the *same* queue (Same Arena + Same Kit).
4. **Start:** When a match is found, both players are teleported to the arena.

### Leaving the Queue
Players can leave the queue at any time by:
- Clicking the "Leave Queue" button in the GUI.
- Running `/1v1` and selecting "Leave Queue".
- Disconnecting from the server.

## Duel Invites
Players can challenge specific opponents directly, bypassing the public queue.

### Sending an Invite
```bash
/1v1 invite <PlayerName>
```
The inviter will then be prompted to select an **Arena** and a **Kit** via the GUI.

### Receiving an Invite
The target player receives a notification (Chat + Title) with two buttons:
- **[ACCEPT]**: Accepts the duel.
- **[DECLINE]**: Rejects the invite.

**Flow:**
1. Player A invites Player B.
2. Player A picks Arena "Forest" and Kit "Tank".
3. Player B accepts.
4. Both players are added to a "priority queue" together.
5. The match starts immediately (if the arena is free).

## The Match Flow
1. **Teleport:** Players are teleported to Spawn 1 and Spawn 2.
2. **Countdown:** A defined countdown (default 5s) begins.
   - Players are frozen (cannot move).
   - Players are invincible.
3. **Fight:** The match begins. PvP is enabled.
4. **End:** When a player dies or disconnects:
   - The winner is announced.
   - The loser is put in spectator mode (optional/configurable).
   - Both players are teleported back to the Lobby after a delay.
   - Inventories are restored to their pre-match state.
