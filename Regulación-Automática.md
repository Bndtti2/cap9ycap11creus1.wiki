La regulación automática es el corazón de la instrumentación industrial moderna. Su objetivo es mantener una variable de proceso (como temperatura, presión o nivel) dentro de unos límites deseados, sin intervención humana continua.
Un sistema de control automático mide la variable, la compara con un valor de referencia (setpoint) y actúa sobre el proceso para corregir cualquier desviación. un ejemplo puede ser un horno industrial que mantiene 300 °C usando un termopar, un controlador y una válvula que regula el gas.

**Características del proceso:**
Cada proceso tiene una dinámica distinta. Algunos responden rápido (como un motor), otros lentamente (como un horno).
Se analizan conceptos como:

- Constante de tiempo: rapidez de respuesta.

- Ganancia del proceso: sensibilidad de salida frente a cambios de entrada.

- Retardo o “dead time”: tiempo que tarda el sistema en reaccionar.

Comprender estas características es clave para seleccionar y ajustar correctamente el tipo de control.

**Tipos de control:**
Los distintos modos de control determinan cómo el sistema corrige los errores: Estas acciones definen cómo el controlador calcula la señal de salida al elemento final en función del error (e = SP - VC).

Control Todo-Nada (On-Off):

Concepto: El controlador solo tiene dos estados de salida (ej. 0% o 100%, abierto o cerrado).

Uso: Simple, económico, adecuado para procesos lentos o donde una oscilación de la VC es tolerable (ej. un termostato doméstico).

Desventaja: Produce una oscilación continua de la VC alrededor del SP.

Control Proporcional (P):
Concepto: La señal de salida del controlador es proporcional al error actual (Salida K_c X e). K_c es la Ganancia del Controlador.

Ventaja: Corrige el error de manera rápida y amortiguada.

Desventaja: Siempre deja un Error de Régimen Permanente (Offset), a menos que la ganancia sea infinita, lo cual causa inestabilidad.