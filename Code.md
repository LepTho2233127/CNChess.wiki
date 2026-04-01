# Documentation of the code used for the project
## Camera
For this project, a camera is used to automatically detect the move made by the player. The camera can be any standard web-cam. The one we used is a Logitech C270 HD Webcam. It is plugged directcly into the laptop running the python code.
### Calibration of the camera
In order for the camera algorithm to know where each square is on the board, we need to manually perform a four point calibration. The calibration mode is accessed in the *Settings* page of the UI. When entering the calibration mode, a window with a picture of the board will pop-up on the screen. Starting form the bottom left corner of the board and going clockwise, click on each of the four points defined by the board's square.

<img width="614" height="540" alt="window_calib" src="https://github.com/user-attachments/assets/c97f3963-c3ab-4cf0-b913-d754a385a627" />
