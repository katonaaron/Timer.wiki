Table of Contents
=================
1. [Specification](#specification)

1. [Implementation](#implementation)

1. 1. [Black Box](#black-box)

1. 1. [State Diagram](#state-diagram)

1. 1. [The states](#the-states)

1. 1. [Communication between the command unit and the execution unit](#communication-between-the-command-unit-and-the-execution-unit)

1. 1. [Command Unit](#command-unit)

1. 1. 1. [Memory map](#memory-map)

1. 1. [Execution Unit](#execution-unit)

1. 1. 1. [Minute-Second Counter (MSCounter)](#minute-second-counter-mscounter)

1. 1. 1. [Outputs](#outputs)

1. 1. [Top Module](#top-module)

1. [Justification of the chosen solution](#justification-of-the-chosen-solution)

1. [Instructions for use and maintenance](#instructions-for-use-and-maintenance)

1. 1. [Instructions for use](#instructions-for-use)

1. 1. [Maintenance](#maintenance)

1. [Further development](#further-development)

Specification
=============

The timer has 3 buttons: M (for minutes), S (for seconds) and
START/STOP. It has four seven-segment displays that are configured to
show two digits for minutes and two digits for seconds. Thus, the
maximal value can be 99 minutes and 59 seconds.

The timer has two operating modes: it can count up or down. When the
device is initialized using the RESET switch, zeros will be shown on the
displays. If the START/STOP button is pressed, the timer will count up
until 99 minutes and 59 seconds and then it will go to the initial
state.

If in any state the M button is pressed, the value of the minutes will
be incremented, if in any state the S button is pressed, the value of
the seconds will be incremented. If either M or S is pressed the new
value will be constantly shown on the displays. In this state if the
START/STOP button is pressed, the timer will count down. When the value
is decremented to zero, an alarm signal will be activated for a period
that is equal with the ALARM\_LENGTH 4-bit input signal, which is
connected to four switches.

If the timer is counting and the START/STOP button is pressed, the timer
will stop counting and will preserve its value of minutes and seconds
indefinitely. If the START/STOP button is pressed again, the timer
continues to count to the same direction.

If M and S are pressed at the same time the counter resets itself to the
initial state.

Implementation
==============

Black Box
---------
![Black Box](https://user-images.githubusercontent.com/33594498/67392371-14dfcc00-f5a9-11e9-8c98-fde76f93b63c.png)

The main circuit contains the "m", "s" and
"start\_stop" inputs, which correspond to the three buttons. The
"alarm\_length" port represents the 4 switches; its binary value sets
the duration of the "alarm" output. The "second0", "second1", "minute0",
"minute1" outputs are the value of the current minutes and seconds,
converted such that each can be connected directly to a seven
segment-display. Furthermore, there is the "clock" and "ce" (clock
enable) signal, and the "reset" signal, with which the circuit can be
initialized.

State Diagram
-------------

![image](https://user-images.githubusercontent.com/33594498/67392265-e4982d80-f5a8-11e9-8320-8044605425b5.png)

The states
----------

According to the state diagram, there are four states. Therefore 2 bits
are needed for encoding.

-   Hold Up: The timer isn't counting, but if the "start\_stop" button
    is pressed, it will count up.

-   Hold Down: The timer isn't counting, but if the "start\_stop" button
    is pressed, it will count down.

-   Count Up: The timer is counting up.

-   Count Down: The timer is counting down.

<table><tbody><tr><td colspan="2">&nbsp;</td><td colspan="2">Q<sub>0</sub></td></tr><tr><td colspan="2">&nbsp;</td><td>0</td><td>1</td></tr><tr><td rowspan="2">Q<sub>1</sub></td><td>0</td><td>Hold Up</td><td>Hold Down</td></tr><tr><td>1</td><td>Count Up</td><td>Count Down</td></tr></tbody></table>

Communication between the command unit and the execution unit
-------------------------------------------------------------

![CU and EU](https://user-images.githubusercontent.com/33594498/67392611-89b30600-f5a9-11e9-9b74-8f235ad30b04.png)


The command unit and the execution unit are connected by two signals:
the "command" signal and the "tc" signal. The "tc" signal is activated
by the execution unit when the counter reached its ultimate value in the
current direction. It signals the command unit that the counting must be
stopped.

The command unit using the "command" signal communicates with the
execution unit. The bits have the following meaning:



| Bit     | 3                                   | 2                                   | 1                                     | 0     |
|---------|-------------------------------------|-------------------------------------|---------------------------------------|-------|
| Meaning | Increments the value of the seconds | Increments the value of the minutes | Direction:  0: count up 1: count down | Reset |

Command Unit
------------

![CU](https://user-images.githubusercontent.com/33594498/67392738-c2eb7600-f5a9-11e9-84a3-cb0e340ad66f.png)

The command unit has as inputs the four buttons, the "clock", "reset"
and "ce" signals, and the "tc" signal which originates from the
execution unit. Its only output is the 4 bit "command" signal that
determines the operations of the execution unit.

The command unit is implemented using a ROM and a register. The latter
delays the next state (Q<sub>1</sub><sup>+</sup>, Q<sub>0</sub><sup>+</sup>), after one clock pulse it will
become the current state (Q<sub>1</sub>, Q<sub>0</sub>).

### Memory map

x = don't care

<table><thead><tr><th>State</th><th>Q<sub>1</sub></th><th>Q<sub>0</sub></th><th>TC</th><th>M</th><th>S</th><th>START_STOP</th><th>Q<sub>1</sub><sup>+</sup></th><th>Q<sub>0</sub><sup>+</sup></th><th>Inc. s</th><th>Inc. m</th><th>Dir</th><th>Reset</th></tr></thead><tbody><tr><td rowspan="5">Hold Up</td><td>0</td><td>0</td><td>x</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>x</td><td>0</td><td>0</td><td>1</td><td>1</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>x</td><td>0</td><td>1</td><td>x</td><td>0</td><td>1</td><td>1</td><td>0</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>x</td><td>1</td><td>0</td><td>x</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>0</td></tr><tr><td>0</td><td>0</td><td>x</td><td>1</td><td>1</td><td>x</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td></tr><tr><td rowspan="5">Hold Down</td><td>0</td><td>1</td><td>x</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td></tr><tr><td>0</td><td>1</td><td>x</td><td>0</td><td>0</td><td>1</td><td>1</td><td>1</td><td>1</td><td>0</td><td>1</td><td>0</td></tr><tr><td>0</td><td>1</td><td>x</td><td>0</td><td>1</td><td>x</td><td>0</td><td>1</td><td>1</td><td>0</td><td>0</td><td>0</td></tr><tr><td>0</td><td>1</td><td>x</td><td>1</td><td>0</td><td>x</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>0</td></tr><tr><td>0</td><td>1</td><td>x</td><td>1</td><td>1</td><td>x</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td></tr><tr><td rowspan="6">Count Up</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr><tr><td>1</td><td>0</td><td>0</td><td>0</td><td>1</td><td>x</td><td>0</td><td>1</td><td>1</td><td>0</td><td>0</td><td>0</td></tr><tr><td>1</td><td>0</td><td>0</td><td>1</td><td>0</td><td>x</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>0</td></tr><tr><td>1</td><td>0</td><td>0</td><td>1</td><td>1</td><td>x</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td></tr><tr><td>1</td><td>0</td><td>1</td><td>x</td><td>x</td><td>x</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr><tr><td rowspan="6">Count Down</td><td>1</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>1</td><td>1</td><td>0</td><td>1</td><td>0</td></tr><tr><td>1</td><td>1</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td></tr><tr><td>1</td><td>1</td><td>0</td><td>0</td><td>1</td><td>x</td><td>0</td><td>1</td><td>1</td><td>0</td><td>0</td><td>0</td></tr><tr><td>1</td><td>1</td><td>0</td><td>1</td><td>0</td><td>x</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>0</td></tr><tr><td>1</td><td>1</td><td>0</td><td>1</td><td>1</td><td>x</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td></tr><tr><td>1</td><td>1</td><td>1</td><td>x</td><td>x</td><td>x</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr></tbody></table>

From the table above, we can deduce the memory map:

<table><thead><tr><th>State</th><th>Address (H)</th><th>Command (H)</th></tr></thead><tbody><tr><td rowspan="10">Hold Up</td><td>00</td><td>00</td></tr><tr><td>01</td><td>28</td></tr><tr><td>02-03</td><td>18</td></tr><tr><td>04-05</td><td>14</td></tr><tr><td>06-07</td><td>01</td></tr><tr><td>08</td><td>00</td></tr><tr><td>09</td><td>28</td></tr><tr><td>0A-0B</td><td>18</td></tr><tr><td>0C-0D</td><td>14</td></tr><tr><td>0E-0F</td><td>01</td></tr><tr><td rowspan="10">Hold Down</td><td>10</td><td>10</td></tr><tr><td>11</td><td>3A</td></tr><tr><td>12-13</td><td>18</td></tr><tr><td>14-15</td><td>14</td></tr><tr><td>16-17</td><td>01</td></tr><tr><td>18</td><td>10</td></tr><tr><td>19</td><td>3A</td></tr><tr><td>1A-1B</td><td>18</td></tr><tr><td>1C-1D</td><td>14</td></tr><tr><td>1E-1F</td><td>01</td></tr><tr><td rowspan="6">Count Up</td><td>20</td><td>28</td></tr><tr><td>21</td><td>00</td></tr><tr><td>22-23</td><td>18</td></tr><tr><td>24-25</td><td>14</td></tr><tr><td>26-27</td><td>01</td></tr><tr><td>28-2F</td><td>00</td></tr><tr><td rowspan="6">Count Down</td><td>30</td><td>3A</td></tr><tr><td>31</td><td>10</td></tr><tr><td>32-33</td><td>18</td></tr><tr><td>34-35</td><td>14</td></tr><tr><td>36-37</td><td>01</td></tr><tr><td>38-3F</td><td>00</td></tr></tbody></table>

Execution Unit
--------------

![EU](https://user-images.githubusercontent.com/33594498/67393076-56bd4200-f5aa-11e9-817c-b4be49f71ab5.png)

The execution unit's "command" input originates from
the command unit. The "alarm\_length" signal is a directly connected to
the switches. The outputs are the alarm signal, the value of the minutes
and seconds and the terminal count ("tc") signal, which is connected to
the command unit.

#### The full schematic for the execution unit:

![EU full](https://user-images.githubusercontent.com/33594498/67393274-bc113300-f5aa-11e9-98e9-2646ff51f4a7.jpg)

The bits of the command bus are directly connected to the circuit. Every
component returns to their initial state if the external "reset" signal
or the "command (0)" (=reset) signal is '1'.

### Minute-Second Counter (MSCounter)

This component contains one modulo-6 counter and three modulo-10
counters. They represent two digits for the minutes and two digits for
the seconds. These counters are bidirectional. The terminal count port
of a counter is connected the clock enable port of the next one. The
"tc" signals are asynchronous, enabled when the counter's "ce" port is
activated. This way an unexpected change in direction will be handled
correctly, and they can be directly connected to the next counter's "ce"
port.

The external "ce" input enables these components. The least significant
digit of the minutes is activated also by the "command (2)" (= increment
m) signal. The least significant digit of the seconds is enabled by the
"command (3)" (= increment s) signal. The "command (1)" (= direction)
signal is directly connected to every counter. The outputs are the
current counting value: four BCD numbers.

![MS counter](https://user-images.githubusercontent.com/33594498/67393475-1d390680-f5ab-11e9-9bed-8fe5696b5983.png)

### Outputs

The outputs of the MSCounter are converted using BCD-seven-segment
decoders. These will be forwarded to the seven-segment displays.

The "tc" signal is activated when the counter reaches 00:00. For
synchronization purposes, it is delay by a D flip-flop. Therefore, the
flip-flop's input is activated when the 00:01 time is reached while
counting down, or 99:59 is reached while counting up. It is implemented
using two comparators and a MUX 2:1.

The SignalExtender component outputs '1' for a period equal with its
"length" input signal. It is triggered by the "input\_signal", which is
the signal that is needed to be extended. In this case, the extended
signal will be the alarm, and the component is triggered when the timer
has reached 00:01 and the direction is still down ("command (1)" = 1).

Top Module
----------

![Top](https://user-images.githubusercontent.com/33594498/67393523-3a6dd500-f5ab-11e9-8060-9b81870011b9.png)

To implement the main "Timer" component on an FPGA, there are additional
issues that need to be resolved. The incoming signals from the buttons
(M, S, START/STOP) are debounced because these buttons can't create a
perfect square signal.

The four seven-segment displays can only be refreshed one after another,
in a period between 10 and 16 ms. Therefore, the "DisplayController"
component is needed, which at the rising edge activates the next anode
and selects the corresponding cathodes, that are the converted output of
the "Timer" component. The "dp" output is always '1', so the decimal
point on the displays are turned off. These active-low outputs are
directly connected to the pins of the seven segment displays. It is
implemented using a ROM, a MUX 4:1 and two registers.

![DisplayController](https://user-images.githubusercontent.com/33594498/67393564-51acc280-f5ab-11e9-9bc9-42cd42098c1e.png)

Two frequency dividers are used. The "Timer" component has a 1Hz clock
input, and the "DisplayController" has a clock with a period of 3ms (4
\* 3 = 12ms, which is in the interval of 10-16ms). The frequency divider
is implemented using a counter that toggles a T flip-flop when the max
count is reached. The formula of the frequency divider is N =
f<sub>in</sub>/f<sub>out</sub> = f<sub>in</sub>\*T<sub>out</sub> (f = frequency, T = period). In this case
the max count is N/2 because the T flip-flop must be toggled two times
after N clock pulses of f<sub>in</sub>. f<sub>in</sub> is 100MHz. For the "Timer", f<sub>out</sub>
= 1Hz and the max count is 50\_000\_000. For the "DisplayController",
T<sub>out</sub> = 3ms and the max count is 150\_000.

![frequency divider](https://user-images.githubusercontent.com/33594498/67393623-6db06400-f5ab-11e9-9363-ef2a5bfca1f9.png)

Justification of the chosen solution
====================================

The command unit is implemented using a ROM and a register for the next
state. This method was chosen because this way only the memory map is
needed to be determined.

The counters of the MSCounter have asynchronous "tc" output signals.
This way, if the direction is changed between two clock pulses, this
signal will also change its value before the next clock.

Instructions for use and maintenance
====================================

Instructions for use
--------------------

1.  The FPGA is must be connected to a 5V power supply: either through
    the micro-USB port or through the external power supply pins.

2.  The bitstream must be loaded to the FPGA.

3.  The circuit must be initialized by turning on and off the RESET
    switch.

4.  **Counting up**: Press the START/STOP button.

5.  **Counting down**: Select the time with the M and S buttons, then
    press the START/STOP button

6.  **Setting the length of the alarm, which is signaled when the
    countdown reaches 0:** Enter the chosen binary value by turning on
    or off any of the four ALARM\_LENGTH switches.

7.  **Pause/Resume Counting:** Press the START/STOP button to pause,
    then press again to resume the counting to the same direction.

8.  **Reset the timer:** Press M and S at the same time.

Maintenance
-----------

The whole circuit can be reset by turning on, then off the RESET switch.
The device should work as intended as long as the power source and the
temperature are adequate, and no physical or chemical damage is taken.

Further development
===================

If the M and S buttons are pressed at the same time, the circuit will be
reset immediately. But in other cases, if any of the three buttons are
pressed, they will be ignored until the next clock pulse, which has a
period of one second. Therefore, if the user doesn't press the buttons
long enough, his input won't affect the device. To solve this issue, we
could insert additional D flip-flops between the debouncers and the
"Timer" component, that have the function: *Q<sup>+</sup> = (not clock\_1s and Q)
or button*. This way if a button input is detected, it will be saved
until the next clock pulse of the 1Hz clock.

Another improvement could be to reduce the time required to set the
starting value of the countdown. Now the minutes (pressing M) or the
seconds (pressing S) are incremented with 1 over a second. If this
period is reduced, it will increase the user experience.
