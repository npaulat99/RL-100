Initial system architecture
Components

Radar Front-End
|
ADC
|
MCU (STM32 class)
|
RTOS
|
Communication Stack
| |
RS-485 Ethernet
|
HART

Preliminary hardware decisions
MCU

Candidate: STM32H7 family

Ethernet

100BASE-TX

External flash

16 MB QSPI flash

Security hardware

No dedicated secure element currently planned.

Possibility under evaluation.