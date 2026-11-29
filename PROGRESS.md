# VIctory RX580 — progreso local

Última actualización: **2026-11-29**

## Objetivo

Ejecutar la copia local del juego en una AMD RX 580 sin mesh shaders usando la
rama `simo-rx580`:

```text
https://github.com/bymsec/victory-rx580/tree/simo-rx580
```

## Hardware y sistema confirmados

- GPU: **AMD Radeon RX 580 2048SP**
- VRAM: **8 GB dedicada**, confirmado en el Administrador de tareas de Windows.
- VRAM utilizable que muestra el overlay: aproximadamente 7,2 GB.
- RAM: **32 GB**
- CPU: Intel Xeon E5-2630 v4
- Driver AMD: `31.0.21921.1000`
- Sistema: Windows
- Resolución probada: `1280x720`
- No actualizar el driver por decisión del usuario: es el último driver estable
  antes de los controladores heredados.

La detección WMI de Windows llegó a mostrar 4 GB, pero el Administrador de
tareas confirma 8 GB dedicados. No volver a tratar esta tarjeta como una RX
580 de 4 GB.

## Rutas importantes

### Juego

```text
D:\Juegos\GTA 6\GTA 6
D:\Juegos\GTA 6\GTA 6\game_scarlett_master.exe
D:\Juegos\GTA 6\GTA 6\D3D12\D3D12Core.dll
```

### Proyecto

```text
D:\Juegos\GTA 6\victory-rx580
```

### Ejecutables

Launcher release:

```text
D:\Juegos\GTA 6\victory-rx580\target\release\victory.exe
```

Launcher de diagnóstico:

```text
D:\Juegos\GTA 6\victory-rx580\target\diag\victory.exe
```

Menú:

```text
D:\Juegos\GTA 6\victory-rx580\rx580\modmenu\bin\Release\net8.0-windows\modmenu.exe
```

Runtime D3D12 usado por el launcher:

```text
D:\Juegos\GTA 6\victory-rx580\target\release\D3D12\D3D12Core.dll
D:\Juegos\GTA 6\victory-rx580\target\release\D3D12\d3d12SDKLayers.dll
```

Estos DLL provienen de:

```text
D:\Juegos\GTA 6\OldWolf-rx580\victory\D3D12
```

La copia original del runtime del juego se conserva como:

```text
D:\Juegos\GTA 6\victory-rx580\target\release\D3D12\D3D12Core.game.dll
```

### Scripts y registros

Launcher personalizado:

```text
D:\Juegos\GTA 6\run-victory-rx580.ps1
```

Script de configuración:

```text
D:\Juegos\GTA 6\victory-rx580\rx580\run_rx580.ps1
```

Registro normal:

```text
D:\Juegos\GTA 6\victory-rx580-run.log
D:\Juegos\GTA 6\victory-rx580-error.log
```

Registro de diagnóstico:

```text
D:\Juegos\GTA 6\victory-rx580-diag.log
D:\Juegos\GTA 6\victory-rx580-diag-error.log
```

Estado persistente del menú:

```text
C:\Users\Riax\AppData\Local\victory-rx580
```

## Dependencias instaladas

- Git: instalado.
- Rust/Cargo: instalados; el proyecto usa `rust-toolchain.toml` con Rust
  `1.98.1`.
- Visual C++/MSVC: disponible; `cargo build` terminó correctamente.
- .NET SDK 8.0.428:

```text
C:\Users\Riax\.dotnet
```

También quedó instalado mediante `winget`.

## Compilaciones realizadas

Launcher normal:

```powershell
cd "D:\Juegos\GTA 6\victory-rx580"
cargo build --release
```

Menú:

```powershell
dotnet build .\rx580\modmenu -c Release
```

Diagnóstico:

```powershell
cargo build --profile diag -p victory --features diagnostics
```

Todas terminaron correctamente. El build de diagnóstico se encuentra en
`target\diag`; no reemplaza `target\release`.

## Cómo se ejecuta actualmente

Launcher normal con menú:

