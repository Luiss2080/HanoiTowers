<div align="center">
  <img src="docs/assets/logo.svg" width="96" alt="Logo de HanoiTowers" />
  <h1>HanoiTowers</h1>
  <p><b>Juego de escritorio de las Torres de Hanoi en Java + JavaFX, con arrastrar y soltar y solución automática recursiva.</b></p>

  <img src="https://img.shields.io/badge/estado-funcional%20(proyecto%20acad%C3%A9mico)-4f46e5?style=for-the-badge" alt="Estado" />
  <img src="https://img.shields.io/badge/Java-21-ed8b00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 21" />
  <img src="https://img.shields.io/badge/JavaFX-23.0.1-0ea5e9?style=for-the-badge" alt="JavaFX 23.0.1" />
  <img src="https://img.shields.io/badge/build-Ant%20%2F%20NetBeans-a80030?style=for-the-badge" alt="Ant / NetBeans" />
  <img src="https://img.shields.io/badge/tests-ninguno-6b7280?style=for-the-badge" alt="Sin tests" />

  <p>
    <a href="#-inicio-rápido">Inicio rápido</a> ·
    <a href="#-características">Características</a> ·
    <a href="#️-arquitectura">Arquitectura</a> ·
    <a href="#-pruebas">Pruebas</a> ·
    <a href="#-lo-que-todavía-no-existe">Limitaciones</a> ·
    <a href="#-contribuir">Contribuir</a>
  </p>
</div>

HanoiTowers es un simulador jugable del rompecabezas de las Torres de Hanoi hecho con Java y JavaFX (proyecto de
NetBeans/Ant): el usuario mueve los discos con el ratón o pide que la máquina los resuelva paso a paso con un
algoritmo recursivo. Es un proyecto académico de escritorio: **no** es una aplicación web ni tiene puntuaciones
guardadas, red ni pruebas automatizadas.

## 🎬 Vista rápida

Capturas reales de la aplicación en ejecución, tomadas en una pantalla virtual de Linux (Xvfb). El marco de la ventana y las fuentes pueden variar en Windows o macOS. Se usó JDK 21 con el paquete `openjfx` de Ubuntu (JavaFX 11).

<table>
  <tr>
    <td align="center" valign="top"><img src="docs/screenshots/partida-seis-discos.png" width="400" alt="Tres torres con seis discos de colores en la torre inicial, contador en 0 y cronómetro" /><br /><sub>Partida nueva con 6 discos</sub></td>
    <td align="center" valign="top"><img src="docs/screenshots/elegir-discos.png" width="400" alt="Diálogo Numero de Discos con el valor 6" /><br /><sub>Elección del número de discos (1 a 10)</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top"><img src="docs/screenshots/arrastrar-disco.png" width="400" alt="Disco amarillo en el aire mientras se arrastra entre dos torres" /><br /><sub>Arrastrando un disco con el ratón</sub></td>
    <td align="center" valign="top"><img src="docs/screenshots/movimiento-incorrecto.png" width="400" alt="Aviso Movimiento Incorrecto" /><br /><sub>Aviso al soltar un disco sobre otro menor</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top"><img src="docs/screenshots/solucion-optima.png" width="400" alt="Tres discos en la torre destino y el aviso Perfectooo, 7 movimientos" /><br /><sub>Victoria con la solución óptima (7 movimientos)</sub></td>
    <td align="center" valign="top"><img src="docs/screenshots/solucion-automatica.png" width="400" alt="Solución automática en marcha con seis discos y la ventana Pasos de la Solución" /><br /><sub>Solución automática con la lista de pasos</sub></td>
  </tr>
</table>

