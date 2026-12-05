# VISTA 2050: how to run and test it

## 1. Set up (once)
1. Install Python 3.10, 3.11 or 3.12 from python.org. On Windows tick "Add Python to PATH".
2. Unzip the project and open a terminal inside the `vista2050` folder.
3. Create an environment:
   - Windows: `python -m venv .venv` then `.venv\Scripts\activate`
   - Mac or Linux: `python3 -m venv .venv` then `source .venv/bin/activate`
4. `pip install -r requirements.txt`
5. Optional, to use XGBoost: `pip install xgboost`. It is picked up automatically.
   This path has not been tested yet, so run the stress test after installing it.

## 2. Run the simulation
    python run_simulation.py
The first start trains the models, which can take several minutes. They are saved in
`models.joblib`. Use `--retrain` after changing the simulator.
Open http://127.0.0.1:5000. Stop with Ctrl+C.

## 3. Things to try
| Do this | You should see |
|---|---|
| Set Wind to 19 | Watch |
| Set Tower motion to 18 | Alert; screens say to follow staff |
| Tick Camera East under "Fail a sensor" | Data check; no forecast |
| Add 150 people to South | A warning; open "Current operations" to acknowledge it |
| Set minutes per second to 10 | The day runs faster |
| Change "Screen advisor" | Flow formula or learned two-model advisor |

Press Restart between experiments.

## 4. Automatic tests
    python stress_test.py     # scenarios, forecast errors, advisor comparison
    python test_deploy.py     # live pipeline on drawn pictures (needs section 5 install)

## 5. Live demo with cameras
    pip install -r requirements-deploy.txt
    python tools/make_markers.py

**Build the floor**
- Print the four corner images so the black square is 8 cm wide, and measure it.
  For another size, pass `--marker-size` in metres.
- Lay them flat at the corners of a rectangle: NW, NE, SE, SW. Start with about 90 x 70 cm.
  The centre of each marker is the corner.
- Print cutout tags and fix one to each cutout, low down, facing the cameras.
  Give each cutout its own number.
- Put one camera in front and one at the side, both raised and looking down, so that
  each sees all four corners. Do not move them while running.

**Start**
    python run_deploy.py --cameras 0 1 --show
If the wrong camera opens, try other numbers (1 2). With one camera: `--cameras 0`.
Press q in a camera window to stop.

**Check it**
1. Count cutouts per zone by eye. On screen each figure stands for 40 visitors
   (change with `--people-per-figure`).
2. Compare the "Measured demo floor" area with your tape measure.
3. Cover a lens: expect Data check, or Alert if one is already active.
4. Repeat with ten different layouts and record right and wrong counts for your poster.

### Marker positions are approximate
A tag standing upright is placed by its bottom edge. Keep it close to the floor.

## 6. Skeleton mode (real people)
1. Download a "Pose Landmarker" model file from Google's MediaPipe website and put it in
   this folder as `pose_landmarker_lite.task`.
2. `python run_deploy.py --mode skeleton --cameras 0 1 --show`

**Not tested.** It needs whole bodies including ankles in view. The floor must be large
enough for people (a few metres), with larger corner markers. Cardboard cutouts may not
be detected. People close together may be counted once.

## 7. Arduino
Parts: Arduino Uno, MPU6050 accelerometer, 4 LEDs, 4 resistors (about 220 ohm).

| Part | Pin |
|---|---|
| MPU6050 VCC, GND | 5V, GND (check your module accepts 5V) |
| MPU6050 SDA, SCL | A4, A5 |
| LEDs Normal, Watch, Alert, Data check | 8, 9, 10, 11 (resistor to GND) |

Open `arduino/vista_node/vista_node.ino` in the Arduino IDE, upload it, close the Serial
Monitor, then:

    python run_deploy.py --cameras 0 1 --arduino COM3

Use your own port name. **The sketch has not been compiled or run on a board.**
Motion is multiplied by 0.1 (`motion_scale` in `vista/deploy/live.py`) because a table
model shakes far more than the tower. Tune it: still model gives Normal, fan gives Watch
or Alert. Unplugging the sensor should give Data check.

## 8. If something fails
| Problem | Fix |
|---|---|
| `No module named ...` | Activate the environment and repeat the pip install |
| Page does not load | Keep the terminal running; check for an error in it |
| "has not seen all four corner markers" | More light, less glare, move the camera back |
| Serial port error | Close the Serial Monitor; check the port name |

## 9. What to say honestly
- Models learn from our own simulator, so scores do not describe the real tower.
- Thresholds and areas are placeholders.
- The system advises only; staff decide.
- In the live demo, one tick (1 second) is treated as one minute.