```powershell
powershell -ExecutionPolicy Bypass -File "D:\Juegos\GTA 6\run-victory-rx580.ps1"
```

El menú se muestra/oculta con **Insert** o **Numpad 0**, con la ventana del
juego enfocada. Navegación: `8/2`, `4/6`, `5`, `7/9`.

Prueba sin menú:

```powershell
powershell -ExecutionPolicy Bypass -File `
  "D:\Juegos\GTA 6\victory-rx580\rx580\run_rx580.ps1" `
  -GameDir "D:\Juegos\GTA 6\GTA 6" `
  -Exe "D:\Juegos\GTA 6\victory-rx580\target\release\victory.exe" `
  -Output 1280x720 -NoMenu
```

Diagnóstico D3D12:

```powershell
powershell -ExecutionPolicy Bypass -File `
  "D:\Juegos\GTA 6\victory-rx580\rx580\run_rx580.ps1" `
  -GameDir "D:\Juegos\GTA 6\GTA 6" `
  -Exe "D:\Juegos\GTA 6\victory-rx580\target\diag\victory.exe" `
  -Output 1280x720 -NoMenu -DebugD3D12
```

## Perfil oficial restaurado

La última prueba normal se hizo con el perfil oficial de la rama, no con el
perfil reducido:

```text
VICTORY_RELAY=2
VICTORY_CARD_STEPS=2
VICTORY_FILL_TITLE=1
VICTORY_MESH_BATCH=8
VICTORY_MESH_SLOT_MB=32
VICTORY_JOIN_PARTS=16
```

Parámetros de memoria de 8 GB restaurados:

```text
VICTORY_L0_MAX_MB=4096
VICTORY_CARD_ROOM_FOR_TARGETS_MB=384
```

El efecto de muerte `killfx` permanece desactivado, como recomienda el autor.
Se probó también `World probes (all)` desactivado, pero el crash persistió.

## Resultados de las pruebas

### Prueba inicial

- El `DryRun` terminó con `exit code 0`.
- Se detectaron todos los módulos del juego.
- Imports faltantes: `0`.
- El launcher llegó a iniciar el juego.

### Runtime D3D12

Con el `D3D12Core.dll` que venía en la carpeta del juego, el proceso falló
casi inmediatamente con:

```text
D3D12SerializeVersionedRootSignature
0x887e0003
```

Con el runtime de `OldWolf-rx580`, el juego consigue arrancar y mostrar
gameplay. Mantener esa copia para las pruebas actuales.

### Perfil reducido de 4 GB

Se probó por error un perfil de 4 GB porque WMI reportaba incorrectamente la
VRAM. Se descartó: la tarjeta tiene 8 GB dedicados.

### Perfil reducido de 8 GB

Se redujeron relay, card steps, lotes y texturas. El juego llegó a escenas
posteriores, pero siguió provocando `GPU device removed`.

### Perfil oficial, sin menú

Fue la prueba que llegó más lejos. Llegó a mostrar la pantalla:

```text
NINE MONTHS AGO
```

El overlay mostraba aproximadamente:

```text
6–7 FPS
19–20 GB de memoria del proceso
26–27 GB de RAM total usada
5–6 GB de VRAM en uso
```

Después el driver se colgó.

### Watchdog

En una prueba anterior el proceso no se estrelló: el watchdog lo cerró
intencionadamente:

```text
closed by the memory watchdog
exit code -1
```

No confundir este resultado con un crash del driver.

### Diagnóstico D3D12

La build de diagnóstico identificó el fallo real:

```text
CGraphicsCommandList::SetComputeRootDescriptorTable
```

Mensaje exacto:

```text
Specified GPU Descriptor Handle ... of type UAV ...
Descriptor Range ... of type D3D12_DESCRIPTOR_RANGE_TYPE_SRV ...
have mismatching types
```

Después aparece:

```text
DXGI_ERROR_DEVICE_HUNG
0x887A0006
GPU device removed
```

Conclusión: el driver se reinicia porque una operación compute recibe una
descripción de descriptor inválida. No es simplemente falta de RAM o VRAM.

