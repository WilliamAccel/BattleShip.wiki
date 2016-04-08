Bugs that have been found in the code will be documented here. For future reference a note will also be made of any commented out code or notes left that need attention.

The following have been found in the original VB code.

### Bugs
* The compiler is listing the folllowing errors post code conversion.<br>
src\Model\SeaGrid.cs(22,36): error CS0071: An explicit interface implementation of an event must use event accessor syntax <br>
src\Model\SeaGrid.cs(22,44): error CS1519: Invalid token ';' in class, struct, or interface member declaration<br>
src\Model\SeaGridAdapter.cs(32,3): error CS1024: Preprocessor directive expected<br>
src\Model\SeaGridAdapter.cs(32,10): error CS1025: Single-line comment or end-of-line expected<br>
src\Model\SeaGridAdapter.cs(81,3): error CS1024: Preprocessor directive expected<br>
src\Model\SeaGridAdapter.cs(81,7): error CS1025: Single-line comment or end-of-line expected<br>
src\Model\SeaGridAdapter.cs(55,36): error CS0071: An explicit interface implementation of an event must use event accessor syntax<br>
src\Model\SeaGridAdapter.cs(55,44): error CS1519: Invalid token ';' in class, struct, or interface member declaration<br>

### Commented out code
The following lines of code have been turned into comments and are therefore not being used.

MenuController.vb<br>
line 117 ` SwinGame.DrawText("Main Menu", Color.White, GameFont("ArialLarge"), 50, 50)` <br>
line 127 ` SwinGame.DrawText("Paused", Color.White, GameFont("ArialLarge"), 50, 50)` <br>
line 140 ` SwinGame.DrawText("Settings", Color.White, GameFont("ArialLarge"), 50, 50)` <br>
line 173 ` SwinGame.FillRectangle(Color.White, btnLeft, btnTop, BUTTON_WIDTH, BUTTON_HEIGHT)` <br>

DeploymentController.vb<br>
line 118 `SwinGame.DrawText("U/D", Color.Gray, GameFont("Menu"), UP_DOWN_BUTTON_LEFT, TOP_BUTTONS_TOP)` <br>
line 119 `SwinGame.DrawText("L/R", Color.White, GameFont("Menu"), LEFT_RIGHT_BUTTON_LEFT, TOP_BUTTONS_TOP)` <br>
line 122 `SwinGame.DrawText("L/R", Color.White, GameFont("Menu"), LEFT_RIGHT_BUTTON_LEFT, TOP_BUTTONS_TOP)` <br>
line 123 `SwinGame.DrawText("L/R", Color.Gray, GameFont("Menu"), LEFT_RIGHT_BUTTON_LEFT, TOP_BUTTONS_TOP)` <br>
line 133 `SwinGame.FillRectangle(Color.LightBlue, SHIPS_LEFT, SHIPS_TOP + i * SHIPS_HEIGHT, SHIPS_WIDTH, SHIPS_HEIGHT)`<br>
line 134 `Else`<br>
line 135 `SwinGame.FillRectangle(Color.Gray, SHIPS_LEFT, SHIPS_TOP + i * SHIPS_HEIGHT, SHIPS_WIDTH, SHIPS_HEIGHT)`<br>
line 138 `SwinGame.DrawRectangle(Color.Black, SHIPS_LEFT, SHIPS_TOP + i * SHIPS_HEIGHT, SHIPS_WIDTH, SHIPS_HEIGHT)` <br>
line 139 `SwinGame.DrawText(sn.ToString(), Color.Black, GameFont("Courier"), SHIPS_LEFT + TEXT_OFFSET, SHIPS_TOP + i * SHIPS_HEIGHT)` <br>
line 146 `SwinGame.FillRectangle(Color.LightBlue, PLAY_BUTTON_LEFT, PLAY_BUTTON_TOP, PLAY_BUTTON_WIDTH, PLAY_BUTTON_HEIGHT)` <br>
line 147 `SwinGame.DrawText("PLAY", Color.Black, GameFont("Courier"), PLAY_BUTTON_LEFT + TEXT_OFFSET, PLAY_BUTTON_TOP)` <br>

UtilityFunctions.vb <br>
line 121 `If small Then fillColor = _SMALL_SHIP Else fillColor = _LARGE_SHIP`<br>