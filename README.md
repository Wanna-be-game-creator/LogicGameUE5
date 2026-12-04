A first-person puzzle prototype built in Unreal Engine 5 featuring a time-state item manipulation mechanic (Old / Present / New), a modular inheritance-based puzzle framework, and an adaptive UMG inventory system.

-Engine: Unreal Engine 5.8 (Blueprints)

 1. Universal Puzzle & Inventory Verification
- Inheritance-Based Architecture (Parent–Child): The base class handles player detection (sphere), interaction prompts (UI rendered in Screen Space), and item validation.
-Editor-Driven Configuration: required item name and required time state are exposed as Instance Editable, allowing each puzzle instance to be configured directly in the level without modifying Blueprints.
- Modular Puzzle Outcomes: Upon successful verification, the base class triggers an empty event overridden in child classes (e.g., where a `Timeline` with a `Float Track` and `Lerp (Vector)` nodes smoothly slides blocking elements apart).

2. Time-State Mechanic & 3D Item Inspection
-Three Item Time States: Each item  stores a  integer (`0` = Old, `1` = Present, `2` = New) that dynamically drives its 3D mesh, UI icon, and flavor text. Item state persists in memory when stored in the inventory by hiding and disabling the actor rather than destroying it.
- Real-Time 3D Inspection: Picked-up or equipped items attach to the point in front of the camera. Holding `LMB` and moving the mouse (`Mouse X` / `Mouse Y`) applies `Add Actor Local Rotation`, letting the player inspect details from every angle.

3. Adaptive Inventory UI & Dynamic Descriptions
-Scrollable 3×4 Grid Layout: Built with a `Grid Panel` (3 equal columns via `Column Fill`) inside a `Scroll Box`, calculating row and column indices dynamically in a loop (`Divide` / `Modulo`).
-Data-Driven Slots: Each widget pulls its icon from a `Texture2D` array, its description from a `Text` array, and formats the display name with its current state using time state as the index.
-Dual-Mode Click Handling: Based on the flag, clicking a slot either equips the item back into the player's hands or submits it for validation to the active puzzle.

4. Solved Technical Challenges
- Input Lock Counter Stacking: Repeatedly opening the inventory, equipping an item, and stowing it back caused permanent movement and camera lockouts because `Set Ignore Move/Look Input` behaves as an internal stack counter in UE5 rather than a simple boolean toggle. Resolved by unifying UI closing logic into calling function and replacing manual unlocks with `Reset Ignore Input Flags`.
- UI Hover & Focus Handling: Fixed `On Hovered` description events not firing until after a mouse click by switching the inventory open flow to `Set Input Mode Game and UI` (`Do Not Lock`, `Hide Cursor During Capture: False`).

Level Walkthrough
1. Pick up the item: Walk up to the interactive item and press `E` to lift it in front of the camera.
2. Inspect & adjust time state: Hold `LMB` and move the mouse to rotate the object. Press `Q` or `R` to shift its time state (`Old` / `Present` / `New`) so it matches the puzzle's requirement.
3. Store in inventory: Press `E` again to stow the item in your inventory.
4. Trigger the puzzle: Approach the blue block until the interaction prompt appears, then press `F` to open the inventory in puzzle mode.
5. Solve the puzzle: Click the required item (in the correct time state) in the inventory. Once verified, the blocking elements will smoothly slide apart to open the way.

 Controls
- `WASD` – Move
- `E` – Pick up / Store item in inventory
- `Q` / `R` – Change held item's time state (Old / Present / New)
- `LMB (Hold) + Mouse` – Rotate held item for 3D inspection
- `F` – Interact with puzzle (use item from inventory)
- `I` – Open / Close inventory
- To close the game use ALT + F4
