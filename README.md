# Grabador de Mouse y Teclado

<p align="center">
  <img src="Grabador%20de%20Mouse%20y%20Teclado.png" alt="Logo de Grabador de Mouse y Teclado" width="341">
</p>

**Grabador de Mouse y Teclado** es una aplicación de escritorio para Windows que permite grabar acciones del teclado y del mouse, revisarlas y reproducirlas como macros. Está pensada para automatizar tareas repetitivas en aplicaciones que estés autorizado a utilizar.

## Empezar

1. Descarga el repositorio desde [GitHub](https://github.com/FedericoPantalone/Grabador_de_Mouse_y_Teclado) con **Code → Download ZIP** y extrae el contenido.
2. Abre `GrabadorDeMouseYTeclado.hta` con doble clic.
3. Pulsa **Grabar**. Cuando termine la cuenta atrás, realiza las acciones que quieras guardar.
4. Pulsa **F8** para terminar la grabación. Revisa los pasos y pulsa **Reproducir** para ejecutar la macro.

No requiere instalador. Para usarlo necesitas **Windows**, el componente de Windows que abre aplicaciones HTA (`mshta.exe`) y **Windows PowerShell**. En equipos administrados, las políticas de seguridad pueden impedir la ejecución; no las cambies para evitar esa restricción: consulta con el administrador del equipo.

## Qué puedes hacer

- Grabar movimientos, clics y rueda del mouse, además de pulsaciones de teclas.
- Reproducir una macro, elegir la velocidad, configurar repeticiones y ajustar la cuenta atrás.
- Editar, reordenar, duplicar o eliminar pasos; agregar pausas y texto.
- Aplicar intervalos aleatorios a pasos seleccionados.
- Crear varias macros y guardar o importar macros en formato JSON.
- Usar los atajos **F8** para terminar la grabación, **F9** para pausar o continuar y **F10** para detener la reproducción.

Las macros se guardan en `%APPDATA%\GrabadorDeMouseYTeclado` para el usuario actual. Los datos no se guardan dentro de la carpeta del proyecto. Si ya usabas una versión anterior, tu biblioteca se copia automáticamente a la nueva ubicación al iniciar; los archivos anteriores se conservan. La opción **Biblioteca** permite exportar la macro actual, importar un archivo JSON o borrar los datos guardados.

## Seguridad y uso responsable

- **No grabes contraseñas, datos personales ni información confidencial.** La grabación puede incluir las teclas que escribas; la aplicación elimina el archivo temporal de eventos al terminar, pero la macro guardada puede conservar esos datos.
- Al reproducir, la aplicación envía pulsaciones y clics reales y mueve el cursor. Verifica los pasos y la ventana activa antes de iniciar; una macro puede modificar o borrar información.
- Prueba las macros con datos no importantes y úsalas solo en aplicaciones y equipos donde tengas autorización.
- Descarga y ejecuta el archivo únicamente si confías en su origen. Windows HTA es una tecnología antigua y algunas herramientas de seguridad pueden bloquearla.

## Archivos

- `GrabadorDeMouseYTeclado.hta`: aplicación.
- `Grabador de Mouse y Teclado.png`: imagen del proyecto.

## Repositorio

[github.com/FedericoPantalone/MacroRecorder](https://github.com/FedericoPantalone/Grabador_de_Mouse_y_Teclado)
