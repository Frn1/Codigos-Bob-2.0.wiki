# Configuración (```src/config.hpp```)

## Define ```DEBUG```
Hace que te escriba por serial de cada cambio de motor y del valor de los sensores. Por favor comentarlo para la competencia porque puede realentizar un poco el programa.
* El _Baud rate_ del serial esta unas lineas más abajo en el ```constexpr``` de ```DEBUG_BAUD_RATE```

## ```constexpr```s ```MTR_LADO_DIR```
Definen los pines para los motores. Los valores por defecto son estos:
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

## constexpr de ``````