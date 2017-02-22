
#                                          Valkyrie Quest Creation Tutorial:
###                        Create Two Rooms, a Locked Door with Key, an Attribute Test, and a Monster Group:

Select Min/Max: by clicking >< Min or Max and clicking a space on the map. Place Min in bottom left and Max in top right.

<b>General Text Formatting:</b>

* <b>Bold</b>: 
* <i>Italics</i>:
* End line: Type "\n" to end the line and start a new one. It may be doubled or more for more blank lines. 
* To add icons for attribute tests, damage, or strain use the following: {heart}, {strain}, {might}, {will}, {knowledge}, {awareness}. This will show their symbols in the text box.

1: **Click Quest place first tile**

* Click Tile to see a list of Tiles then select {NEW:Tile}.
* Select tile image by clicking the tile side name (second box from the top), then using the <   > keys to find "EntranceTileSideB" on page 3. Select this tile.  After selecting, there is no need to adjust the position of your first tile (besides rotation).
* Click **rotate** if neccessary to rotate the tile in 90 degree increments.
* **Rename** tile by clicking [**E**].
* Rename it 'Entrance'. (TileEntrance) 
* Note: this tile may be edited in the future by clicking **Quest** (or other select type) in the top left corner, then [**TILE**] to display your list of created tiles. 

2: **Create first event to display Entrance tile: This event is required to display the Entrance tile.**  

* Click the button in the top left corner - and then click [EVENT] followed by {NEW:Event}.
* **Rename**Event to 'Entrance' (EventEntrance) by clicking the [**E**].
* Click [**>< Position**] and then click on a square on the first tile.
* Click the box next to [**Position**], to select [**Camera**]. This will move the camera to this position when the event is triggered.
* **Trigger**: click box under trigger to select **EVENTSTART** (EVENTSTART occurs when the quest begins. ).
* Add **Component [+]**: click and select **'TileEntrance'**.   This will display the tile when this event is triggered.

3: **Create a locked door, and an event to 'unlock' it and remove it.**

* Click **Quest**- and then click [**NEW**] to the right of [**DOOR**]
* Edit the name to 'Entrance' (**DoorEntrance**)
* Click [**>< Position**] and choose spot on the tile, rotating if necessary.
* **Color**: Change color if necessary.
* **Event**: Add dialog "A large wooden door with a keyhole".
* **Flag/Events**: To 'unlock the door' we need to create an event that will remove the door component. Before going further, Save, and then create an event called "RemoveDoorwithKey" (**EventRemoveDoorwithKey**). 
    * **EventRemoveDoorwithKey**: Click **Remove Components [+]**. Select "**DoorEntrance**".  This event, when triggered, will make the door disappear. You may also **Add Components [+]** here such as a second room tile(s).
    * Now go back to edit **DoorEntrance**. 
    * Click **Flags/Events**. Under **Trigger Events [+]**, select the 'EventRemoveDoorwithKey".
    * Click **Flags [+]**, create a flag called "**HaveKey**". This will make it so that clicking on the door will only trigger the event "EventRemoveDoorwithKey" if you have set the flag "HaveKey" from a previous event. 
        * Come back to this step after you finish creating step 5. Done step 5? Ok, go back to **EventRemoveDoorwithKey**, and click **Flags/Events**. 
        * Under **Trigger Events: [+]**,   select '**EventRevealRoom1**'. This will cause the next room(s) to appear after you open the door. Make sure the flag "**HaveKey**" is still present under **Flags**. Save your progress.

4: **Create a token which will function as a key to the door.**

* Click Quest, then click [**NEW**] to the right of [**TOKEN**]. Rename it to 'Key' by clicking [**E**] (**TokenKey**).
* **>< Position**: Click the position box once, then click on the room tile where you want the token to be located.
* Next box, select the **token type**: Select any color **objective** token.
* **Event**: This event will happen when you click on the token. Click [EVENT].
    * Add **dialog**: "You find a silver key".
    * **Flags/Events**: To remove the token after it is clicked you will need a new event. Save your progress. 
         * Create a new event called "**RemoveTokenKey**".
         * Event RemoveTokenKey: Click **Remove Components [+]** and select "**TokenKey**".
         * **Flags/Events**: Under **Set [+]**, select the flag you created previously called "**HaveKey**". Once the token is clicked, the token will be removed and a flag will be set showing that you have the key to open the door.

Ok, stop and save here and test your progress. Click on the door first - does it disappear? No? Good! Now click on the token. It should disappear. Now if you click back on the door, it should be able to be opened and it will disappear from the screen. You are now ready to create another room!

