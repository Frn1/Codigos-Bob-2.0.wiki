# Notas
Prefiero utilizar L y R (como en los motores), que vienen del Inglés (_**L**eft_ y _**R**ight_), en lugar de I y D (**I**zquierda y **D**erecha) porque me gusta más como se ve. Igualmente si se escribe izquierda o derecha (O izq. o der.) prefiero ponerlo en Español.

# Configuración (```src/config.hpp```)

## Define ```DEBUG```
Hace que te escriba por serial de cada cambio de motor y del valor de los sensores. Recomiendo comentarlo (```//```) para la competencia porque puede realentizar un poco el programa. El _baud rate_ del serial esta unas lineas más abajo en el ```constexpr``` de ```DEBUG_BAUD_RATE```
```cpp
#define DEBUG

// La velocidad en baudios para debug por serial
constexpr auto DEBUG_BAUD_RATE = 115200U;
```

## ```constexpr```s ```MTR_LADO_DIR```
Definen los pines para los motores. Los valores por originales son:
```cpp
constexpr uint8_t MTR_L_ADELANTE = A3;
constexpr uint8_t MTR_L_ATRAS = A0;
constexpr uint8_t MTR_R_ADELANTE = A1;
constexpr uint8_t MTR_R_ATRAS = A2;
```

## ```N_PISO``` y ```PISO_PINS[N_PISO]```
Define la cantidad y los pines de los sensores del piso.
```cpp
// La cantidad de sensores de piso
constexpr uint8_t N_PISO = 2;

// Los pines para los sensores del piso
constexpr uint8_t PISO_PINS[N_PISO] = {A9, A10};
```

## ```N_ULTS``` y ```ULTS_****[N_ULTS]```
```N_ULTS``` es la cantidad de ultrasónicos que hay. ```ULTS_TRIG[N_ULTS]``` son los pines _trigger_ de los ultrasónicos y ```ULTS_ECHO[N_ULTS]``` son los pines _echo_.
El primer valor es el ult. de la izquierda, el segundo el del frente y el tercero el de la derecha.
```cpp
// La cantidad de ultrasonicos
constexpr uint8_t N_ULTS = 3;

// Los pines para los ultrasonidos
//
// El primero es de la izquierda, el segundo el del frente y
// el tercero el de la derecha

// Los pines TRIG del los ultrasonidos
constexpr uint8_t ULTS_TRIG[N_ULTS] = {3, 3, 3};

// Los pines ECHO del los ultrasonidos
constexpr uint8_t ULTS_ECHO[N_ULTS] = {4, 5, 6};
```

## constexpr de ```MAX_DIST```
Define en un ```constexpr``` la distancia máxima de los ultrasonidos en centímetros. Se recomienda poner un U para marcarlo como ```unsigned``` (sin signo).
```cpp
constexpr auto MAX_DIST = 70U;
```

## constexpr de ```PING_INTERVALO```
Define la cantidad de ms que deben pasar para leer los ultrasónicos de nuevo. Tiene que haber por lo menos 30 ms entre lecturas o pueden no funcionar correctamente. Como se permiten expresiones constantes, recomiendo leerlo 25 o 20 veces por segundo con la formula 
$$\frac{1000\text{ ms}}{\text{veces por segundo}}$$
```cpp
constexpr auto PING_INTERVALO = 1000U/25U;
```

# Estrategias (```src/estrategias/*/strat.cpp``` y ```src/estrategias/*/strat.hpp```)
