# DexJoCo v1.1 state contracts

The robot field has 23 measured coordinates per arm, with the right arm first in two-arm tasks. Each block contains world position in metres, a scalar-first unit quaternion and 16 finger angles in radians. Seven-coordinate pose fields contain world position and the same orientation convention. Single coordinates are articulated joint values in native units. The controller receives an action index at 50 Hz. No hidden physical coefficients, contacts, scores or evaluator state enter these packets.

| Task | Physical goal | Controls | State size | Fields and widths |
|---|---|---:|---:|---|
| water_plant | Aim the sprayer at the plant and water it without spraying elsewhere. | 1000 | 45 | robot (23), table (7), sprayer (7), plant (7), trigger (1) |
| fold_glasses | Fold both temples and place the glasses in the case. | 1200 | 46 | robot (23), table (7), glasses (7), case (7), hinge_0 (1), hinge_1 (1) |
| click_mouse | Move the mouse onto the pad and click the button. | 1200 | 46 | robot (23), table (7), mouse (7), pad (7), button_0 (1), button_1 (1) |
| pinch_tongs | Pick up the tongs, pinch three times and hold up. | 1000 | 38 | robot (23), table (7), tongs (7), hinge (1) |
| pick_bucket | Lift the bucket by its handle with the food inside. | 1200 | 45 | robot (23), table (7), bucket (7), box (7), handle (1) |
| hammer_nail | Use the hammer to drive the nail in. | 1000 | 51 | robot (23), table (7), hammer (7), nail (7), board (7) |
| bimanual_microwave_cook | Put the hot dog in the microwave, close the door and press start. | 1100 | 75 | robot (46), table (7), oven (7), door (7), food (7), door_angle (1) |
| bimanual_unlock_ipad | Enter 123 on the tablet using the right fingertips. | 1200 | 67 | robot (46), table (7), tablet (7), stand (7) |
| bimanual_hanoi | Stack the discs on post C in legal Hanoi order, largest at the bottom. | 1500 | 81 | robot (46), table (7), base (7), large (7), medium (7), small (7) |
| bimanual_assembly | Insert the peg into the tray socket. | 1500 | 67 | robot (46), table (7), peg (7), tray (7) |
| bimanual_photograph | Aim the camera at the logo and press the shutter. | 1000 | 67 | robot (46), table (7), camera (7), logo (7) |

## Wording history

The table gives the standard short goals used for subsequent launches. Some early task descriptions were shorter and two received goal clarifications. See the [wording audit and prospective comparison](dex11_wording.md).
