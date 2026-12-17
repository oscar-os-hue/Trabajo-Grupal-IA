# **Manual técnico: instalación dual-boot de Windows 10 y Ubuntu 24.04 LTS con YUMI**

## **Ficha del documento**

| Campo                    | Información                                              |
| ------------------------ | -------------------------------------------------------- |
| Versión de la actividad  | V1_Contenido_generado_por_IA                             |
| Estado                   | Borrador generado por IA; pendiente de revisión y prueba |
| Equipo responsable       | [Completar por el grupo]                                 |
| Integrantes              | [Completar por el grupo]                                 |
| Modelo de IA y versión   | [Completar por el grupo]                                 |
| Fecha de generación      | [Completar por el grupo]                                 |
| Sistema existente        | Windows 10; edición y compilación pendientes             |
| Sistema que se instalará | Ubuntu 24.04 LTS                                         |
| Herramienta USB          | YUMI exFAT 1.0.4.4                                       |
| Equipo del taller        | [Completar por el grupo]                                 |
| Disco interno            | 250 GB; espacio disponible pendiente de comprobar        |

## **1. Propósito y alcance**

### **1.1. Objetivo de la práctica**

El objetivo de esta práctica es instalar Ubuntu 24.04 LTS en un ordenador que ya dispone de Windows 10 instalado y funcionando, utilizando el mismo disco interno de 250 GB.

Se pretende conseguir que ambos sistemas operativos puedan utilizarse en el mismo ordenador, conservando los archivos, las aplicaciones y la configuración existente de Windows.

Para conseguirlo, se utilizará el procedimiento de instalación guiada de Ubuntu, seleccionando la opción equivalente a:

**«Instalar Ubuntu junto a Windows Boot Manager».**

No se realizará una instalación desde cero de Windows ni se utilizará la opción de borrar completamente el disco.

### **1.2. ¿Qué es el dual-boot?**

El *dual-boot* o arranque dual es una configuración que permite tener dos sistemas operativos instalados en un mismo ordenador.

En este caso, los sistemas serán:

- Windows 10.
- Ubuntu 24.04 LTS.

Cuando se encienda el ordenador, se podrá seleccionar qué sistema operativo se desea iniciar mediante el gestor de arranque.

Por ejemplo:

1. Se enciende el ordenador.
2. Aparece el menú de selección de sistemas operativos, si está configurado para mostrarlo.
3. Se selecciona Windows o Ubuntu.
4. El ordenador inicia el sistema elegido.

La instalación de Ubuntu no significa que Windows desaparezca. Ambos sistemas compartirán el disco físico, pero dispondrán de sus propias particiones y archivos de sistema.

### **1.3. Diferencia entre probar e instalar Ubuntu**

Ubuntu permite utilizarse de dos maneras desde un pendrive:

| Modalidad       | Funcionamiento                                                                                  |
| --------------- | ----------------------------------------------------------------------------------------------- |
| Probar Ubuntu   | Se inicia desde el USB sin instalar permanentemente el sistema en el disco interno.             |
| Instalar Ubuntu | Se copian los archivos del sistema al disco interno y se modifica su estructura de particiones. |

La modalidad de prueba permite comprobar si funcionan correctamente los componentes del ordenador, como la pantalla, el teclado, el ratón, la conexión de red y la detección del almacenamiento.

La modalidad de instalación realiza cambios permanentes en el disco interno.

### **1.4. Función de YUMI y del instalador de Ubuntu**

Es importante diferenciar las funciones de las dos herramientas utilizadas:

- **YUMI exFAT 1.0.4.4:** prepara el pendrive para que pueda arrancar diferentes sistemas operativos y permite incorporar la ISO de Ubuntu.
- **Instalador de Ubuntu 24.04 LTS:** realiza la instalación del sistema operativo en el disco interno y configura el arranque dual.

YUMI no instala Ubuntu directamente en el disco interno.

### **1.5. Alcance y limitaciones**

El procedimiento principal utilizará la instalación guiada de Ubuntu.

No se realizará particionado manual, conversión de GPT a MBR, cambio de UEFI a Legacy ni modificación de controladores de almacenamiento sin autorización del docente.

La práctica se detendrá si aparecen condiciones que puedan comprometer la conservación de Windows o sus archivos.

## **2. Material y requisitos previos**

### **2.1. Material necesario**

| Material                    | Descripción                                                                                              |
| --------------------------- | -------------------------------------------------------------------------------------------------------- |
| Ordenador del taller        | Equipo con Windows 10 instalado y disco interno de 250 GB.                                               |
| Pendrive USB                | Unidad de almacenamiento para preparar el medio de arranque. Se recomienda una capacidad mínima de 8 GB. |
| YUMI exFAT                  | Versión 1.0.4.4 para Windows.                                                                            |
| ISO de Ubuntu               | Imagen oficial de Ubuntu Desktop 24.04 LTS para arquitectura compatible.                                 |
| Conexión a Internet         | Necesaria para descargar las herramientas, la ISO y, opcionalmente, actualizaciones.                     |
| Medio de copia de seguridad | Disco externo u otro almacenamiento independiente para guardar los datos importantes.                    |

### **2.2. Requisitos de Ubuntu**

Como referencia, la documentación oficial de Ubuntu 24.04 indica los siguientes requisitos orientativos:

- Arquitectura compatible de 64 bits.
- Al menos 25 GB de almacenamiento para la instalación de escritorio.
- Pendrive de instalación de 8 GB o superior recomendado.

Estos requisitos no garantizan que el ordenador del taller sea compatible.

Los alumnos deberán comprobar las características reales del equipo antes de continuar.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://ubuntu.com\&sz=32)

Ubuntu Desktop documentation+1



### **2.3. Identificación del disco interno y del pendrive**

Antes de realizar cualquier operación de almacenamiento, se deben identificar correctamente las unidades.

**Procedimiento:**

1. Iniciar Windows 10.
2. Pulsar `Windows + X`.
3. Seleccionar **Administración de discos**.
4. Identificar el disco interno, comprobando su capacidad aproximada.
5. Identificar el pendrive, comprobando su capacidad y sus particiones.
6. Anotar qué número de disco corresponde a cada dispositivo.

Es importante no confundir:

- Disco interno: unidad que contiene Windows y los datos del ordenador.
- Pendrive: dispositivo externo que se utilizará para preparar Ubuntu.

Precaución

Nunca se debe seleccionar el disco interno al preparar el pendrive con YUMI. Una selección incorrecta podría provocar la pérdida de Windows y de sus datos.

### **2.4. Comprobar que Windows funciona**

Antes de comenzar la instalación:

1. Encender el ordenador normalmente.
2. Iniciar sesión en Windows 10.
3. Comprobar que el escritorio carga correctamente.
4. Abrir varias aplicaciones instaladas.
5. Comprobar que se puede acceder a los archivos personales.
6. Verificar que no existen errores importantes de almacenamiento.

Si Windows presenta problemas antes de comenzar, se debe informar al docente.

### **2.5. Realizar una copia de seguridad**

La modificación de las particiones de un disco siempre implica cierto riesgo de pérdida de información.

Por este motivo, se recomienda realizar una copia de seguridad antes de continuar.

**Procedimiento:**

