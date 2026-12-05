
# Windows System Repair: DISM and SFC

## English

- **DISM**: Deployment Image Servicing and Management
- **SFC**: System File Checker

### What does the script do?

This repository contains a simple Windows batch script (`.bat`) that runs **DISM** and **SFC**, two built-in Windows tools used to diagnose and repair Windows system components and files.

The script runs DISM first and SFC afterward. This order is intentional: DISM repairs the Windows component store that SFC can use as a source for replacing damaged system files.

1. **`@echo off`** hides the batch commands as they run, keeping the console output easier to read. Messages printed with `echo` and the output from DISM and SFC remain visible.
2. **DISM (`DISM.exe /Online /Cleanup-image /Restorehealth`)** checks the Windows component store and attempts to repair corruption. The component store contains files used by Windows servicing and system repair.
3. **SFC (`sfc /scannow`)** scans protected Windows system files and attempts to replace corrupted or modified files with correct versions.
4. **`pause`** keeps the window open at the end so you can read the results before closing it.

### Repair script

Copy the code below using the code block's copy button, or select and copy it manually.

```bat
@echo off

echo Running DISM (Repairing the Windows component store)...
DISM.exe /Online /Cleanup-image /Restorehealth

echo.
echo Running SFC (Scanning and repairing Windows system files)...
sfc /scannow

echo.
echo Process completed! Press any key to exit.
pause
```

### How to save and run it

1. Open **Notepad**.
2. Copy the code above and paste it into Notepad.
3. Select **File > Save As**.
4. Enter a filename ending in `.bat`, for example `windows-repair.bat`.
5. In **Save as type**, select **All files (*.*)**. Save the file.
6. Right-click the saved `.bat` file and select **Run as administrator**.

### What to expect while it runs

- Administrator privileges are required.
- DISM and SFC can take several minutes or longer, depending on the computer and the condition of the Windows installation.
- Their progress indicators may appear to stop or remain at the same percentage for a while. DISM is sometimes reported to pause around **62%**, but this is not a fixed or guaranteed stopping point. The percentage and duration can vary. Give it time and do not close the window or interrupt the process while it is working.
- When both tools have finished, read their final messages to see whether repairs were completed or whether further action is needed.

---

## Español

- **DISM**: Deployment Image Servicing and Management (Administración y mantenimiento de imágenes de implementación)
- **SFC**: System File Checker (Comprobador de archivos del sistema)

### ¿Para qué sirve este script?

Este archivo ejecuta dos herramientas incluidas en Windows: **DISM** y **SFC**, que permiten comprobar y reparar componentes y archivos del sistema.

El orden de ejecución es intencional: primero se ejecuta DISM para reparar el almacén de componentes de Windows, que SFC puede utilizar como fuente para restaurar archivos del sistema dañados.

1. **`@echo off`** oculta los comandos a medida que se ejecutan, para que la consola sea más fácil de leer. Los mensajes escritos con `echo` y los resultados de DISM y SFC siguen apareciendo.
2. **DISM (`DISM.exe /Online /Cleanup-image /Restorehealth`)** comprueba el almacén de componentes de Windows e intenta reparar posibles daños. Este almacén contiene archivos que Windows utiliza para su mantenimiento y reparación.
3. **SFC (`sfc /scannow`)** analiza los archivos protegidos del sistema e intenta reemplazar aquellos que estén dañados o modificados por versiones correctas.
4. **`pause`** mantiene abierta la ventana al finalizar para que puedas leer los resultados antes de cerrarla.

### Script de reparación

Copiá el código utilizando el botón de copiar del bloque o seleccionándolo manualmente.

```bat
@echo off

echo Ejecutando DISM (Reparando el almacen de componentes de Windows)...
DISM.exe /Online /Cleanup-image /Restorehealth

echo.
echo Ejecutando SFC (Analizando y reparando archivos del sistema)...
sfc /scannow

echo.
echo ¡Proceso terminado! Presiona una tecla para salir.
pause
```

### Cómo guardar y ejecutar el archivo

1. Abrí el **Bloc de notas**.
2. Copiá el código anterior y pegalo en el Bloc de notas.
3. Seleccioná **Archivo > Guardar como**.
4. Escribí un nombre que termine en `.bat`, por ejemplo `reparacion-windows.bat`.
5. En **Tipo**, seleccioná **Todos los archivos (*.*)** y guardá el archivo.
6. Hacé clic derecho sobre el archivo `.bat` y seleccioná **Ejecutar como administrador**.

### Qué esperar durante la ejecución

- Es necesario ejecutar el archivo con permisos de administrador.
- DISM y SFC pueden tardar varios minutos o incluso más, según el equipo y el estado de la instalación de Windows.
- Es posible que el indicador de progreso parezca detenido o permanezca durante un tiempo en el mismo porcentaje. A veces se informa que DISM parece detenerse cerca del **62%**, pero no es un punto fijo ni ocurre necesariamente en todos los equipos. El porcentaje y el tiempo pueden variar. Tené paciencia y no cierres la ventana ni interrumpas el proceso mientras está trabajando.
- Cuando ambas herramientas terminen, leé los mensajes finales para comprobar si pudieron realizar las reparaciones o si se necesita alguna acción adicional.