### World probes

Se desactivó únicamente `World probes (all)` para probar si era el pase
compute responsable. El juego volvió a colgarse aproximadamente en el mismo
punto. Por tanto, ese grupo por sí solo no resuelve el problema.

### Probegather

Se hizo una prueba aislada el **2026-11-29** con todos los hashes de
`rx580/skip/skip_probegather.txt` añadidos temporalmente al `skip.txt`
persistente. El archivo persistente se restauró al terminar la prueba y no se
modificó ningún archivo del juego.

Resultado:

- La ejecución duró aproximadamente dos minutos y llegó al mismo tramo de
  carga/renderizado.
- El diagnóstico volvió a registrar
  `CGraphicsCommandList::SetComputeRootDescriptorTable`.
- Se repitió el descriptor GPU de tipo `UAV` usado en un rango declarado
  `SRV`, seguido de `DXGI_ERROR_DEVICE_HUNG` y `GPU device removed`.
- `probegather` queda descartado como causa única del comando inválido.

## Estado actual

- El último diagnóstico confirmó un comando D3D12 inválido.
- El último intento normal con `World probes (all)` desactivado también falló.
- La prueba aislada de `probegather` también falló con el mismo descriptor
  UAV/SRV; no conservar ese skip como solución.
- El driver no se ha actualizado por decisión del usuario.
- La versión normal release sigue compilada.
- La versión diag sigue compilada.
- No modificar ni borrar los archivos del juego.

## No repetir sin nueva hipótesis

Ya se probaron y no resolvieron el problema:

- Cambiar parámetros como si la tarjeta tuviera 4 GB.
- Limitar texturas a 1024.
- Reducir relay/card steps/lotes.
- Restaurar el perfil oficial.
- Ejecutar con y sin menú.
- Desactivar `killfx`.
- Desactivar `World probes (all)`.
- Desactivar `probegather`.
- Cambiar el watchdog por sí solo.
- Usar el runtime D3D12 original del juego.

## Próximos experimentos controlados

1. Usar el mensaje de diagnóstico para aislar otros grupos compute uno por uno:
   `probes`, `refl`, `shadow`, `ao`, `hzb` y `hzbcpu`. `probegather` ya fue
   probado sin cambios.
2. Si un grupo cambia el resultado, conservar el skip y volver a validar desde
   el inicio.
3. Si ningún grupo cambia el resultado, usar el hash/pipeline que aparezca en
   una nueva build con el registro ampliado y probar `VICTORY_SKIP_PIPELINES`.
4. Mantener siempre una copia de `target\release\victory.exe` funcional y
   probar cambios en una copia separada.
5. No desactivar indefinidamente el watchdog: con 32 GB de RAM el juego puede
   superar 22 GB y congelar Windows.

## Historial de la rama

Repositorio local actualizado a:

```text
026a172 rx580/modmenu: update Balanced preset and rename mutex to victory-rx580-modmenu
```

Commit anterior relevante:

```text
bfe525a rx580: freezes and vanishing models fixed, mod menu, live skip lists
```

## Prueba del workaround de prisión

Se añadieron los hashes oficiales del commit `833acaf` a
`rx580/skip/skip_killfx.txt` y al `skip.txt` persistente del menú.

La sesión de prueba del **2026-11-29** duró aproximadamente 39 minutos y
terminó con `exit code 0`, sin `DXGI_ERROR_DEVICE_HUNG` ni `GPU device removed`.
El registro no confirma que se haya atravesado la escena de prisión, por lo que
el resultado es positivo pero todavía no valida definitivamente el workaround.

### Resultado confirmado por la sesión

El usuario confirmó que pudo jugar durante toda la sesión y avanzar hasta la
casa de Jason. Rendimiento observado:

- Máximo aproximado: **15 FPS**.
- Mínimo aproximado: **1 FPS**.
- Caminando o corriendo: alrededor de **8 FPS**.
- Conduciendo: alrededor de **3 FPS**.