1. Identificar los archivos importantes que se deben conservar.
2. Conectar un disco externo u otro medio de almacenamiento independiente.
3. Copiar documentos, fotografías, proyectos, descargas y demás archivos necesarios.
4. Comprobar que los archivos copiados se pueden abrir desde el dispositivo externo.
5. Verificar que la copia contiene todos los datos importantes.
6. Desconectar el dispositivo de copia de seguridad antes de iniciar la instalación, para evitar confundirlo con el disco de destino.

La copia de seguridad debe estar fuera del disco que se va a modificar.

### **2.6. Comprobar los permisos de administrador**

Algunas operaciones requieren permisos de administrador de Windows.

Para comprobarlos:

1. Abrir el menú Inicio.
2. Buscar **Panel de control**.
3. Acceder a **Cuentas de usuario**.
4. Comprobar el tipo de cuenta utilizada.
5. Consultar con el docente si se dispone de los permisos necesarios.

No se deben realizar modificaciones de seguridad o almacenamiento si no se cuenta con la autorización correspondiente.

## **3. Comprobaciones y planificación del disco**

Este apartado es especialmente importante porque todavía no conocemos la distribución real del disco de 250 GB.

No debemos suponer que toda su capacidad está disponible para Ubuntu.

### **3.1. Comprobar la capacidad y el espacio disponible**

**Procedimiento:**

1. Iniciar Windows 10.
2. Abrir el Explorador de archivos.
3. Seleccionar **Este equipo**.
4. Localizar la unidad donde está instalado Windows, normalmente C:.
5. Consultar su capacidad total, espacio utilizado y espacio libre.
6. Registrar los resultados.

Ejemplo de información que debemos recoger:

| Dato                      | Resultado              |
| ------------------------- | ---------------------- |
| Capacidad total del disco | Pendiente de comprobar |
| Espacio ocupado en C:     | Pendiente de comprobar |
| Espacio disponible en C:  | Pendiente de comprobar |

La capacidad anunciada de un disco y la capacidad que muestra Windows pueden diferir debido a las unidades de medida utilizadas.

Por tanto, un disco comercializado como de 250 GB puede mostrar una capacidad inferior en Windows.

### **3.2. Consultar las particiones existentes**

Para comprobar cómo está organizado el disco:

1. Pulsar `Windows + X`.
2. Seleccionar **Administración de discos**.
3. Localizar el disco interno de 250 GB.
4. Observar las particiones existentes.
5. Identificar la partición de Windows.
6. Identificar, si existen, las particiones de recuperación y EFI.
7. Registrar sus tamaños y sistemas de archivos.

Imagen pendiente de incorporar:

`./imagenes/01-estado-inicial-disco.png`

### **3.3. Tipos de particiones que podemos encontrar**

| Partición         | Función                                                                                              |
| ----------------- | ---------------------------------------------------------------------------------------------------- |
| Windows (C:)      | Contiene Windows, las aplicaciones y los archivos del usuario.                                       |
| Recuperación      | Contiene herramientas necesarias para determinadas operaciones de recuperación de Windows.           |
| EFI               | Contiene archivos utilizados por el firmware UEFI para iniciar los sistemas operativos.              |
| Otras particiones | Pueden existir particiones adicionales relacionadas con el fabricante o la configuración del equipo. |

No se deben eliminar ni modificar estas particiones por iniciativa propia.

### **3.4. Diferencia entre espacio libre y espacio sin asignar**

Es importante distinguir estos dos conceptos:

**Espacio libre dentro de C:**

Es el espacio que todavía no está ocupado por archivos dentro de una partición existente.

Por ejemplo, C: puede tener 100 GB libres, pero seguir ocupando toda la partición asignada a Windows.

**Espacio sin asignar:**

Es una zona del disco que no pertenece a ninguna partición.

Es decir, todavía no tiene asignado un volumen ni un sistema de archivos.

El instalador de Ubuntu puede utilizar el espacio disponible que consiga liberar mediante su procedimiento guiado.

No debemos confundir ambos conceptos.

### **3.5. Comprobar el modo de arranque: UEFI o Legacy**

Windows permite consultar el modo de arranque mediante la herramienta Información del sistema.

**Procedimiento:**

1. Pulsar `Windows + R`.
2. Escribir `msinfo32`.
3. Pulsar Enter.
4. Buscar el apartado **Modo de BIOS**.
5. Registrar el resultado.

Los valores que podemos encontrar son:

- UEFI.
- Heredado o Legacy.

Este dato es importante porque el pendrive debe iniciarse utilizando el mismo modo de arranque que Windows.

Captura pendiente:

`./imagenes/02-modo-arranque.png`

### **3.6. Comprobar el estilo de partición: GPT o MBR**

Para consultar el estilo de partición:

1. Abrir **Administración de discos**.
2. Localizar el disco interno.
3. Hacer clic derecho sobre el recuadro que contiene su número de disco.
4. Seleccionar **Propiedades**.
5. Abrir la pestaña **Volúmenes**.
6. Buscar el campo **Estilo de partición**.
7. Registrar el resultado.

Podremos encontrar:

- GPT (GUID Partition Table).
- MBR (Master Boot Record).

| Característica        | GPT                          | MBR                                                    |
| --------------------- | ---------------------------- | ------------------------------------------------------ |
| Tecnología            | Moderna                      | Tradicional                                            |
| Arranque habitual     | UEFI                         | BIOS Legacy                                            |
| Número de particiones | Admite numerosas particiones | Limitación tradicional de cuatro particiones primarias |
| Uso                   | Equipos modernos             | Equipos o configuraciones antiguas                     |

No se debe convertir el disco de un formato a otro durante esta práctica.

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn+1

### **3.7. Comprobar BitLocker y el cifrado del dispositivo**

BitLocker es una tecnología de cifrado que protege los datos almacenados en las unidades de Windows.

Si está activado, el instalador de Ubuntu puede no reconocer correctamente la instalación de Windows.

**Procedimiento:**

1. Abrir el menú Inicio.
2. Buscar **Administrar BitLocker**.
3. Abrir la herramienta si está disponible.
4. Consultar el estado de la unidad C:.
5. Comprobar si aparece como activado, desactivado o suspendido.
6. Si no aparece esta herramienta, consultar también la opción **Cifrado del dispositivo** en Configuración, si está disponible.
7. Registrar el estado encontrado.

También se debe comprobar si existe cifrado en otras unidades que puedan afectar a la práctica.

**Importante sobre las claves de recuperación:**

Si BitLocker está activado, se debe localizar y guardar la clave de recuperación en un lugar seguro y externo al ordenador.

La clave nunca debe incluirse en:

- El repositorio Git.
- El manual.
- Las capturas.
- Los archivos compartidos con los compañeros.

La clave debe permanecer protegida y bajo control del responsable del equipo.

**Diferencia entre suspender y desactivar BitLocker:**

- Suspender la protección: detiene temporalmente determinados mecanismos de protección, pero los datos siguen cifrados.
- Desactivar BitLocker: inicia el descifrado de la unidad y, cuando termina, los datos dejan de estar protegidos mediante ese cifrado.

No se debe confundir una operación con otra.

La documentación de Ubuntu indica que una instalación junto a Windows puede no estar disponible cuando el instalador detecta BitLocker. Si aparece esta situación, se debe detener la instalación y consultar al docente.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://ubuntu.com\&sz=32)

Ubuntu Desktop documentation+2



### **3.8. Comprobar y desactivar el inicio rápido de Windows**

