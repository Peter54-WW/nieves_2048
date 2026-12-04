Nieves 2048 - juego de fusión de sabores con TDD

Juego de fusión en una cuadrícula de 4x4 donde cada valor es un sabor de nieve de Dolores Hidalgo: 2 Vainilla, 4 Fresa, 8 Chocolate… 128 Mole… y la ficha final 2048 "Independencia". Construido con TDD siguiendo el Manual paso a paso con TDD - Nieves 2048: compactar, fusionar sin fusionar tres veces, mover en 4 direcciones, fichas nuevas con Random inyectado, victoria y derrota. Las fichas tienen degradados de color y el aviso de fin de partida aparece con animación.


APK

Lista para instalar: apk/Nieves2048.apk (15.1 MB)

Salida de Flutter: build/app/outputs/flutter-apk/app-release.apk

Para compilarla:

flutter build apk --release --target-platform android-arm64

El APK es para teléfonos arm64 (prácticamente todos los Android de los últimos años). Para instalar: copia el .apk al teléfono, ábrelo y acepta instalar apps de origen desconocido.


Estructura

lib/logica/: motor_2048 (una fila), grid (4x4), motor_juego (partida), direccion, estado_juego.

lib/presentation/: juego_screen.dart (gestos de deslizar, fichas con degradado y nombres de los sabores).

lib/main.dart: el arranque de la app.

test/motor_2048_test.dart: compactar, fusionar y mover una fila.

test/grid_test.dart: 4 direcciones, ficha nueva, fin del juego y victoria.

test/motor_juego_test.dart: partida, puntaje y ganado.


Evidencia del ciclo TDD

1. Rojo: las pruebas se escriben primero y fallan.

Las pruebas de test/ se escribieron antes que el código. Al correr flutter test con lib/ todavía vacía, nada compila.

2. Verde: las 20 pruebas pasan.

Las 20 pruebas del proyecto pasan tras completar el ciclo de desarrollo (ver la sección Pruebas de escritorio).

3. Refactor: lo que queda por limpiar.

flutter analyze no marca errores, solo 5 avisos de estilo en la pantalla copiada del manual: concatenación de textos con + en lugar de interpolación, withOpacity (obsoleto, se cambia por withValues) y el import de package:flutter/material.dart, que en esta versión de Flutter se recomienda cambiar por package:material_ui/material_ui.dart.

4. Compilación del APK.

El APK de liberación se compila en modo release para android-arm64.


Qué cubren las pruebas

Una fila: compactar huecos, fusionar pares, no fusionar 3 iguales dos veces, mover y compactar, seMovio en falso si la fila ya está en su posición final.

Cuadrícula: izquierda, derecha, arriba y abajo.

Fichas nuevas: exactamente una, y nada si la cuadrícula está llena (Random inyectado).

Fin: hay movimientos con hueco o con fusión posible; llena y sin fusiones no hay movimientos; llegar al objetivo es ganar.

Partida: mover sin desplazar no agrega ficha, llegar al objetivo cambia el estado a ganado, varios movimientos acumulan puntaje.

Correr las pruebas:

flutter test


Pruebas de escritorio

Se corrieron en Visual Studio Code con el comando flutter test. Cada captura muestra el archivo de prueba abierto y, en la terminal, el nombre de cada prueba y el resultado. En total son 20 pruebas y todas pasan.

1. grid_test.dart (11 pruebas): mover en las 4 direcciones, agregar una ficha nueva, detectar si quedan movimientos y si se ganó.

![](capturas/prueba_01_grid_test.png)

2. motor_2048_test.dart (6 pruebas): compactar, fusionar y mover una fila.

![](capturas/prueba_02_motor_2048_test.png)

3. motor_juego_test.dart (3 pruebas): mover sin desplazamiento no agrega ficha, alcanzar el objetivo gana la partida y el puntaje se acumula.

![](capturas/prueba_03_motor_juego_test.png)

4. Todas las pruebas juntas (flutter test): 20 pruebas, todas pasan.

![](capturas/prueba_04_todas_las_pruebas.png)


Capturas de la app

Tomadas en un teléfono físico con el APK instalado.

Partida nueva

![](capturas/app_01_inicio.png)

Después de varias fusiones

![](capturas/app_02_fusion.png)

Llegando a Mole (128)

![](capturas/app_03_mole.png)

Se acabaron los movimientos

![](capturas/app_04_perdiste.png)

Independencia (2048)

![](capturas/app_05_independencia.png)


Qué probar en la app

Mover: desliza en cualquier dirección. Resultado: las nieves se mueven y aparece una nueva.

Fusión: junta dos fichas iguales. Resultado: se convierten en el siguiente sabor y sube el puntaje.

Sin movimiento: desliza hacia donde nada se mueve. Resultado: no aparece ficha nueva.

Reiniciar: al ganar o perder, toca "Jugar de nuevo" en el aviso. Resultado: partida nueva con 2 fichas.


Cómo correr el proyecto

flutter pub get

flutter test

flutter run
