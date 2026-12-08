Project Name (UE5 Technical Design Prototype)

A first-person puzzle prototype built in Unreal Engine 5 featuring a time-state item manipulation mechanic (Old / Present / New), a modular inheritance-based puzzle framework, and an adaptive UMG inventory system.

`Engine`: Unreal Engine 5.x (Blueprints)

`Blueprints`: some of BP used in project shared in interactive graph https://blueprintue.com/profile/gamedesigner/

`Playable Build`: Download Windows Build (.rar) from Releases
(Packaged in Shipping configuration with compressed cooked .pak files and stripped debug symbols).

Key Systems

1. `Universal Puzzle & Inventory Verification` (BP_Puzzle_Base)

Inheritance-Based Architecture (Parent–Child): The base class BP_Puzzle_Base handles player detection (InteractionZone), interaction prompts (InteractPrompt rendered in Screen Space), and item validation (ValidateItem).

Editor-Driven Configuration: RequiredItemName and RequiredTimeState are exposed as Instance Editable, allowing each puzzle instance to be configured directly in the level without modifying Blueprints.

Modular Puzzle Outcomes: Upon successful verification, the base class triggers an empty SolvePuzzle event overridden in child classes (e.g., BP_Puzzle_SlidingBlocks, where BlocksSlideTimeline with a Progress Float Track and Lerp (Vector) nodes smoothly slides blocking elements apart).

2. `Time-State Mechanic & 3D Item Inspection` (BP_Item_Base)

Three Item Time States: Each item (BP_Item_Base) stores a TimeState integer (0 = Old, 1 = Present, 2 = New) that dynamically drives its 3D mesh, UI icon, and flavor text. Item state persists in memory when stored in the inventory by hiding and disabling the actor rather than destroying it.

Real-Time 3D Inspection: Picked-up or equipped items attach to InspectPoint in front of the camera. Holding LMB (IsRotatingItem) and moving the mouse (Mouse X / Mouse Y) applies Add Actor Local Rotation, letting the player inspect details from every angle.

3. `Adaptive Inventory UI & Dynamic Descriptions` (WBP_Inventory)

Scrollable 3×4 Grid Layout: Built with a Grid Panel (3 equal columns via Column Fill) inside a Scroll Box (SlotList), calculating row and column indices dynamically in a loop (Divide / Modulo).

Data-Driven Slots: Each WBP_InventorySlot widget pulls its icon from the ItemIcons (Texture2D) array, its description from the ItemDescriptions (Text) array, and formats the display name with its current state ({Name} [{State}]) using TimeState as the index.

Dual-Mode Click Handling: Based on the IsPuzzleMode flag, clicking a slot either equips the item back into the player's hands (EquipFromInventory) or submits it for validation to the active puzzle (ValidateItem).

`Solved Technical Challenges`

Input Lock Counter Stacking: Repeatedly opening the inventory, equipping an item, and stowing it back caused permanent movement and camera lockouts because Set Ignore Move/Look Input behaves as an internal stack counter in UE5 rather than a simple boolean toggle. Resolved by unifying UI closing logic into CloseInventory and replacing manual unlocks with Reset Ignore Input Flags.

Empty Inventory Softlock & Widget Stacking Prevention: Interacting with a puzzle (F) while holding no items previously spawned an unclosable inventory widget, and repeated inputs could overwrite InventoryWidgetRef, leaking orphaned UI instances on screen. Resolved by gating puzzle interaction behind an InventoryItems array length check (Length > 0) and routing F through an IsInventoryOpen state toggle connected to CloseInventory.

Inventory Data Comparison Bug: Fixed a validation failure in BP_Puzzle_Base where an unintended Int-to-Text conversion compared the item's name against the required time-state integer, as well as an unconnected IsPuzzleMode condition on the slot click Branch.

UI Hover & Focus Handling: Fixed On Hovered description events (UpdateDescription) not firing until after a mouse click by switching the inventory open flow to Set Input Mode Game and UI (Do Not Lock, Hide Cursor During Capture: False).

`Level Walkthrough`

Pick up the item: Walk up to the interactive item and press E to lift it in front of the camera.

Inspect & adjust time state (restore): Hold LMB and move the mouse to rotate the object. Press Q or R to shift its time state (Old / Present / New) so it matches the puzzle's requirement.

Trigger the puzzle: Approach the blue block until the interaction prompt appears, then press F to open the inventory in puzzle mode.

Solve the puzzle: Click the required item (in the correct time state) in the inventory. Once verified, the blocking elements will smoothly slide apart to open the way.


 Controls
- `WASD` – Move
- `E` – Pick up / Store item in inventory
- `Q` / `R` – Change held item's time state (Old / Present / New)
- `LMB (Hold) + Mouse` – Rotate held item for 3D inspection
- `F` – Interact with puzzle (use item from inventory)
- `I` – Open / Close inventory
- To close the game use ALT + F4