5: **Create a new room tile.**

* Click Quest - [**NEW**] to the right of [TILE]. Rename it, and position it. Rotate if needed.
* Create a new **Event** to reveal the new room tile. Call it "RevealRoom1" (**EventRevealRoom1**).
    * **Add Component: [+]** - Select the room tile you just created and any other adjacent tiles you wish to reveal.
    * **>< Position**: Unused (no camera change when revealed) or camera (moves camera during reveal). 


Now go back up to **section 3** above and add the "**EventRevealRoom1**" under **Trigger Events** to "**EventRemoveDoorwithKey**". This will reveal the new room tiles after the door is opened.
**Optional Pass/Fail test**: Instead of adding "EventRevealRoom1" as the event, instead make the event "**EventAwarenessTest**" (see section 5a below). 

5a: **Create a PASS/FAIL test to simulate a trapped door and Select a hero to take the test**. 
    Objective: Create a pass/fail test to awareness when the door is unlocked and opened by a hero. Simulates a trapped door.
* Create 3 events:
    * **EventPass**: Dialog: "You passed the test, and narrowly dodge getting struck by the spike as the door opens"
         * Click **Flags/Events**: Under trigger events, select "**EventRevealRoom1**". This will reveal the next room after you pass the test.
    * **EventFail**: Dialog: "You failed the test, and are struck by the spike as the door opens.\n\nTake 3 damage." (note: \n\n is a carriage return, and creates a new line). 
         * Click **Flags/Events**: Under **trigger events**, select "**EventRevealRoom1**". This will reveal the next room regardless of whether you pass or fail the test.
         * Click under **selection** and select **EventAwarenessTest** (it must be created). This will highlight the hero who took the test.
    * **EventAwarenessTest**: Dialog: "The door was trapped! Select the hero who opened the door and test their Awareness."
       * Click **[Min] and [Max]** and set each to **1**. This will require 1 hero to be selected to take the test. 
       * Click **Flags/Events**: Under **Trigger events**, select "**EventPass**". 
       * Under **Fail events**: select "EventFail".  Note: By adding the event to '**Fail Events**:', it creates the **[PASS] [FAIL]** icon boxes to appear (instead of Confirm) to simulate the test. 

6: **Add Monsters**

* Click **Quest**, then click [**NEW**] to the right of [Monsters]. 
* Rename it to 'Room1Goblins' by clicking [**E**] "**MonsterRoom1Goblins**".
* **>< Position**: Select position on the new room tile.
* **Normal/Unique**: For now, leave it as normal. You can change this if you'd like to add a special unique monster with Unique dialog info.
* **Types [+]**: For now, remove Shadow Dragon and replace it with **GoblinArcher**.  You may add several different monster groups under Types. The quest will select from any available starting at the top of the list.
* **Placement**:  Placement is needed to place individual monsters (specific placement of the individuals in a monster group). This may be used to tailor difficulty according to the number of heroes present. It is not needed to place a single monster group. (Use >< Position, above, to set the location of a monster group).

Save your progress.

6a. **Using MPlace to set individual monster positions**. If you wish to add individual monsters according to the number of heroes, create an 'MPlace' for a single monster.

* Create a [NEW] **Monster**, (**MonsterPlacedEttin**).
* Create a [NEW] **MPlace** in the Quest menu.
* Rename it using [**E**] to 'Room1Ettin' (**MPlaceRoom1Ettin**).
* **>< Position**: Select position where you want the monster to be located.
* **Rotate** if needed.
* **Minion/Master**: Select if you want your unique monster to be a **Minion** or **Master**. You could also create individual MPlaces for each monster in a group, and selectively place them.
* Go back to edit the unique Monster: "**MonsterPlacedEttin**".
    * **Placement**:  Click **[+] for each hero set**, and select "**MPlaceRoom1Ettin**".    This will allow you to tailor the difficulty by adding more or less monsters to the room, typically your placements should match the group limits for the monster type.

7: **Add Win/Lose condition events**.
* Create a new **Event** called 'EndWin' (**EventEndWin**).
   * Add **dialog** "You win!"
   * **Trigger**: Select **DefeatedMonsterGoblinArcher**. This will trigger the win condition after the goblins are defeated.
* Repeat creating a new **Event** 'EndLose' (**EventEndLose**). 
   * **Trigger**: Select **NoMorale**. Note: Just as in Road to Legend, NoMorale requires Morale to be less than 0 to trigger NoMorale.
   * **Dialog**: "You lose!". 
* The win or lose event must have "**End**" as part of the event name to end the quest.

Save your Quest and test it.