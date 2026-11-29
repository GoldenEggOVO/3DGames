# 3DGames · Player guide

[Project home](../README.md) · [简体中文](playing.zh-CN.md)

## Controls and menus

The home page offers Single Player and Multiplayer. Menu settings contain the pack toggle. Both model modes share native Dialog text buttons, with player counts and descriptions in tooltips and native scrolling for lists. Press Esc or click Close Menu to return to the game from any page. Click the yellow **[Back]** link below the description to return to the previous page. Amounts use validated native inputs.

Sneak and right-click a table to open its room menu. Operate pieces, cards, dice and scoring cells directly on the table. Multiplayer hosts can wait for friends to join and ready up, or fill empty seats with bots and start. Room rules lock after creation.

| Game | Main controls |
| --- | --- |
| Board games | Select a piece, then a legal target; pointer and button feedback are private to the player |
| Mahjong | Hold the sprint key (Ctrl by default) for a fixed table view; release to exit |
| 2048 | Press sprint once for the fixed overhead view, slide with movement keys W/A/S/D, and press sprint again to exit |
| Mastermind | Select a current-column hole and a tray colour; right-click or scroll cycles colours. Orange means exact match, white means right colour elsewhere |
| Battleship | Left-click to select/place, right-click to rotate/remove; after setup, click the opposing sea to fire |
| Monopoly trades | Click green-marked properties to select or remove; cyan marks selected properties. Confirm the table draft before submitting |

Continue saved games from Single Player. Each game has its own save; Save and leave releases the table. Disconnects and shutdowns also save. Starting another game of the same kind requires confirmation before replacing progress.

## Games

| Game | Players | Physical presentation |
| --- | --- | --- |
| Xiangqi, Chess | 2 | 3D pieces on a mapped board |
| Gomoku | 2 | Black and white stones |
| Reversi | 2 | Two-sided pieces with flip animation |
| Connect Four | 2 | Upright rack, round stepped discs and column drops |
| Go | 2 | 9×9, 13×13 and 19×19 boards |
| Chinese Checkers | 2, 3, 4 or 6 | Star board and colored pieces |
| Draughts | 2 | 8×8 board with crowned kings |
| Ludo | 2–4 | Cross board, pawn figures, private move previews and a physical die |
| Color Eight | 2–5 | Native round table, overlapping private hands, wild-color buttons, draw/discard piles |
| Doudizhu | 3 | Private multi-card selection, bidding controls, public bottom cards after bidding |
| Liar's Bar | 2–4 | Face-down plays, challenges and match-local roulette |
| Yacht Dice | 2–4 | Five dice, three rolls, keep slots and twelve scoring categories |
| Texas Hold'em | 2–6 | Community cards, betting controls, dealer button and compact chip stacks |
| Mahjong | 4 | Original tile patterns, standing private hands, public rivers and exposed melds |
| 2048, Klondike | 1 | Direction controls, card sequences and saved solo progress |
| Mastermind | 1–2 | Six repeatable colours, ten guesses and two-player role exchange |
| Memory | 1–4 | 36 picture cards, timed hiding and pair scores |
| Mancala, Nine Men's Morris, Hex | 2 | Kalah sowing, nine-piece mills and 11×11 connectivity with pie rule |
| Dots and Boxes | 2–4 | 6×6 dots, extra turns for completed boxes and shared wins |
| Backgammon | 2 | Complete dice use, bar entry, bearing off and optional doubling cube |
| Battleship | 2 | Private 10×10 boards, manual/automatic placement and alternating shots |
| Shogi, Mini Shogi | 2 | Promotion, hand drops, king safety and repetition decisions |
| Monopoly | 2–6 | 40 spaces, auctions, limited buildings, mortgages, trades and bankruptcy chains |

Classic games use dark wood frames and subdued green surfaces with vanilla and resource-pack presentations. Boards retain their traditional colors and markings. Click cells and near-side controls directly; for moves, select a source and then its destination. Multiple move choices also appear on the table. Sneak and right-click the table for room management. Monopoly auctions and trades use physical amount controls and asset selectors; confirm the draft on the table before sending an offer. Property money is separate from the external match pot.

One-player 2048, Klondike, Mastermind and Memory start immediately. Save and leave releases the table; the menu lets players choose a saved game, while `/3dgames resume` restores the most recently saved one. Each game has its own save; starting a new game of the same kind requires confirmation. Disconnects and shutdowns also save. Solo play has no entry fee, stake or economy reward. Progress lives in `solo/<player-UUID>.<game-ID>.json`; legacy saves remain readable and are backed up under `solo/legacy-backups/` before replacement. Unreadable originals are retained. Reaching the action-history safety budget retains progress instead of completing the game.

Rooms support readiness, bots, spectating, rematches and restart recovery. Rules lock when a room is created; create another room to change them. Mahjong offers Riichi, Guangdong, Sichuan and Taiwan profiles with explicit house rules. Poker chips and Mahjong scores remain match points; optional economy charges and rewards apply to whole games. In-game rule descriptions are available through the menu and `/3dgames rules`.

Vanilla poker and Color Eight faces use 24 thin player heads for 32×48 artwork, while concealed public backs use two blocks. Signed textures are bundled; no runtime MineSkin API key is needed. Resource-pack cards use one display per card. Only the owner sees a concealed hand's faces.