El inicio rápido de Windows utiliza un mecanismo de apagado híbrido que conserva parte del estado del sistema.

Para evitar problemas relacionados con el acceso a las particiones desde otros sistemas operativos, se recomienda desactivarlo antes de realizar la práctica.

**Procedimiento:**

1. Abrir el Panel de control.
2. Acceder a **Hardware y sonido**.
3. Seleccionar **Opciones de energía**.
4. Pulsar **Elegir el comportamiento de los botones de inicio/apagado**.
5. Seleccionar **Cambiar la configuración actualmente no disponible**, si aparece.
6. Buscar la opción **Activar inicio rápido**.
7. Desmarcarla, si está disponible.
8. Guardar los cambios.

Si la opción no aparece o no se dispone de permisos, se debe registrar y consultar al docente.

Microsoft explica que el inicio rápido utiliza un mecanismo de hibernación parcial del sistema durante el apagado.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://learn.microsoft.com\&sz=32)

Microsoft Learn



### **3.9. Tabla de registro del estado inicial**

Los siguientes datos deberán completarse durante la comprobación real del ordenador.

| Parámetro                      | Resultado                         |
| ------------------------------ | --------------------------------- |
| Fabricante y modelo del equipo | Pendiente de comprobar            |
| Capacidad del disco interno    | 250 GB (dato del contexto)        |
| Espacio ocupado                | Pendiente de comprobar            |
| Espacio disponible en C:       | Pendiente de comprobar            |
| Número de particiones          | Pendiente de comprobar            |
| Tamaño de C:                   | Pendiente de comprobar            |
| Partición EFI                  | Pendiente de comprobar            |
| Partición de recuperación      | Pendiente de comprobar            |
| Modo de arranque               | Pendiente de comprobar            |
| Estilo de partición            | Pendiente de comprobar            |
| BitLocker                      | Pendiente de comprobar            |
| Cifrado del dispositivo        | Pendiente de comprobar            |
| Inicio rápido                  | Pendiente de comprobar            |
| Copia de seguridad             | Pendiente de realizar y verificar |

### **3.10. Propuesta orientativa de reparto del disco**

El reparto del espacio dependerá de los resultados obtenidos en los apartados anteriores.

No se puede utilizar automáticamente toda la capacidad del disco para Ubuntu porque Windows necesita espacio para sus archivos, aplicaciones, actualizaciones y funcionamiento.

Como orientación inicial, podríamos valorar el siguiente reparto:

Ejemplo hipotético para un disco de aproximadamente 250 GB comerciales. No representa el estado real del equipo.

| Uso              | Espacio orientativo |
| ---------------- | ------------------- |
| Windows 10       | 150-170 GB          |
| Ubuntu 24.04 LTS | 40-60 GB            |
| Margen restante  | Variable            |

Esta distribución deberá adaptarse al espacio ocupado por Windows y a las necesidades de los dos sistemas.

Se recomienda disponer de al menos 25 GB para Ubuntu según la documentación oficial, aunque para trabajar e instalar aplicaciones es preferible disponer de más espacio.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://ubuntu.com\&sz=32)

Ubuntu Desktop documentation+1



**No se debe continuar si:**

- Windows tiene muy poco espacio disponible.
- No se puede garantizar espacio suficiente para Ubuntu.
- La distribución de particiones no está clara.
- BitLocker impide continuar de forma segura.
- Existe algún problema de almacenamiento.
- No se dispone de una copia de seguridad verificada.

En cualquiera de estas situaciones, se debe detener la práctica y consultar al docente.

### **3.11. Ajuste del espacio desde el instalador**

La instalación guiada de Ubuntu permite ajustar el espacio destinado al nuevo sistema cuando aparece la opción de instalarlo junto a Windows.

El instalador muestra una distribución del espacio disponible y permite establecer cuánto se asignará a Ubuntu.

Por tanto, no es obligatorio reducir previamente C: desde Administración de discos.

El espacio que pueda asignarse estará condicionado por la distribución existente y por los archivos que ocupan la partición de Windows.

Si el instalador no permite realizar el ajuste esperado, no se debe forzar una modificación manual.

## **4. Preparación del pendrive con YUMI exFAT**

### **4.1. Descarga de YUMI**

La herramienta utilizada será YUMI exFAT versión 1.0.4.4.

**Procedimiento:**

1. Abrir el navegador de Windows.
2. Acceder a la página oficial de YUMI:

