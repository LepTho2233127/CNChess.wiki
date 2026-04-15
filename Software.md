# Code documentation
Documentation of the entire code and its general structure is available [docs](https://leptho2233127.github.io/CNChess/)

# Camera
For this project, a camera is used to automatically detect the move made by the player. The camera can be any standard web-cam. The one we used is a Logitech C270 HD Webcam. It is plugged directly into the laptop running the python code.
### Calibration of the camera
In order for the camera algorithm to know where each square is on the board, we need to manually perform a four point calibration. 

**Here are the steps for calibrating the camera.**

_It is important that the camera is firmly secured and won't move after the calibration_
1. Go to the *Setting* page of the UI to access the calibration mode. A window with a picture of the board will pop-up on the screen. Make sure that the whole board is visible for the camera's point of view. If that is not the case, click 4 time on the screen to close the pop-up, make adjustment to the camera position and lauch the calibration mode again.
2. On the pop-up window, click on the bottom left corner of the board.
3. Click on top left corner, the top right corner and the bottom right corner in this order.
4. The pop-up window will close and the calibration points are saved.
5. The camera is now ready to detect the player's move.

<img width="491" height="432" alt="window_calib" src="https://github.com/user-attachments/assets/c97f3963-c3ab-4cf0-b913-d754a385a627" /> 
<img width="344" height="344" alt="image" src="https://github.com/user-attachments/assets/7e6cfb32-37f6-4b01-8edb-4a98cbe5cd97" />


# CNChess UI Architecture

## Overview

The CNChess user interface follows a **Model-View-Controller (MVC)** pattern implemented with PyQt6. The UI layer is completely separated from the underlying game logic and hardware control, enabling clean code organization and maintainability.

---

## File Structure

```
ui/
├── main_ui.py              # Main application window & page manager
├── home_page.py            # Home menu view + controller
├── game_page.py            # Game interface view + controller
├── settings_page.py        # Settings view + controller
├── dialog_ui.py            # Reusable dialog components
├── gamePage.ui             # Qt Designer UI definition for game page
├── homePage.ui             # Qt Designer UI definition for home page
├── cnchess_theme.qss       # Global stylesheet (QSS)
└── assets/                 # UI resources (images, icons, etc.)
    ├── chess_assets/
    ├── CNChess_logo.png
    └── captured_image.jpg
```
---

## Component Architecture

### 1. **Main Application Window** (`main_ui.py`)

**Class:** `MainUI(QMainWindow)`

**Purpose:** Central hub managing page navigation and lifecycle.

**Key Responsibilities:**
- Creates and manages a `QStackedWidget` to hold 3 pages without destroying/recreating them
- Instantiates all three page views:
  - `HomeView` (home page)
  - `GameView` (game page)
  - `SettingsView` (settings page)
- Connects signals from page controllers to navigation methods
- Manages global stylesheet application
- Handles fullscreen mode toggle (F11) and ESC key


### 2. **Home Page View** (`home_page.py`)

**Class:** `HomeView(QWidget)`

**Purpose:** Main menu for game initialization with difficulty/color/time selection.

**Key Components:**
- Logo display
- Difficulty buttons (Easy, Medium, Hard)
- Time control buttons (3 min, 5 min, 10 min, no limit)
- Player color selection (White/Black)
- Menu buttons (Start, Settings)

**Controller:** `HomePageController` (lines 443+)

---

### 3. **Game Page View** (`game_page.py`)

**Class:** `GameView(QWidget)`

**Purpose:** Main game interface with board, clocks, and move history.

**Key Components:**

#### **Board Widget** (Custom rendered chess board)
- Chess squares with dynamic highlighting
- Piece interaction (click to select, drag to move)
- Valid move indicators
- Signal: `squared_clicked_signal` emitted on click

#### **Chess Clocks** (lines ~160+)
- **Class:** `ChessClock(QWidget)`
- White and black countdown timers
- Emits `outOfTime_signal` when time expires

#### **Move History List**
- Display of all moves in PGN notation
- Navigation buttons to review past moves

#### **UI Controls**
- Start Game button (initiate game/computer move)
- Resign button (forfeit game)
- Move Back/Forward buttons (review moves)
- Settings and Quit buttons

**UI File:** `gamePage.ui` (Qt Designer format - loaded via `uic.loadUi()` at lines ~221+)

**Controller:** `GamePageController` (lines 388+)

---

### 4. **Settings Page View** (`settings_page.py`)

**Class:** `SettingsView(QWidget)`

**Purpose:** Calibration, manual control, and board capture display.

**Key Components:**
- Manual X/Y position controls (spinbox inputs)
- Home button (return gantry to home position)
- Captured board image display
- Position coordinate display from `GamePageController`

**Controller:** `SettingsController` (lines 405+)

**Worker Threads:**
- `SendPositionWorker` - Send individual positions to gantry
- `SendHomeWorker` - Execute home command


---

### 5. **Reusable Dialog Components** (`dialog_ui.py`)

**Classes:**
- `WinnerDialog` - Display game result
- `DrawDialog` - Display draw offer/result
- `TurnIndicatorWidget` - Show whose turn it is (white/black)
- `InvalidMoveDialog` - Alert for illegal moves
- `PromotionWidget` - Pawn promotion selection dialog
- `WaitingDialog` - Show loading/waiting state

---

## MVC Structure

### **Model** (NOT in `ui/` directory)
- **Source:** `../CNChess.py`
- **Responsibilities:**
  - Game state management (chess board, moves, difficulty)
### **View** (In `ui/` directory)
- **Classes:** `HomeView`, `GameView`, `SettingsView`
- **Responsibilities:**
  - Display UI widgets
  - Render chess board and pieces
  - Show game state (clocks, move history, scores)
  - Layout management

### **Controller** (Nested in View files)
- **Classes:** `HomePageController`, `GamePageController`, `SettingsController`
- **Responsibilities:**
  - Handle user input (button clicks, board interactions)
  - Call appropriate model methods
  - Update views via signals/slots
  - Manage worker threads for non-blocking operations

---

## Signal/Slot Data Flow Example: Making a Chess Move

```
User clicks on physical button on board indicating the end of his turn
    ↓
Interrupt on ESP-32 sends "PLAYED" message
    ↓
GamePageController.on_wait_button_finished() is called
    ↓
Camera takes a picture and extracts a chess move
    ↓
Validate move with CNChess model (chess_game.is_legal_move()) 
    ↓
If valid:
  - Update CNChess board state
  - Calculate gantry path via Control.get_path()
  - Create SendPathWorker thread
    ↓
  SendPathWorker.run() in separate thread
    - Call Communication.send_path()  [non-blocking]
    - Emit finished signal when complete
    ↓
  Back in main thread:
    - GamePageController receives finished signal
    - Update GameView display:
      * Highlight board squares
      * Update move history list
      * Switch chess clocks
      * Update scores
    ↓
  If computer's turn:
    - Use Stockfish to calculate move
    - Repeat above flow automatically

If not valid :
  - Show invalid move dialog
  - Calculate gantry path to reverse the move
  - Sends the path with SendPathWorker.run()    
```

## Styling & Theme

**Global Stylesheet:** `cnchess_theme.qss`
- Loaded at `MainUI.__init__()` (lines 41-46)
- Applied to entire application via `self.setStyleSheet()`
- Defines colors, fonts, borders for all widgets

**Chess Board Colors:**
- Light squares: `#F0D9B5`
- Dark squares: `#B58863`
- Highlight (selected/valid moves): `#B9B9B9`


## Initialization Flow

```
main.py
    │
    ├─ Instantiate main classes
    │  ├─ CNChess() → chess_game (game state)
    │  ├─ Control() → control (pathfinding)
    │  ├─ Cam() → cam (board vision)
    │  └─ Communication() → communication (hardware)
    │
    ├─ Create QApplication
    │
    └─ Create MainUI(chess_game, control, communication, cam)
       │
       ├─ Load global stylesheet
       │
       ├─ Create QStackedWidget
       │
       ├─ Create HomeView(chess_game)
       │  └─ Instantiate HomePageController
       │
       ├─ Create GameView(chess_game, control, communication, cam)
       │  └─ Instantiate GamePageController
       │  └─ Load gamePage.ui file
       │
       ├─ Create SettingsView(communication, cam)
       │  └─ Instantiate SettingsController
       │
       └─ Connect all signals/slots for navigation
```

## Key Design Principles

1. **Separation of Concerns**
   - UI layer (`ui/`) has zero knowledge of hardware details
   - Model layer has zero knowledge of PyQt
   - Controllers act as intermediaries

2. **Non-Blocking Operations**
   - Long-running hardware operations use worker threads
   - Main UI thread always responsive

3. **Signal-Driven Architecture**
   - Loose coupling via Qt signals/slots
   - Page navigation via signals, not direct method calls
   - Model updates propagate to views via signals

4. **Reusable Components**
   - Dialog widgets in `dialog_ui.py`
   - Global stylesheet for consistent theme
   - Worker thread pattern for hardware communication

5. **Qt Designer Integration**
   - Game page UI defined in `gamePage.ui` (XML format)
   - Loaded dynamically with `uic.loadUi()`
   - Allows visual design in Qt Designer tool

## Future Considerations

- **Responsive Design:** Board scaling for different screen resolutions
- **Animation:** Piece movement animations during gantry execution
- **Accessibility:** Keyboard shortcuts, high-contrast mode
- **Customization:** User-configurable themes beyond `cnchess_theme.qss`
- **State Persistence:** Save game settings and calibration between sessions






