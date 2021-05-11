To set actuator data of the robotic arm, use the following code
```
UnityInstance.send("RoboticArm", "SetActuators", actuatorData);
```
where **actuatorData** is a JSON string formatted in the following way

```
{
    "motors": [
        {
            "motorIndex": 0,
            "force": 1.0,
            "targetVelocity": 1.0,
            "freeSpin": true
        }
    ]
}
```
**motorIndex** corresponds to the following motors in the arm
| Index | Motor |
| ------|-------| 
| 0 | Base Lid  | 
| 1 | Shoulder  | 
| 2 | Elbow     | 
| 3 | Wrist     | 
| 4 | Right Claw| 
| 5 | Left Claw |