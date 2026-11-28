# Pose-controlled exercise game

A webcam game where you play with your whole body. The screen asks for a movement, and when you do it you score a point and a new one appears. You have 30 seconds to do as many as you can.

![Gameplay demo](docs/demo.gif)

Built as a serious game for health for the Human-Computer Interaction course at the University of Alicante. The in-game text is in Spanish.

## How it works

- **Pose estimation:** [MediaPipe Pose Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/pose_landmarker) tracks 33 body landmarks on every webcam frame.
- **One state machine per movement:** each movement first waits for a starting pose (standing straight, arms down...) and only then checks for the target pose. This stops the game from counting a movement the player was already doing.
- **Proportions instead of fixed distances:** checks compare body parts with each other, for example the hip to knee distance against the length of the shin. The same thresholds work whether the player is close to the camera or far away.
- **Visibility filter:** a movement is only checked when the landmarks it needs are visible with enough confidence.

Movements: jump, touch your toes, squat, raise your arms and raise your left or right knee.

## Run it

You need [Conda](https://www.anaconda.com/docs/getting-started/miniconda/install) and a webcam.

```bash
conda create -n IPM python=3.12
conda activate IPM
git clone https://github.com/UnaiHarvey/juego-ipm.git
cd juego-ipm
pip install -r requirements.txt
python download_models.py   # downloads the MediaPipe models into models/
python app.py
```

## How to play

1. The game opens in full screen. Stand a few metres from the camera so your whole body is visible.
2. Press ENTER to start. A 3 second countdown begins.
3. Do the movement shown at the top. Your score and the remaining time are at the bottom.
4. When time runs out your score appears. Press ENTER to play again or ESC to quit.

## Project structure

| File | What it does |
|---|---|
| `app.py` | Webcam loop, pose detection, game screens and scoring |
| `movimientos.py` | One class per movement with its detection logic |
| `config.py` | Model path and settings |
| `download_models.py` | Downloads the MediaPipe models |

To add a movement, create a class that inherits from `Movimiento`, implement `verificar()` and add it to the `MOVIMIENTOS` list.

## Authors

- [Raúl Uclés Lajara](https://github.com/RaulUclesLajara1): game structure, jump and touch your toes.
- [Unai Harvey Gutiérrez](https://github.com/UnaiHarvey): squat, raise your arms, raise your knee and full screen mode.

Built on the starter code provided by the course (webcam streaming and MediaPipe setup). Original repository: [RaulUclesLajara1/juego-ipm](https://github.com/RaulUclesLajara1/juego-ipm).
