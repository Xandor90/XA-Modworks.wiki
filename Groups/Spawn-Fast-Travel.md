# XA Spawn — Fast travel boards

Fast travel allows an existing character to travel between enabled public spawn locations without dying. Inventory and character state remain with the player.

## Place a board (admin)

1. Press F9 to open the admin menu and choose **PLACE TRAVEL BOARD**.
2. Position the board with the placement preview. Scroll to rotate and hold left mouse to confirm a valid placement; cancel with Esc.
3. Verify that the board is saved and returns after server restart.

The board is persisted in `FastTravel.json`. The admin board manager can list and delete saved boards in the documented V2 build. Back up the file before direct edits.

## Using a board (player)

Approach a placed board and press **F**. Choose an enabled public destination. The server checks board distance, destination safety and applicable spawn cooldowns. Personal sleeping bags and the hidden default are excluded.

The deployed object is `XA_FastTravelBoard`. Use the admin placement workflow so it is registered in the saved board list rather than simply spawning an unrelated object.

[Spawn configuration](Spawn-Configuration)
