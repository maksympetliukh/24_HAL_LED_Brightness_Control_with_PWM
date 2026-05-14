# LED brightness control over PWM

### What this project is
This project created to examine how to control LED brightness using PWM.
This project is developed according to online course [Mastering Microcontroller: Timers, PWM, CAN, Low Power(MCU2)](https://www.udemy.com/course/microcontroller-programming-stm32-timers-pwm-can-bus-protocol/learn)
by Kiran Nayak (FastBit Embedded Brain Academy).

### What actually this program does
- configures TIM2 as GP timer
- configures TIM2's CH1 (PA0) as PWM channel
- configures PA7 into Output Mode (LED)
- TIM2 generates a signal with 1 ms period  
- increase a brightness flag and write flag's value into the CCR1 register until it < 999 (1 ms or 1000 ticks)
- decrease the brightness flag and write its value into CCR1 until it != 0
- previous two steps makes LED glow brighter and then dims

### How PWM signal impacts on LED
PWM controls how long the voltage is applied per cycle (make this line high). The longer it
stays high, the higher voltage the LED recepts and it the brighter it glows.
PWM doesn't change real voltage value it only impacts on voltage aplication time. It's 
just an imitation of analog signal. Voltage always is 3.3V or 0V.


![PulseView 1](media/Pasted%20image.png)
![PulseView 2](media/Pasted%20image%20(2).png)
![PusleView 3](media/Pasted%20image%20(3).png)
![PusleView 4](media/Pasted%20image%20(4).png)
![PusleView 5](media/Pasted%20image%20(5).png)
![PusleView 6](media/Pasted%20image%20(6).png)
![PusleView 7](media/Pasted%20image%20(7).png)
![PusleView 8](media/Pasted%20image%20(8).png)
![PusleView 9](media/Pasted%20image%20(9).png)
![PusleView 10](media/Pasted%20image%20(10).png)

### Used devices
- MCU: **STM32F407VET6**
- CPU: **ARM Cortex-M4**
- Debugger: **WeAct 1.0**
- Logic Analyzer: **Saleae 8-channel clone**

### Used software and documentation
- Programming language: **C**
- Implementation: **HAL**
- IDE: **CLion**
- STM32 Project editor: **STM32CubeMX**
- Reference Manual: **RM0090**
- Logic Analyzer Tool: **PulseView**