La regulación automática es el corazón de la instrumentación industrial moderna. Su objetivo es mantener una variable de proceso (como temperatura, presión o nivel) dentro de unos límites deseados, sin intervención humana continua.
Un sistema de control automático mide la variable, la compara con un valor de referencia (setpoint) y actúa sobre el proceso para corregir cualquier desviación. un ejemplo puede ser un horno industrial que mantiene 300 °C usando un termopar, un controlador y una válvula que regula el gas.

**Características del proceso:**
Cada proceso tiene una dinámica distinta. Algunos responden rápido (como un motor), otros lentamente (como un horno).

<img width="455" height="281" alt="image" src="https://github.com/user-attachments/assets/eb2fae14-cc4e-41a4-b9e2-e743bc1da7cf" />

Se analizan conceptos como:

- Constante de tiempo: rapidez de respuesta.

- Ganancia del proceso: sensibilidad de salida frente a cambios de entrada.

- Retardo o “dead time”: tiempo que tarda el sistema en reaccionar.

Comprender estas características es clave para seleccionar y ajustar correctamente el tipo de control.

**Tipos de control:**
Los distintos modos de control determinan cómo el sistema corrige los errores: Estas acciones definen cómo el controlador calcula la señal de salida al elemento final en función del error (e = SP - VC). VC (Variable Controlada) y SP (Valor de Consigna o Set-Point).


Control Todo-Nada (On-Off): El controlador solo tiene dos estados de salida (ej. 0% o 100%, abierto o cerrado).

<img width="800" height="380" alt="image" src="https://github.com/user-attachments/assets/c4352359-2f74-4ece-a85d-a955e30d6ee2" />


Es una estrategia de control simple y económica adecuada para procesos con grandes inercias o lentos (donde la Variable Controlada, VC, tarda en responder), o en aplicaciones donde es tolerable una pequeña variación de la VC. Un ejemplo clásico es el termostato doméstico. Sin embargo, su principal desventaja es que produce una oscilación continua y constante de la VC alrededor del Valor de Consigna (Set-Point, SP), ya que el Elemento Final de Control (por ejemplo, una válvula o resistencia) solo opera en sus posiciones extremas (totalmente abierto o totalmente cerrado).

Control Proporcional (P):
La señal de salida del controlador es proporcional al error actual (Salida K_c X e). K_c es la Ganancia del Controlador.

<img width="627" height="231" alt="image" src="https://github.com/user-attachments/assets/e409f7a6-2872-4949-a245-aa3d69d06546" />


La principal ventaja es que corrige el error de manera rápida y con una respuesta amortiguada, pero su desventaja es que siempre deja un error en régimen permanente (offset), a menos que se utilice una ganancia infinita, lo cual provocaría inestabilidad en el sistema.

Control Proporcional + Integral (PI):


- Concepto: Combina la acción proporcional con una acción Integral (I), que actúa en función del error acumulado en el tiempo.

- Ventaja: La acción integral elimina el offset (error de régimen permanente).

- Uso: El más común en la industria para procesos con variaciones lentas.