# Embedded Systems Track


Links:
* [[Herramientas|Tools]]


```mermaid
%%{ init: { 'flowchart': { 'curve': 'linear' } } }%%
graph LR
    LengC(<a href='https://github.com/ClaudiaPrieto/embedded-systems-track/wiki/Lenguaje-C-para-Sistemas-Embebidos'> Lenguaje C </a>)
    IntroSE(<a href='https://github.com/ClaudiaPrieto/embedded-systems-track/wiki/Intro-a-Sistemas-Embebidos'> Intro Sist <br>Embebidos</a>)
    uC1(<a href='https://github.com/ClaudiaPrieto/embedded-systems-track/wiki/Microcontroladores-1'> Micros 1 </a>)
    Proc(<a href='https://github.com/ClaudiaPrieto/embedded-systems-track/wiki/Procesos-de-Desarrollo-de-Software'> Procesos de <br>desarrollo </a>)
    Tools(<a href='https://github.com/ClaudiaPrieto/embedded-systems-track/wiki/Herramientas-de-desarrollo'> Herramientas <br>de desarrollo </a>)
    uC2(<a href='https://github.com/ClaudiaPrieto/embedded-systems-track/wiki/Microcontroladores-2'> Micros 2 </a>)
    Con1(<a href='https://github.com/ClaudiaPrieto/embedded-systems-track/wiki/Conectividad-I'> Conectividad 1 </a>)
    RTOS1(<a href='https://github.com/ClaudiaPrieto/embedded-systems-track/wiki/Intro-Sistemas-Operativos-en-Tiempo-Real-(RTOS)-1'> RTOS 1 </a>)
    Con2(<a href='https://github.com/ClaudiaPrieto/embedded-systems-track/wiki/Conectividad-II'> Conectividad 2 </a>)
    RTOS2(<a href='https://github.com/ClaudiaPrieto/embedded-systems-track/wiki/RTOS2'> RTOS 2 </a>)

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