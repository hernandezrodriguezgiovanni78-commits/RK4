Métodos Numéricos — Actividad:Sistemas de EDOs y RK4 Vectorial (Circuito RLC)

Implementación en Java del método de **Runge-Kutta de 4to orden (RK4) en forma vectorial** para resolver el sistema equivalente de primer orden de un circuito RLC serie en respuesta libre ($L = 1\text{ H}$, $R = 0.4\ \Omega$, $C = 1\text{ F}$, $q(0) = 1.0\text{ C}$, $q'(0) = 0.0\text{ A}$).

## Requisitos

- **Java Development Kit (JDK)** 11 o superior (javac y java disponibles en el PATA).
- Terminal de comandos (Bash, PowerShell o CMD).

Este proyecto implementa en Java el método numérico de Runge-Kutta de cuarto orden (RK4) en forma vectorial para resolver el sistema de ecuaciones diferenciales de primer orden equivalente a un circuito RLC serie en respuesta libre (L = 1 H, R = 0.4 Ω, C = 1 F), con condiciones iniciales q(0) = 1.0 C y q'(0) = 0.0 A. El programa calcula la carga y la corriente en intervalos discretos para distintos tamaños de paso (h = 0.2, 0.1 y 0.05) con el fin de comparar la aproximación numérica frente a la solución analítica exacta.
