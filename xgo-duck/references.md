# Project references

| Topic | Source |
|---|---|
| XGO lineage, V2 vs V5 and print preparation | [Luwu Dynamics hardware](https://github.com/LuwuDynamics/xgoduck_hardware/tree/4496fad52041db1cad36ded6cc49d942e037b4af) |
| V2 standard manufacturing STLs | [V2 individual parts](https://github.com/LuwuDynamics/xgoduck_hardware/tree/4496fad52041db1cad36ded6cc49d942e037b4af/structure/V2_STANDARD_) |
| Servo supplier connector numbering, all-black harness, current and voltage data | [Component notes](https://github.com/LuwuDynamics/xgoduck_hardware/blob/4496fad52041db1cad36ded6cc49d942e037b4af/docs/BOM.md) |
| Assembly operations, fasteners and photos | [Step-by-step body assembly](https://www.xgorobot.com/duck-developer-guide/06-assembly.en.html) and [manufacturer’s 25-page body PDF](https://wiki.xgorobot.com/uploads/files/2026/11/6e0ce2e0-9954-454c-af08-f75dde552f13.pdf) |
| Inspect parts and assembly in 3D online | [XGO Duck on Digimals](https://digimals.com/xgo/) |
| Joint assignments and setup | [Servo configuration](https://www.xgorobot.com/duck-developer-guide/05-servo-setup.en.html) and [physical reference diagrams](https://www.xgorobot.com/duck-developer-guide/07-calibration-control.en.html) |
| Physical register references for this particular XGO profile | [duck_config.h](https://github.com/LuwuDynamics/xgoduck_runtime_arduino/blob/0ba5cdcc2fef9b0da12fa11b338926c1fad8496e/sketch/duck_config.h) and [scs_bus.h](https://github.com/LuwuDynamics/xgoduck_runtime_arduino/blob/0ba5cdcc2fef9b0da12fa11b338926c1fad8496e/sketch/scs_bus.h) |
| HD-1910-C001 and firmware compatibility | [FEETECH software notes](https://ftservo.github.io/ftservo-wiki/en/products/models/hd-1910-c001/software/) and [physical specifications](https://ftservo.github.io/ftservo-wiki/en/products/models/hd-1910-c001/main/) |
| FE-URT-2 | [FEETECH adapter list](https://ftservo.github.io/ftservo-wiki/tools/adapters/) and [labeled connections](https://armdojo.com/blogs/guides/feetech-servo-setup-guide-fe-urt-2-wiring-voltage-ids) |
| Supplier's Windows configuration tool | [FEETECH FD](https://www.goodservo.com/software/) |
| Black Bus Servo Adapter (A) shown in the earlier comparison | [Waveshare interface guide](https://docs.waveshare.com/Bus_Servo_Adapter_A) |
| Pi power, pin numbering and I2C | [Raspberry Pi setup](https://www.raspberrypi.com/documentation/computers/getting-started.html), [GPIO](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#gpio), [I2C settings](https://www.raspberrypi.com/documentation/computers/configuration.html) |
| SEN0693 | [DFRobot module pinout](https://wiki.dfrobot.com/sen0693/) and [address pads](https://wiki.dfrobot.com/sen0693/docs/24059) |
| BMI323 protocol, data-ready flags and normal-mode example | [Bosch datasheet](https://www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bmi323-ds000.pdf), sections 4.3, 5 and 7 |
| Simulation | [XGO Duck RL model](https://github.com/LuwuDynamics/xgoduck_rl/tree/a4c78aacd5eaa724cf246fe12d24bfe1e837fa50/src/mjlab_microduck/robot/xgoduck), [MuJoCo Python](https://mujoco.readthedocs.io/en/stable/python.html) |
| Windows Python | [Python for Windows](https://www.python.org/downloads/windows/) |


Original mechanical design and training model from Luwu Dynamics, building on Microduck by Pollen Robotics. The original hardware drawings, FD and UNO Q application remain with their publishers. The included physics model’s license and attribution are in the physics folder.