Flujo real de uso, comprobado en la ventana (imágenes en [Capturas](#-vista-rápida)). El repositorio trae los JAR de JavaFX
sin las bibliotecas nativas, así que para abrirla hace falta un JavaFX instalado aparte:

```text
Menú "Nueva Partida" (Ctrl+N)  -->  elegir número de discos (1 a 10)
        |
        v
Arrastrar el disco superior de una torre a otra  --> si el disco es mayor que el de destino: "Movimiento Incorrecto"
        |
        v
Contador de movimientos + cronómetro mm:ss visibles en el lienzo
        |
        v
Los n discos en la 3.ª torre --> "Perfectooo!!!!" si moves = 2^n - 1, si no "Bien Hecho!!!!"
        |
        +--> Botón "Solución Automática": anima los 2^n - 1 movimientos (0,5 s cada uno) y abre la lista de pasos
```

## ✨ Características

| Característica | Detalle |
| --- | --- |
| Juego con ratón | Arrastrar y soltar el disco superior entre 3 torres; los movimientos inválidos se rechazan con un aviso |
| Niveles | Diálogo para elegir de 1 a 10 discos (por defecto 3) |
| Marcadores | Contador de movimientos y cronómetro en el lienzo |
| Fin de partida | Aviso al completar; distingue la solución óptima (2^n − 1 movimientos) |
| Solución automática | Calculada con recursividad (`solucion_Automatica`), animada con `Timeline` y con ventana de texto "Pasos de la Solución" |
| Menú y atajos | Nueva partida `Ctrl+N`, reiniciar `Ctrl+R`, salir |
| Multimedia | Música de fondo en bucle (`Sonido_Fondo.wav`, `javax.sound.sampled`) y dos imágenes (logos UPDS) |
| Demo en consola | `Algoritmo.Algoritmo` imprime la solución recursiva para 3 discos por la salida estándar |

## 🏗️ Arquitectura

```mermaid
classDiagram
    class TorresHannoi {
        +start(Stage)
        +main(String[])
    }
    class Controles {
        -Torre[] pegs
        -int numberOfDisks
        -int moves
        +newGame()
        +resetGame()
        +mostrarSolucionAutomatica()
    }
    class Torre {
        -Stack~Discos~ disks
        +addDisk(Discos)
        +removeDisk()
        +peekDisk()
    }
    class Discos
    class solucion_Automatica {
        +resolverTorres(int)
        +calcularMovimientosMinimos(int)
    }
    class material {
        +detenerMusica()
    }
    class Algoritmo {
        +solveTowers1(int,int,int,int)
    }
    TorresHannoi --> Controles : crea con el Canvas
    TorresHannoi --> material : imágenes y sonido
    Controles "1" --> "3" Torre
    Torre "1" --> "*" Discos
    Controles --> solucion_Automatica
```

<details>
<summary>Estructura de carpetas</summary>

```text
src/
  torreshanoi/   # TorresHannoi (Application), Controles (lógica + dibujo en Canvas), Torre, Discos,
                 # solucion_Automatica, material (recursos)
  Algoritmo/     # Algoritmo.java: versión de consola
  imagenes/      # LOGO_FX.png, UPDS.png, UPDS_FX.png
  sonidos/       # Sonido_Fondo.wav
nbproject/, build.xml, manifest.mf   # proyecto NetBeans/Ant
build/, dist/    # artefactos compilados versionados (TorresHanoi.jar, JAR de JavaFX)
```

</details>

## 🚀 Inicio rápido

| Requisito | Detalle |
| --- | --- |
| JDK | 21 (`javac.source/target=21` en `nbproject/project.properties`); en esta revisión compiló con JDK 25 |
| JavaFX SDK | 23.0.1 (con las bibliotecas nativas), descargable desde openjfx.io |
| Sistema | Rutas relativas a `src/`: ejecutar **desde la raíz del repositorio** |

```bash
# Compilar (ajusta JAVAFX_LIB a la carpeta lib del SDK de JavaFX)
javac --module-path "$JAVAFX_LIB" --add-modules javafx.controls,javafx.fxml \
      -d out $(find src -name "*.java")

# Ejecutar el juego (clase de la GUI)
java --module-path "$JAVAFX_LIB" --add-modules javafx.controls,javafx.fxml \
     -cp out torreshanoi.TorresHannoi

# Solo la demo de consola
java -cp out Algoritmo.Algoritmo
```

También puedes abrir la carpeta como proyecto en **Apache NetBeans** con una biblioteca `JAVAFX` apuntando a tu SDK (F6 ejecuta el juego).

> Se verificaron la compilación, la demo de consola y el arranque de la ventana (JDK 21 y JavaFX 11 de Ubuntu, paquete `openjfx`). No se probó con el SDK 23.0.1.

<details>
<summary>Configuración del proyecto NetBeans</summary>

- `main.class` apunta a `torreshanoi.Launcher`, que delega en la aplicación gráfica `torreshanoi.TorresHannoi` (la demo de consola sigue siendo `Algoritmo.Algoritmo`). El `Main-Class` de `dist/TorresHanoi.jar` es el mismo.
- `run.jvmargs` usa `${libs.JAVAFX.classpath}` (la biblioteca JAVAFX de tu NetBeans) en lugar de una ruta absoluta del autor.
- `dist/lib/` incluye JAR de JavaFX 23.0.1, pero sin bibliotecas nativas: no bastan por sí solos para abrir la GUI.

</details>

## 🧪 Pruebas

No hay pruebas automatizadas (ni carpeta `test/`). `Solución Automática` reinicia el tablero (movimientos y cronómetro) antes de reproducir la solución; la reproducción se comprobó en la ventana, completa con 3 discos y en parte con 6. Verificación manual: jugar una partida con distintos números de
discos y contrastar el contador con 2^n − 1.

## 🔒 Seguridad

- Juego de escritorio sin cuentas, sin base de datos y sin conexión a internet.
- El repositorio incluye el ejecutable `dist/TorresHanoi.jar`, compilado desde este mismo código. Si prefieres no usarlo, compílalo tú con los pasos de [Inicio rápido](#-inicio-rápido).

## 🚧 Lo que todavía no existe

- Pruebas unitarias, CI y LICENSE.
- El aviso final "Solución Completada" de la solución automática no llega a mostrarse: al terminar la animación, JavaFX lanza `IllegalStateException: showAndWait is not allowed during animation or layout processing` (comprobado con JavaFX 11). Los movimientos sí se completan.
- Ranking o guardado de partidas: no existe.
- El JAR de `dist/` ahora arranca el juego (`Launcher`), pero sigue sin poder abrir la ventana por sí solo: `dist/lib` no incluye las bibliotecas nativas de JavaFX (usa `java --module-path <SDK>/lib --add-modules javafx.controls,javafx.fxml -jar dist/TorresHanoi.jar`). El repo versiona `build/` y `dist/` (≈ 14 MB de binarios).
- Rutas de imágenes y sonido relativas al directorio de trabajo (`src/...`); se leen del disco (`File`), no del classpath del JAR.
- Nombres de clase fuera de la convención Java (`material`, `solucion_Automatica`) y la clase se llama `TorresHannoi`.
- `nbproject/private/` (rutas locales del autor) está versionado.

## 🤝 Contribuir

¡Las contribuciones son bienvenidas! Para errores o ideas, abre un [issue](../../issues/new). Para cambios de código, haz un fork, crea una rama y envía un pull request explicando qué cambia y cómo lo probaste.

## 📄 Licencia

Sin licencia definida: todos los derechos reservados por defecto.

<div align="center">
  <sub>Hecho por Luiss2080 · HanoiTowers</sub>
</div>
