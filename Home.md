# Embedded Systems Track


Links:
* [[Herramientas|Tools]]


```mermaid
%%{ init: { 'flowchart': { 'curve': 'linear' } } }%%
graph LR
    LengC(<a href='./Lenguaje-C-para-Sistemas-Embebidos'>Lenguaje C</a>)
    IntroSE(Intro Sist <br>Embebidos)
    uC1(Micros 1)
    Proc(Procesos de <br>desarrollo)
    Tools(Herramientas <br>de desarrollo)
    uC2(Micros 2)
    Con1(Conectividad 1)
    RTOS1(RTOS 1)
    Con2(Conectividad 2)
    RTOS2(RTOS 2)

    LengC -->uC1
    LengC -->Proc
    IntroSE -->uC1
    IntroSE -->Proc
    uC1 -->uC2
    uC2 -->Con1
    Proc -->Tools
    Tools -->Con1
    Con1 -->RTOS1
    RTOS1 -->Con2
    RTOS1 -->RTOS2
```