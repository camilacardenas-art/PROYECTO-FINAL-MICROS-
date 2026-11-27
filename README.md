# PROYECTO-FINAL-MICROS-
# Prototipos Electromecánicos con Control Embebido

Este repositorio documenta la arquitectura de hardware, los componentes y los principios de funcionamiento técnico de dos prototipos desarrollados mediante sistemas embebidos: un **Robot Móvil 4WD de Tracción Diferencial** y una **Banda Transportadora Electromecánica Automatizada**.

---

## 1. Robot Móvil Autónomo 4WD (Tracción Diferencial)

Vehículo móvil de 4 ruedas basado en una arquitectura de control embebido, diseñado para ejecutar rutinas de desplazamiento lineal (avance y retroceso) y giros sobre su propio eje mediante la inversión diferencial de sus motores.

### Componentes del Sistema

| Componente | Especificación / Modelo | Función Técnica |
| :--- | :--- | :--- |
| **Microcontrolador** | ESP32 (Placa de desarrollo) | Unidad central de procesamiento (CPU) que ejecuta el firmware, gestionando los estados lógicos (`HIGH`/`LOW`) y las señales PWM. |
| **Driver de Motores** | Puente H Doble L298N | Etapa de potencia que recibe señales de control de bajo voltaje (3.3V) y conmuta la corriente de las baterías hacia los motores, permitiendo invertir su polaridad. |
| **Actuadores Motrices** | 4 Motorreductores DC (Amarillos) | Motores de corriente continua acoplados a cajas de engranajes internas para reducir las RPM y aumentar el torque mecánico en las ruedas. |
| **Alimentación** | 2 Baterías Li-Ion 18650 (en serie) | Fuente de alimentación recargable (~7.4V - 8.4V) que suministra la corriente de alta demanda para los motores y alimenta el regulador lógico. |
| **Estructura y Conexión** | Chasis acrílico 2 niveles + Protoboard | Soporte mecánico rígido e interconexión de buses de datos y potencia mediante cables jumper DuPont. |

### Principio de Funcionamiento

1. **Etapa de Control (Lógica):** El microcontrolador ejecuta un ciclo continuo (`loop`) donde envía señales digitales a los pines `IN1`, `IN2`, `IN3` e `IN4` del puente H para definir el sentido de giro, y señales de Modulación de Ancho de Pulso (**PWM**) a `ENA` y `ENB` para regular la velocidad angular.
2. **Etapa de Potencia (Conmutación):** Dado que los pines GPIO no soportan la corriente demandada por los motores, el driver **L298N** utiliza arreglos de transistores en puente H para aislar la lógica y dirigir la energía de las baterías hacia los actuadores.
3. **Cinemática de Tracción Diferencial (*Skid-Steer*):** El sistema carece de dirección mecánica delantera. Los motores de cada lateral trabajan acoplados en paralelo como canales independientes:
   * **Avance / Retroceso:** Ambos canales giran en el mismo sentido y a igual velocidad.
   * **Giro sobre su propio eje:** Un canal gira hacia adelante mientras el canal opuesto gira en reversa, generando un par de fuerzas que hace rotar el vehículo alrededor de su centro geométrico.

---

## 2. Banda Transportadora Electromecánica Automatizada

Prototipo de transporte lineal continuo diseñado para el desplazamiento y arrastre controlado de piezas, integrando regulación de velocidad e inversión de sentido de marcha.

### Componentes del Sistema

| Componente | Especificación / Modelo | Función Técnica |
| :--- | :--- | :--- |
| **Driver de Motores** | Puente H L298N | Interfaz de potencia encargada de regular el voltaje efectivo y la polaridad suministrada al motor principal. |
| **Módulo de Control** | Placa controladora / Interfaz lógica | Genera las señales de activación digital (`HIGH`/`LOW`) y el ciclo de trabajo PWM para controlar el arranque, parada y velocidad de la cinta. |
| **Actuador Motriz** | Motorreductor DC | Acoplado directamente al eje del rodillo motriz para transformar energía eléctrica en torque mecánico y vencer la inercia de la carga. |
| **Cinta Transportadora** | Banda sin fin con empujadores (*Cleated Belt*) | Cinta flexible con nervaduras transversales rígidas que incrementan el agarre mecánico y evitan el deslizamiento de las piezas transportadas. |
| **Bastidor y Rodillos** | Estructura MDF + 2 Rodillos (Motriz y Tensor) | Chasis rígido que mantiene la alineación y tensión mecánica necesaria entre los extremos de la banda. |

### Principio de Funcionamiento

1. **Control y Regulación de Velocidad:** Mediante modulación **PWM** aplicada al pin de habilitación (`ENA`/`ENB`) del driver L298N, el sistema varía el ciclo de trabajo (*duty cycle*) para ajustar las RPM del motorreductor según los requerimientos de transporte.
2. **Aislamiento de Potencia:** El puente H conmuta la corriente desde la fuente de alimentación externa hacia los bornes del motor, protegiendo al controlador frente a picos de corriente inductiva generados durante el arranque bajo carga.
3. **Transmisión Mecánica por Fricción y Arrastre:** El torque del motor impulsa el rodillo motriz; gracias a la tensión ejercida con el rodillo opuesto, la fricción interna convierte el movimiento rotacional del eje en un **desplazamiento lineal continuo**. Los relieves transversales de la cinta actúan como topes mecánicos que transfieren dicho movimiento a las piezas depositadas sobre ella.
