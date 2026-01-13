# Subsystems
## Drive
A 4 module swerve drive. Uses REV swerve kits

Hardware...
- 4 REV NEO (Spark MAX) : CAN
- 4 REV NEO 550 (Spark MAX) : CAN

Sensors...
- 4 REV Through Bore Absolute Encode (Attached to NEO 550 Spark MAX) : CAN
- 4 REV Hall Effect Encoder (Part of the REV NEO) : CAN

### Swerve Module
A helper class that wraps the state associated with a single swerve module.

## Intake
A four bar system to place fuel from the ground into the hopper system.

Hardware...
- Motors TBD (Spark MAX) : CAN
- 2 motors four bar
- 2 motors for wheels

Sensors...
- Encoder for Extension Pos : CAN?
- Encoder for Intake Speed : CAN? 
- Safety Backup for extension : DIO

## Shooter
Shoots the fuel into the hub.

Hardware...
- Motor(s) TBD (Spark MAX) : CAN

Sensors...
- Encoder for variable distance speed calc

## Hopper
Stores fuel from the intake and feeds it to the shooter.

Hardware...
- Motor(s) TBD (Spark MAX) : CAN

Sensors
- Something to indicate hopper is full
- Sensors along hopper to keep feed evenly spaced for consistent shooting : DIO

## Climb
The subsystem that climbs the tower

Hardware...
- Motors TBD (Spark Max)

Sensors...
- 

## Lights
Various LEDs that can be used to convey statuses to the drive team.

Hardware...
- Addressable LEDs : PWM

## Vision
Coordinates camera(s) and their streams

Hardware...
- Jetson Nano : Ethernet

Sensors...
- TBD Camera(s) : USB