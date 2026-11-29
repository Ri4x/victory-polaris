# victory-polaris

Adaptación experimental de **VIctory para hardware AMD sin mesh shaders**,
centrada en una **Radeon RX 580 de 8 GB**.

Este repositorio no es una versión oficial ni pretende ser todavía una
experiencia estable o plenamente jugable. Es la continuación de las pruebas
realizadas con la rama `simo-rx580`, con diagnóstico, ajustes y resultados
específicos de nuestro equipo.

> **Importante:** no se incluyen archivos del juego. Se necesita una copia
> legal propia y sus archivos originales.

## Del enfoque anterior al enfoque actual

### Enfoque anterior

La primera etapa consistía en intentar ejecutar el runtime de VIctory con una
RX 580 reduciendo memoria, resolución, texturas y número de operaciones. Las
pruebas se centraban en averiguar por qué el driver reiniciaba la GPU.

Ese enfoque permitió arrancar el juego, pero produjo:

- modelos y objetos que desaparecían;
- congelaciones de varios segundos;
- texturas incompletas;
- errores D3D12 de descriptores `UAV/SRV`;
- `DXGI_ERROR_DEVICE_HUNG` y `GPU device removed`.

Reducir la calidad por sí solo no solucionaba el problema, porque el cuello de
botella no era únicamente la VRAM: también intervenían la emulación de mesh
shaders, la sincronización CPU/GPU y operaciones que no aportan nada en una
GPU sin ray tracing.

### Enfoque actual

Ahora usamos un perfil específico para RX 580 que intenta mantener el juego
ejecutable en lugar de perseguir una calidad gráfica normal:

- emulación de mesh shaders con un slot de salida mayor;
- prioridad de hilos ajustada para evitar que el título bloquee los hilos que
  presentan los frames;
- omisión selectiva de shaders y pases de ray tracing no utilizables;
- listas de omisión editables mientras el juego está funcionando;
- menú en vivo para cambiar pases, texturas, iluminación, audio y otros
  ajustes;
- límites de memoria y watchdog para evitar congelar Windows;
- parches de calidad y de sincronización específicos del runtime;
- workaround experimental para la escena de prisión.

El objetivo actual es conseguir **exploración y continuidad de partida**, no
una tasa de frames alta.

## Resultado confirmado

Hardware probado:

- GPU: AMD Radeon RX 580 2048SP, 8 GB dedicados;
- CPU: Intel Xeon E5-2630 v4;
- RAM: 32 GB;
- sistema: Windows;
- resolución probada: 1280x720.

Con el workaround de prisión activo se pudo jugar hasta llegar a la casa de
Jason. Rendimiento observado:

- máximo aproximado: **15 FPS**;
- caminando o corriendo: alrededor de **8 FPS**;
- conduciendo: alrededor de **3 FPS**;
- mínimo observado: aproximadamente **1 FPS**.

La estabilidad mejoró durante esa sesión, pero la GPU todavía puede colgarse.
Hay que guardar el trabajo antes de probar y conservar `run.log` si aparece un
crash.

El uso de memoria suele estar entre **20 y 23 GB de RAM**. No se recomienda
usar este perfil con solo 16 GB.

## Instalación y ejecución

Requisitos:

- Windows 10/11 x64;
- Rust y herramientas MSVC;
- .NET 8 SDK para compilar el menú;
- `D3D12Core.dll` de DirectX 12 Agility SDK junto a `victory.exe`;
- copia legal del juego.

Compilar el runtime:

```powershell
cargo build --release
```

Compilar el menú:

```powershell
dotnet build .\rx580\modmenu -c Release
```

Ejecutar con el perfil RX 580:

```powershell
.\rx580\run_rx580.ps1 -GameDir D:\ruta\al\juego
```

El script no debe ejecutarse como administrador. El menú se muestra u oculta
con **Numpad 0** cuando la ventana del juego tiene el foco. Controles:

- `8/2`: mover;
- `4/6`: cambiar valor;
- `5`: seleccionar;
- `7/9`: cambiar de página.

El archivo `rx580/skip/skip_killfx.txt` contiene los shaders omitidos para el
efecto de muerte y el workaround experimental de prisión. Las preferencias
activas del menú se guardan en:

```text
%LOCALAPPDATA%\victory-rx580
```

## Qué contiene esta copia

- Runtime Rust de VIctory/SimLauncher;
- perfil y script de ejecución para RX 580;
- menú de modificaciones en vivo basado en .NET 8;
- listas de shaders para `VICTORY_SKIP_FILE`;
- parches de calidad y sincronización;
- instrumentación local de diagnóstico D3D12;
- `PROGRESS.md` con las pruebas realizadas y sus resultados.

Los binarios de `target/` y del menú no se versionan; están excluidos por
`.gitignore`.

## Procedencia y créditos

Este proyecto reúne trabajo de varias fuentes. Se indican explícitamente para
no presentar estas modificaciones como trabajo original completo:

1. **VIctory**, runtime original para Xbox Series:
   [Marvisak/VIctory](https://github.com/Marvisak/VIctory).

2. **Simo / Nharzallah**, fork de SimLauncher sobre el que se construye la
   rama RX 580:
   [bymsec/victory-rx580](https://github.com/bymsec/victory-rx580/tree/simo-rx580).

3. **bymsec**, cambios RX 580, listas de omisión, menú, launcher Old Wolf y
   release `v0.2.0`:
   [Old Wolf v0.2.0](https://github.com/bymsec/victory-rx580/releases/tag/v0.2.0).

4. **ToLIManl/VIctory-Hydra**, ideas de parches de calidad y muchas
   direcciones usadas en `engine.rs`:
   [ToLIManl/VIctory-Hydra](https://github.com/ToLIManl/VIctory-Hydra).

5. Listas de shaders y referencias de otros forks:
   - [Dathinel/victory-4gb](https://github.com/Dathinel/victory-4gb);
   - trabajo de `trustno1-coder`, incorporado mediante
     [vix0e0e/VIctory-LITE](https://github.com/vix0e0e/VIctory-LITE).

6. Algunas exportaciones del Agility SDK y técnicas de parches en memoria
   proceden de ideas de
   [LilBigJP/ztrx-ps5-save-import](https://github.com/LilBigJP/ztrx-ps5-save-import).

7. **victory-polaris / Ri4x** añade la integración de esta configuración,
   los diagnósticos de descriptor y draw, el registro de pruebas en
   `PROGRESS.md` y los ajustes validados en una RX 580 2048SP.

Las partes derivadas conservan sus créditos y avisos correspondientes. Este
proyecto usa licencia **GNU GPL-3.0-or-later**; consulta `LICENSE` para los
detalles legales.

## Estado y limitaciones

- Solo se ha validado en una RX 580 de 8 GB.
- No se garantiza compatibilidad con otras GPU.
- El driver puede reiniciarse o la GPU puede quedarse colgada.
- Puede haber texturas borrosas, objetos ausentes y tirones al cargar zonas.
- El rendimiento está limitado principalmente por la CPU y la emulación.
- El juego no está incluido.

Los informes de crashes deben incluir el `run.log`, la escena, la configuración
activa, el hardware y el driver utilizado.

## Código fuente y pruebas

```powershell
cargo test -p victory-loader --lib resolution
cargo test -p victory-gpu --lib igpu_fg::tests
cargo test -p victory-gpu --lib panel::tests
cargo test -p victory-hle --lib lifecycle
```