[https://yumiusb.com/yumi-exfat/](https://yumiusb.com/yumi-exfat/?utm_source=chatgpt.com)

3. Localizar la descarga correspondiente a YUMI exFAT.
4. Comprobar que la versión sea la indicada para la práctica.
5. Descargar el ejecutable.
6. Guardarlo en una ubicación conocida.

No se deben descargar versiones de YUMI Legacy ni utilizar instrucciones de otras ediciones.

### **4.2. Descarga de Ubuntu 24.04 LTS**

**Procedimiento:**

1\. Acceder a la página oficial de versiones de Ubuntu:

[https://releases.ubuntu.com/24.04/](https://releases.ubuntu.com/24.04/?utm_source=chatgpt.com)

2. Localizar la imagen de Ubuntu Desktop correspondiente a la arquitectura del equipo.
3. Descargar la ISO acordada para la práctica.
4. Guardar el archivo en una ubicación conocida.
5. Comprobar que la descarga haya terminado correctamente.

La ISO debe corresponder a Ubuntu Desktop, no a Ubuntu Server.

La página oficial de versiones permite acceder a las distintas imágenes de Ubuntu 24.04 LTS.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://releases.ubuntu.com\&sz=32)

releases.ubuntu.com



### **4.3. Identificación del pendrive**

Antes de utilizar YUMI:

1. Conectar el pendrive al ordenador.
2. Abrir el Explorador de archivos.
3. Consultar la letra de unidad asignada.
4. Comprobar su capacidad.
5. Comparar esa capacidad con la información de Administración de discos.
6. Identificarlo de forma inequívoca.

Si existen varios dispositivos USB conectados y no se puede identificar correctamente el pendrive, desconectar los que no sean necesarios y volver a comprobarlo.

### **4.4. Copia de los archivos del pendrive**

La preparación inicial puede modificar la estructura del dispositivo y eliminar los archivos almacenados.

Por tanto:

1. Abrir el pendrive desde el Explorador.
2. Comprobar si contiene archivos que se quieran conservar.
3. Copiarlos a una ubicación segura del ordenador o a otro dispositivo.
4. Comprobar que la copia se haya realizado correctamente.
5. No continuar hasta tener los archivos importantes protegidos.

### **4.5. Preparación inicial del USB con YUMI exFAT**

La preparación inicial es diferente de la incorporación de una ISO a un USB que ya está configurado.

**Procedimiento general:**

1. Ejecutar YUMI exFAT 1.0.4.4.
2. Identificar el dispositivo USB dentro de la herramienta.
3. Comprobar cuidadosamente la unidad seleccionada.
4. Seleccionar el pendrive correcto.
5. Revisar la operación de preparación que presenta la versión utilizada.
6. Confirmar únicamente si se ha verificado que el dispositivo seleccionado es el pendrive.
7. Esperar a que termine el proceso.
8. Comprobar que YUMI indique que la preparación ha finalizado correctamente.

YUMI exFAT prepara el dispositivo mediante una estructura que incluye una partición de arranque FAT32 y un volumen de almacenamiento exFAT.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://yumiusb.com\&sz=32)

YUMI Multiboot Bootable USB Software



Operación destructiva potencial

La preparación inicial puede reparticionar o formatear el pendrive y eliminar su contenido.

Antes de confirmar cualquier operación, hay que comprobar que la unidad seleccionada no sea el disco interno de 250 GB.

Los nombres exactos de las opciones pueden variar según la versión y la pantalla mostrada. No se deben seleccionar botones por intuición.

### **4.6. Incorporación de la ISO de Ubuntu**

Una vez preparado el USB, se incorpora la imagen de Ubuntu.

**Procedimiento:**

1. Ejecutar YUMI exFAT.
2. Seleccionar el pendrive que ya está preparado.
3. Localizar la opción que permite añadir una distribución o imagen.
4. Buscar Ubuntu o la categoría correspondiente.
5. Seleccionar la ISO de Ubuntu 24.04 LTS descargada anteriormente.
6. Revisar la selección.
7. Iniciar la incorporación mediante la opción que presente la versión utilizada.
8. Esperar a que termine la copia y configuración.

En YUMI exFAT, la incorporación de nuevas imágenes se realiza sobre un dispositivo previamente preparado. No es lo mismo que realizar su preparación inicial.

No se debe repetir el proceso de preparación del dispositivo si únicamente se quiere añadir otra ISO.

Tampoco es necesario incorporar una ISO de Windows, ya que Windows 10 ya está instalado en el ordenador.

### **4.7. Comprobación final del pendrive**

Antes de continuar:

- El pendrive está identificado correctamente.
- YUMI exFAT corresponde a la versión 1.0.4.4.
- La preparación inicial ha finalizado.
- La ISO de Ubuntu 24.04 LTS se ha incorporado.
- No se han seleccionado unidades incorrectas.
- YUMI no muestra errores pendientes.
- Se dispone del pendrive para realizar el arranque.

**Captura pendiente:**

`./imagenes/03-preparacion-yumi.png`

## **5. Arranque desde el USB y prueba previa**

### **5.1. Apagado completo de Windows**

Antes de iniciar el ordenador desde el pendrive, se debe realizar un apagado completo.

Una forma sencilla es:

1. Guardar todos los documentos abiertos.
2. Cerrar las aplicaciones.
3. Abrir el menú Inicio.
4. Seleccionar **Apagar**.
5. Esperar hasta que el ordenador se apague completamente.

Si se necesita garantizar un apagado completo y se dispone de permisos, Windows también permite utilizar:

```
shutdown /s /t 0
```

No se debe utilizar un apagado híbrido.

### **5.2. Acceso al menú de arranque**

El menú de arranque permite seleccionar el dispositivo desde el que se iniciará el ordenador.

La tecla depende del fabricante y del modelo.

Algunas teclas habituales son:

| Tecla | Uso posible                                   |
| ----- | --------------------------------------------- |
| F12   | Menú de arranque en determinados equipos.     |
| F11   | Menú de arranque en determinados equipos.     |
| F10   | Menú de arranque en determinados equipos.     |
| ESC   | Menú de inicio en determinados equipos.       |
| F8    | Opciones de arranque en determinados equipos. |

Estas teclas son ejemplos, no una garantía de que funcionen en el ordenador del taller.

**Procedimiento:**

1. Conectar el pendrive.
2. Encender el ordenador.
3. Pulsar repetidamente la tecla correspondiente al menú de arranque.
4. Esperar a que aparezca la lista de dispositivos.
5. Identificar el pendrive.
6. Seleccionarlo.

### **5.3. Selección del modo de arranque**

Es necesario iniciar el pendrive utilizando el mismo modo de arranque que Windows.

Por ejemplo:

- Si Windows utiliza UEFI, se debe seleccionar la entrada UEFI del pendrive.
- Si Windows utiliza Legacy, se debe comprobar la entrada correspondiente a ese modo.

No se debe modificar el modo de arranque en la BIOS/UEFI para intentar solucionar un problema sin conocer sus consecuencias.

### **5.4. Selección de Ubuntu en YUMI**

Una vez iniciado el pendrive:

1. Esperar a que aparezca el menú de YUMI.
2. Buscar la ISO de Ubuntu 24.04 LTS.
3. Seleccionarla.
4. Pulsar Enter.
5. Esperar a que Ubuntu cargue.

Si la ISO no aparece, se debe comprobar su incorporación desde Windows antes de continuar.

### **5.5. Probar Ubuntu antes de instalar**

Ubuntu permite utilizar una sesión de prueba sin instalar permanentemente el sistema operativo.

Cuando aparezca la pantalla inicial, seleccionar la opción equivalente a **Probar Ubuntu**.

Esta opción permite comprobar el funcionamiento del hardware sin realizar modificaciones intencionadas en las particiones internas.

### **5.6. Comprobaciones de hardware**

Una vez iniciada la sesión de prueba, realizar las siguientes comprobaciones:

| Componente    | Comprobación                                           |
| ------------- | ------------------------------------------------------ |
| Pantalla      | Verificar que muestra correctamente el escritorio.     |
| Teclado       | Escribir en una aplicación de texto.                   |
| Ratón         | Comprobar los movimientos y los clics.                 |
| Red           | Comprobar la conexión disponible.                      |
| Audio         | Reproducir un sonido de prueba.                        |
| Disco interno | Comprobar si Ubuntu detecta el almacenamiento interno. |
| Rendimiento   | Observar si el escritorio funciona correctamente.      |

La detección del disco interno no implica que debamos modificar sus particiones.

**Captura pendiente:**

`./imagenes/04-ubuntu-sesion-prueba.png`

### **5.7. Secure Boot**

Secure Boot es una función de seguridad del firmware UEFI que verifica determinados componentes durante el arranque.

No se debe desactivar como medida general para instalar Ubuntu.

Si aparece un mensaje relacionado con Secure Boot, una solicitud de registrar una clave o un bloqueo durante el arranque:

1. Anotar el mensaje exacto.
2. Realizar una captura si es posible.
3. No modificar la configuración de seguridad.
4. Consultar al docente antes de continuar.

La documentación oficial de Ubuntu contempla situaciones específicas relacionadas con el arranque seguro y el hardware.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://ubuntu.com\&sz=32)

Ubuntu Desktop documentation+1



## **6. Instalación guiada junto a Windows**

Punto crítico de la práctica

En este apartado se realizan las operaciones que pueden modificar permanentemente el disco interno.

Antes de confirmar los cambios, el docente debe revisar la propuesta del instalador.

### **6.1. Iniciar el instalador**

Desde la sesión de prueba de Ubuntu:

1. Localizar el acceso directo **Instalar Ubuntu**.
2. Abrirlo.
3. Esperar a que se cargue el asistente.
4. Comenzar el proceso de instalación.

También puede aparecer directamente el asistente si se ha seleccionado la opción de instalación desde el menú inicial.

### **6.2. Selección del idioma**

**Acción:** seleccionar el idioma del sistema.

**Opción:** español, si es el idioma acordado para la práctica.

**Motivo:** facilitar el uso del sistema operativo y la comprensión de las opciones.

**Resultado esperado:** el instalador muestra sus instrucciones en español.

**Captura:**

`./imagenes/05-idioma-ubuntu.png`

### **6.3. Configuración del teclado**

**Acción:** seleccionar la distribución del teclado.

**Opción:** distribución española, si corresponde al teclado físico del equipo.

**Motivo:** evitar errores al escribir caracteres y utilizar las teclas especiales.

**Resultado esperado:** el teclado funciona correctamente durante la instalación y en Ubuntu.

**Captura:**

`./imagenes/06-teclado-ubuntu.png`

### **6.4. Conexión a Internet**

**Acción:** configurar la conexión de red.

**Opción:** conectarse a una red disponible, siempre que sea posible.

**Motivo:** permitir la descarga de actualizaciones y controladores adicionales durante la instalación.

**Resultado esperado:** el instalador detecta la conexión o permite continuar sin ella.

La conexión puede ser opcional según las circunstancias de la instalación.

**Captura:**

`./imagenes/07-conexion-red.png`

### **6.5. Tipo de instalación y aplicaciones**

El instalador puede presentar diferentes opciones de instalación.

Se recomienda utilizar la modalidad interactiva y seleccionar las aplicaciones de acuerdo con las necesidades de la práctica.

Entre las opciones que pueden aparecer se encuentran:

- Instalación predeterminada.
- Instalación ampliada.
- Instalación de software de terceros.

**Motivo:** realizar una instalación adecuada para el entorno de trabajo.

**Resultado esperado:** el instalador permite continuar con la configuración del disco.

**Captura:**

`./imagenes/08-opciones-instalacion.png`

### **6.6. Seleccionar la instalación junto a Windows**

Este es el paso más importante del procedimiento.

En la pantalla de configuración del disco se debe localizar la opción equivalente a:

**«Instalar Ubuntu junto a Windows Boot Manager».**

La denominación exacta puede variar dependiendo de la versión y del idioma del instalador.

**Acción:** seleccionar la instalación junto al sistema operativo existente.

**Opción:** instalar Ubuntu junto a Windows.

**Motivo:** conservar la instalación existente de Windows y permitir el arranque dual.

**Resultado esperado:** el instalador reconoce Windows y ofrece una distribución del espacio entre los dos sistemas.

No se debe seleccionar ninguna opción que proponga borrar completamente el disco.

**Captura:**

`./imagenes/09-instalar-junto-a-windows.png`

### **6.7. Ajustar el espacio de Ubuntu**

Cuando se ofrece la instalación junto a Windows, el instalador puede mostrar un control para establecer el espacio destinado a Ubuntu.

**Acción:**

1. Consultar el espacio que el instalador propone utilizar.
2. Comprobar cuánto espacio conservará Windows.
3. Ajustar la distribución según las necesidades de ambos sistemas.
4. Comparar la propuesta con los datos registrados en el apartado 3.
5. Comprobar que Windows conservará espacio suficiente.

**Motivo:** evitar que alguno de los sistemas se quede sin almacenamiento suficiente.

**Resultado esperado:** aparece una distribución de espacio adecuada para ambos sistemas.

**Captura:**

`./imagenes/10-reparto-espacio.png`

### **6.8. Zona horaria**

**Acción:** seleccionar la zona horaria correspondiente.

**Opción:** Madrid, si es la zona acordada para el equipo del taller.

**Motivo:** configurar correctamente la hora del sistema.

**Resultado esperado:** Ubuntu muestra la hora correspondiente a la zona seleccionada.

**Captura:**

`./imagenes/11-zona-horaria.png`

### **6.9. Creación del usuario**

El instalador solicitará información para crear la cuenta de usuario.

Se deberán completar los campos correspondientes:

- Nombre del usuario.
- Nombre del equipo.
- Nombre de inicio de sesión.
- Contraseña.

**Motivo:** disponer de una cuenta para iniciar sesión y administrar Ubuntu.

**Resultado esperado:** el instalador acepta los datos y permite continuar.

Las contraseñas no deben aparecer en capturas ni en el repositorio Git.

**Captura:**

`./imagenes/12-creacion-usuario.png`

### **6.10. Revisión antes de modificar el disco**

Parada obligatoria de seguridad

Antes de confirmar la instalación, se debe revisar toda la información presentada por el instalador.

No se debe continuar sin la autorización del docente.

**Lista de comprobación:**

- El disco seleccionado es el disco interno correcto.
- Windows aparece reconocido por el instalador.
- Se conserva la partición de Windows.
- Las particiones de recuperación existentes se conservan.
- El espacio destinado a Ubuntu es adecuado.
- Windows mantiene suficiente espacio disponible.
- No aparece ninguna propuesta de borrado completo.
- La partición EFI existente se conserva sin formatear, si corresponde.
- Se ha comprobado el estado del cifrado.
- La copia de seguridad está realizada y verificada.
- El docente ha revisado la propuesta.

**Si todas las comprobaciones son correctas:**

Se podrá continuar con la autorización del docente.

### **6.11. Confirmación de las operaciones sobre el disco**

Este es el momento en el que se confirman las modificaciones que realizará Ubuntu en el almacenamiento interno.

El instalador puede mostrar un resumen de los cambios que se aplicarán.

Antes de aceptar:

1. Revisar el disco afectado.
2. Revisar las particiones que se crearán o modificarán.
3. Comprobar que Windows no se eliminará.
4. Comprobar que no se propone formatear la partición EFI existente.
5. Confirmar que el espacio asignado es el acordado.
6. Solicitar la autorización final del docente.
7. Confirmar únicamente si todo es correcto.

A partir de este momento, el instalador realizará modificaciones permanentes.

No se puede garantizar que estas operaciones carezcan de riesgo de pérdida de datos.

**Captura:**

`./imagenes/13-resumen-final-instalacion.png`

### **6.12. Si no aparece la opción de instalar junto a Windows**

Puede ocurrir que el instalador no detecte Windows o no permita seleccionar la instalación junto al sistema existente.

En ese caso, se debe detener el procedimiento.

**Datos que se deben registrar:**

| Dato                             | Información            |
| -------------------------------- | ---------------------- |
| Mensaje mostrado                 | Pendiente de registrar |
| Pantalla en la que aparece       | Pendiente de registrar |
| Disco detectado                  | Pendiente de registrar |
| Particiones detectadas           | Pendiente de registrar |
| Estado de BitLocker              | Pendiente de registrar |
| Modo de arranque                 | Pendiente de registrar |
| Estilo de partición              | Pendiente de registrar |
| Posibles mensajes sobre RST/RAID | Pendiente de registrar |

**Comprobaciones que pueden realizarse sin modificar el disco:**

1. Volver a consultar la información del disco en Windows.
2. Revisar el estado de BitLocker.
3. Comprobar el modo de arranque.
4. Comprobar GPT o MBR.
5. Revisar si Ubuntu detecta el disco.
6. Anotar cualquier mensaje relacionado con Intel RST o RAID.

Si aparece un problema relacionado con RST, RAID o AHCI, no se debe modificar el modo del controlador a ciegas.

Ubuntu dispone de documentación específica para estas situaciones, pero los cambios requieren una preparación adecuada de Windows.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://ubuntu.com\&sz=32)

Ubuntu Desktop documentation+1



**No se debe sustituir automáticamente la instalación guiada por un particionado manual.**

Se debe consultar al docente y dejar la práctica pendiente hasta recibir instrucciones.

## **7. Reinicio y validación de ambos sistemas**

### **7.1. Finalización de la instalación**

Cuando el instalador termine, mostrará un mensaje indicando que la instalación ha finalizado y que es necesario reiniciar el equipo.

**Procedimiento:**

1. Esperar a que el instalador complete todas las operaciones.
2. Comprobar que no aparecen errores.
3. Seleccionar la opción de reinicio.
4. Esperar a que el ordenador solicite retirar el medio de instalación.
5. Retirar el pendrive cuando lo indique el sistema.
6. Pulsar Enter si aparece la solicitud correspondiente.

No se debe retirar el pendrive mientras el instalador todavía esté trabajando.

### **7.2. Primer arranque de Ubuntu**

Después del reinicio:

1. Esperar a que aparezca el gestor de arranque.
2. Localizar Ubuntu.
3. Seleccionarlo.
4. Esperar a que cargue el sistema.
5. Iniciar sesión con el usuario creado.

**Resultado esperado:** Ubuntu se inicia desde el disco interno sin necesitar el pendrive.

**Captura:**

`./imagenes/14-ubuntu-desde-disco.png`

### **7.3. Comprobar el arranque de Windows**

Una vez comprobado Ubuntu:

1. Reiniciar el ordenador.
2. Esperar a que aparezca el menú de selección, si está configurado para mostrarse.
3. Seleccionar Windows Boot Manager o la entrada correspondiente a Windows.
4. Esperar a que cargue Windows 10.
5. Iniciar sesión.
6. Comprobar que el escritorio funciona correctamente.

**Resultado esperado:** Windows inicia normalmente desde el disco interno.

**Captura:**

`./imagenes/15-windows-tras-instalacion.png`

### **7.4. Comprobar que Windows conserva sus archivos y aplicaciones**

Se deben realizar comprobaciones para verificar que la instalación anterior continúa funcionando.

1. Abrir el Explorador de archivos.
2. Comprobar que los documentos importantes siguen disponibles.
3. Acceder a las carpetas del usuario.
4. Abrir varias aplicaciones que estaban instaladas antes de la práctica.
5. Comprobar que funcionan correctamente.
6. Comparar los resultados con las comprobaciones iniciales.

No basta con que Windows arranque: también se debe verificar que conserva sus datos y aplicaciones.

### **7.5. Comprobar las particiones después de la instalación**

Desde Windows:

1. Abrir Administración de discos.
2. Localizar el disco interno.
3. Comprobar las particiones existentes.
4. Identificar la partición de Windows.
5. Comprobar las particiones nuevas asociadas a Ubuntu, si aparecen como espacio no reconocido por Windows.
6. Verificar que no se ha eliminado ninguna partición necesaria.

Desde Ubuntu también se puede consultar la información del almacenamiento mediante la aplicación de discos.

No se deben formatear particiones desconocidas.

**Captura:**

`./imagenes/16-estado-final-particiones.png`

### **7.6. Si no aparece el menú de selección**

Que no aparezca el menú de selección no significa necesariamente que alguno de los sistemas haya sido eliminado.

Puede ocurrir que:

- El firmware inicie directamente Windows Boot Manager.
- El gestor de arranque tenga configurado un inicio automático.
- El menú esté oculto.
- La prioridad de arranque del firmware favorezca una entrada concreta.

**Comprobaciones:**

1. Entrar en el menú de arranque del equipo.
2. Comprobar si aparecen Windows Boot Manager y Ubuntu.
3. Seleccionar manualmente cada entrada.
4. Comprobar si ambos sistemas arrancan.
5. Registrar los resultados.

Si alguno de los sistemas no aparece, no se deben modificar las particiones ni reinstalar sistemas operativos sin consultar al docente.

La ausencia de una entrada en el menú no demuestra por sí sola que sus archivos hayan sido eliminados.

## **8. Registro de pruebas del taller**

Este apartado se completará después de realizar la práctica real.

La siguiente tabla constituye la planificación inicial de las pruebas de V1.

No se deben marcar como correctas las pruebas que todavía no se han realizado.

| ID  | Prueba                                             | Resultado esperado                                                     | Resultado observado | Estado    | Evidencia |
| --- | -------------------------------------------------- | ---------------------------------------------------------------------- | ------------------- | --------- | --------- |
| P01 | Arranque inicial de Windows                        | Windows inicia correctamente antes de la práctica.                     | Pendiente           | Pendiente | Pendiente |
| P02 | Arranque del pendrive                              | El equipo inicia YUMI desde el USB.                                    | Pendiente           | Pendiente | Pendiente |
| P03 | Detección del disco y de Windows por el instalador | Ubuntu detecta el almacenamiento y la instalación existente.           | Pendiente           | Pendiente | Pendiente |
| P04 | Disponibilidad de la instalación junto a Windows   | Aparece la opción de instalar Ubuntu junto a Windows.                  | Pendiente           | Pendiente | Pendiente |
| P05 | Arranque de Ubuntu sin pendrive                    | Ubuntu inicia desde el disco interno.                                  | Pendiente           | Pendiente | Pendiente |
| P06 | Arranque de Windows sin pendrive                   | Windows inicia desde el disco interno.                                 | Pendiente           | Pendiente | Pendiente |
| P07 | Conservación de archivos y aplicaciones de Windows | Los datos y las aplicaciones anteriores siguen disponibles.            | Pendiente           | Pendiente | Pendiente |
| P08 | Posibilidad de elegir ambos sistemas               | Se puede acceder a Windows y Ubuntu mediante el mecanismo de arranque. | Pendiente           | Pendiente | Pendiente |

### **8.1. Criterios para completar las pruebas**

Al realizar cada prueba se debe:

1. Identificar la prueba mediante su ID.
2. Ejecutar el procedimiento correspondiente.
3. Observar el resultado real.
4. Compararlo con el resultado esperado.
5. Registrar cualquier diferencia.
6. Incorporar la evidencia correspondiente.
7. Asignar el estado adecuado.

Estados recomendados:

- **Pendiente:** todavía no se ha realizado.
- **Correcta:** se ha realizado y cumple el resultado esperado.
- **Incorrecta:** se ha realizado y no cumple el resultado esperado.
- **Bloqueada:** no se puede realizar por una incidencia.

Esta tabla se completará en V2, después de las pruebas en el taller.

## **9. Incidencias y correcciones de V2**

Este apartado está preparado para documentar los problemas que aparezcan durante la comprobación del manual.

No se registran incidencias ficticias porque todavía no se ha realizado la práctica.

### **9.1. Tabla de incidencias**

| ID  | Paso afectado | Instrucción original de V1 | Problema observado | Corrección aplicada | Resultado de la nueva prueba | Evidencia |
| --- | ------------- | -------------------------- | ------------------ | ------------------- | ---------------------------- | --------- |
| I01 | Pendiente     | Pendiente                  | Pendiente          | Pendiente           | Pendiente                    | Pendiente |
| I02 | Pendiente     | Pendiente                  | Pendiente          | Pendiente           | Pendiente                    | Pendiente |
| I03 | Pendiente     | Pendiente                  | Pendiente          | Pendiente           | Pendiente                    | Pendiente |

### **9.2. Qué debe registrarse**

Durante la prueba se deberán identificar y documentar:

- Instrucciones que no coincidan con las pantallas reales.
- Opciones que tengan nombres diferentes.
- Pasos que falten.
- Instrucciones ambiguas.
- Problemas de detección del disco.
- Errores relacionados con YUMI.
- Problemas de arranque.
- Dificultades relacionadas con BitLocker.
- Diferencias entre el procedimiento descrito y el comportamiento del instalador.

### **9.3. Tratamiento de las incidencias**

Cuando aparezca una incidencia:

1. Detenerse en el paso afectado si puede comprometer la seguridad del equipo.
2. Registrar el mensaje exacto.
3. Tomar una captura si es posible.
4. Consultar al docente.
5. Documentar la solución autorizada.
6. Repetir la prueba cuando sea seguro.
7. Registrar el nuevo resultado.

Si una incidencia impide continuar, se mantendrá como pendiente o bloqueada.

No se debe afirmar que está solucionada hasta que se haya realizado una nueva comprobación.

## **10. Evidencias**

Las evidencias permitirán demostrar qué operaciones se han realizado y cuáles han sido sus resultados.

Todas las capturas deberán obtenerse durante la práctica real.

No se utilizarán imágenes ficticias ni capturas de otros ordenadores como si fueran del equipo del taller.

### **10.1. Lista de capturas necesarias**

| ID  | Captura                                     | Nombre de archivo                  |
| --- | ------------------------------------------- | ---------------------------------- |
| E01 | Estado inicial del disco                    | `01-estado-inicial-disco.png`      |
| E02 | Modo de arranque y estilo de partición      | `02-modo-arranque-particion.png`   |
| E03 | Preparación del USB con YUMI                | `03-preparacion-yumi.png`          |
| E04 | Ubuntu iniciado desde el pendrive           | `04-ubuntu-sesion-prueba.png`      |
| E05 | Selección del idioma                        | `05-idioma-ubuntu.png`             |
| E06 | Configuración del teclado                   | `06-teclado-ubuntu.png`            |
| E07 | Configuración de la red                     | `07-conexion-red.png`              |
| E08 | Opciones de instalación                     | `08-opciones-instalacion.png`      |
| E09 | Instalación junto a Windows                 | `09-instalar-junto-a-windows.png`  |
| E10 | Reparto del espacio                         | `10-reparto-espacio.png`           |
| E11 | Resumen previo a la instalación             | `13-resumen-final-instalacion.png` |
| E12 | Menú de arranque                            | `14-menu-arranque.png`             |
| E13 | Ubuntu iniciado desde el disco              | `14-ubuntu-desde-disco.png`        |
| E14 | Windows iniciado después de instalar Ubuntu | `15-windows-tras-instalacion.png`  |
| E15 | Estado final de las particiones             | `16-estado-final-particiones.png`  |

### **10.2. Organización de las evidencias**

Se recomienda crear la siguiente estructura dentro del repositorio:

```
manual-dual-boot/
│
├── README.md
│
├── manual.md
│
└── imagenes/
    ├── 01-estado-inicial-disco.png
    ├── 02-modo-arranque-particion.png
    ├── 03-preparacion-yumi.png
    ├── 04-ubuntu-sesion-prueba.png
    ├── 05-idioma-ubuntu.png
    ├── 06-teclado-ubuntu.png
    ├── 07-conexion-red.png
    ├── 08-opciones-instalacion.png
    ├── 09-instalar-junto-a-windows.png
    ├── 10-reparto-espacio.png
    ├── 13-resumen-final-instalacion.png
    ├── 14-menu-arranque.png
    ├── 14-ubuntu-desde-disco.png
    ├── 15-windows-tras-instalacion.png
    └── 16-estado-final-particiones.png
```

### **10.3. Protección de la información**

Antes de incorporar las capturas al repositorio, se debe comprobar que no muestran:

- Contraseñas.
- Claves de recuperación de BitLocker.
- Datos personales innecesarios.
- Direcciones de correo personales.
- Información privada de otros usuarios.
- Identificadores que puedan comprometer la seguridad del equipo.

Las capturas deben servir para documentar el procedimiento, no para exponer información confidencial.

## **11. Historial de versiones**

El manual se desarrollará mediante versiones para conservar tanto el contenido inicial generado por IA como las correcciones realizadas después de las pruebas.

### **11.1. Historial**

| Versión                      | Fecha       | Autoría          | Cambios                                         | Estado de validación |
| ---------------------------- | ----------- | ---------------- | ----------------------------------------------- | -------------------- |
| V1_Contenido_generado_por_IA | [Completar] | IA               | Creación del contenido inicial del manual.      | No probado           |
| V2_Manual_corregido          | Pendiente   | Grupo de trabajo | Correcciones basadas en las pruebas del taller. | Pendiente            |

### **11.2. Organización del trabajo con Git**

Se utilizará Git para controlar los cambios realizados en el documento.

El procedimiento recomendado es:

1. Conservar el documento original de V1.
2. Crear una copia de V1 para comenzar V2.
3. Realizar las modificaciones necesarias en la copia.
4. Incorporar las capturas reales.
5. Actualizar las instrucciones que hayan presentado problemas.
6. Registrar los cambios mediante commits.
7. Mantener el historial de modificaciones.

Se recomienda utilizar mensajes de commit descriptivos, por ejemplo:

```
V1: añadir contenido inicial del manual
V2: corregir instrucciones de preparación USB
V2: actualizar comprobaciones del disco
V2: añadir evidencias de la práctica
V2: documentar incidencias del instalador
```

### **11.3. Importancia de conservar V1**

V1 debe mantenerse sin sobrescribir porque representa el contenido inicial generado por IA antes de realizar las pruebas.

V2 permitirá comprobar qué instrucciones eran correctas, cuáles necesitaban cambios y qué problemas aparecieron durante la práctica.

**Importante:** Git controla las versiones de los archivos del repositorio, pero no revierte las modificaciones físicas realizadas en el disco del ordenador.

Por ejemplo, recuperar una versión anterior del archivo `manual.md` no restaura automáticamente las particiones originales ni recupera los datos eliminados durante una instalación.

## **12. Conclusiones para presentar a los compañeros**

Este apartado se completará después de realizar la práctica y revisar las instrucciones del manual.

No se deben redactar conclusiones definitivas antes de comprobar el procedimiento en el ordenador del taller.

### **12.1. Preguntas de valoración**

**Sobre el manual inicial:**

1. ¿Se pudo seguir el manual inicial de V1?
2. ¿Qué instrucciones eran correctas?
3. ¿Qué pasos resultaron más sencillos?
4. ¿Qué instrucciones fueron difíciles de comprender?
5. ¿Faltaba alguna comprobación importante?

**Sobre las incidencias:**

6. ¿Qué errores, omisiones o ambigüedades aparecieron?
7. ¿Qué problemas surgieron durante la preparación del USB?
8. ¿Se detectó correctamente Windows desde el instalador?
9. ¿Qué cambios se introdujeron en V2?

**Sobre el resultado de la instalación:**

10. ¿Arrancan correctamente los dos sistemas operativos?
11. ¿Se han conservado los archivos y las aplicaciones de Windows?
12. ¿Se puede elegir entre Windows y Ubuntu?
13. ¿Se ha conservado correctamente la distribución de las particiones?
14. ¿Qué queda pendiente de comprobar o corregir?

**Valoración final:**

15. ¿Recomendaríais este manual a otro equipo de alumnos? ¿Por qué?
16. ¿Qué mejoraríais para facilitar la instalación a otros compañeros?

### **12.2. Conclusión final del grupo**

**Conclusión pendiente de completar después de la práctica:**

[El grupo redactará aquí una valoración del procedimiento, las dificultades encontradas, las correcciones introducidas en V2 y el resultado final de la instalación.]

## **13. Fuentes consultadas**

Se han utilizado fuentes oficiales de Ubuntu, Microsoft y YUMI para elaborar las instrucciones iniciales.

Las fuentes se organizan según el apartado del manual al que sirven de referencia.

### **13.1. Ubuntu**

**1. Instalación de Ubuntu Desktop 24.04 LTS**

Fuente utilizada para los pasos de instalación, configuración inicial, selección del tipo de instalación y distribución del espacio.

[Documentación oficial: Install Ubuntu Desktop 24.04](https://ubuntu.com/desktop/docs/en/24.04/tutorial/install-ubuntu-desktop/?utm_source=chatgpt.com).

**2. Versiones oficiales de Ubuntu 24.04**

Fuente utilizada para localizar la imagen ISO correspondiente a Ubuntu Desktop 24.04 LTS.

[Ubuntu 24.04 LTS - Official Releases](https://releases.ubuntu.com/24.04/?utm_source=chatgpt.com).

**3. BitLocker durante la instalación de Ubuntu**

Fuente utilizada para documentar las limitaciones que puede provocar el cifrado de Windows.

[BitLocker during Ubuntu installation](https://ubuntu.com/desktop/docs/en/24.04/reference/bitlocker-during-ubuntu-installation/?utm_source=chatgpt.com).

**4. Desactivar BitLocker en Windows**

Fuente utilizada para diferenciar la desactivación del cifrado y la preparación necesaria para instalar Ubuntu junto a Windows.

[Turn off BitLocker in Windows](https://ubuntu.com/desktop/docs/en/24.04/how-to/turn-off-bitlocker-in-windows/?utm_source=chatgpt.com).

**5. Reconfigurar Windows para utilizar AHCI**

Fuente de referencia para situaciones en las que el instalador detecta Intel RST.

[Reconfigure Windows to use AHCI](https://ubuntu.com/desktop/docs/en/24.04/how-to/reconfigure-windows-to-use-ahci/?utm_source=chatgpt.com).

### **13.2. Microsoft**

**6. Información del sistema de Windows**

Fuente utilizada para consultar información del equipo mediante MSINFO32.

[Descripción de la herramienta Información del sistema](https://support.microsoft.com/es-es/windows/experience/description-of-microsoft-system-information-msinfo32-exe-tool?utm_source=chatgpt.com).

**7. Estilos de partición GPT y MBR**

Fuente utilizada para comprender las diferencias entre ambos estilos de partición.

[Conversión de un disco a un esquema GPT o MBR](https://learn.microsoft.com/es-es/windows-server/storage/disk-management/change-disk-partition-scheme?utm_source=chatgpt.com).

**8. Claves de recuperación de BitLocker**

Fuente utilizada para documentar la importancia de conservar la clave de recuperación.

[Buscar la clave de recuperación de BitLocker](https://support.microsoft.com/es-es/windows/security/encryption/find-your-bitlocker-recovery-key?utm_source=chatgpt.com).

**9. Inicio rápido de Windows**

Fuente utilizada para comprender el funcionamiento del apagado híbrido y del inicio rápido.

[Fast Startup en Windows](https://learn.microsoft.com/es-es/troubleshoot/windows-client/setup-upgrade-and-drivers/fast-startup-causes-system-hibernation-shutdown-fail?utm_source=chatgpt.com).

### **13.3. YUMI**

**10. Página oficial de YUMI exFAT**

Fuente utilizada para conocer el funcionamiento de YUMI, la preparación del USB y la incorporación de imágenes ISO.

[YUMI exFAT - Official Website](https://yumiusb.com/yumi-exfat/?utm_source=chatgpt.com).

La página oficial identifica la versión 1.0.4.4 y describe su procedimiento de preparación y almacenamiento de imágenes.

### **13.4. Consideraciones sobre las fuentes**

Las instrucciones de este manual se han elaborado tomando como referencia la documentación oficial disponible durante la preparación de V1.

Sin embargo, la documentación no sustituye las comprobaciones reales del ordenador del taller.

Los nombres de las opciones, las pantallas y el comportamiento del instalador deberán contrastarse durante la práctica.

Las diferencias encontradas se documentarán en el apartado de incidencias y se incorporarán a V2.

FIN DEL DOCUMENTO V1 · CONTENIDO GENERADO POR IA · PENDIENTE DE VALIDACIÓN EN EL TALLER


## Ficha del documento

| Campo | Información |
|---|---|
| Versión de la actividad | V1_Contenido_generado_por_IA |
| Estado | Borrador generado por IA; pendiente de revisión y prueba |
| Equipo responsable | Grupo 3 |
| Integrantes | Óscar, Nicolás, Nabil y Adam |
| Modelo de IA y versión | ChatGPT – GPT-6 |
| Fecha de generación | 17/12/2026 |
| Sistema existente | Windows 10; edición y compilación pendientes |
| Sistema que se instalará | Ubuntu 24.04 LTS |
| Herramienta USB | YUMI exFAT 1.0.4.4 |
| Equipo del taller | Pendiente de comprobar |
| Disco interno | 250 GB; espacio disponible pendiente de comprobar |


## Revisión inicial del equipo

### 1. Estado actual de la preparación

En la revisión inicial del trabajo, el Grupo 3 ha comprobado el siguiente estado:

| Elemento | Estado actual |
|---|---|
| Ordenador del taller | Todavía no se ha comprobado. |
| Pendrive | USB preparado con YUMI exFAT. |
| Capacidad del pendrive | Desconocida; pendiente de comprobar. |
| ISO de Ubuntu | Ubuntu 24.04 LTS descargada. |
| Arranque del USB | Pendiente de probar. |
| Instalación de Ubuntu | Pendiente de realizar. |

### 2. Comprobaciones pendientes

Antes de comenzar la instalación, será necesario:

1. Comprobar que Windows 10 inicia correctamente.
2. Revisar el espacio disponible y las particiones del disco interno.
3. Comprobar el modo de arranque del equipo (UEFI o BIOS).
4. Revisar si el disco tiene cifrado activado.
5. Comprobar la capacidad y el contenido del pendrive preparado con YUMI.
6. Arrancar desde el USB y comprobar que Ubuntu permite iniciar en modo de prueba.

### 3. Observaciones iniciales

- El pendrive ya está preparado con YUMI, pero todavía no se ha comprobado que arranque correctamente.
- La ISO de Ubuntu 24.04 LTS ya está descargada.
- No se dispone todavía de información sobre el espacio libre, las particiones ni la configuración del ordenador del taller.
- La capacidad del pendrive está pendiente de identificar.
- No se ha realizado ninguna instalación ni modificación en el disco interno.

### 4. Conclusión de la revisión

El Grupo 3 dispone de la ISO de Ubuntu 24.04 LTS y ha preparado el pendrive mediante YUMI. Sin embargo, todavía es necesario comprobar el ordenador del taller y verificar el funcionamiento del USB antes de continuar.

Estado de V1: Manual revisado inicialmente, con la preparación del USB y la descarga de Ubuntu realizadas, pero pendiente de validación mediante pruebas en el equipo real.