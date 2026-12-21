# botonera_plugins

Pluings para la aplicación botonera.

<https://github.com/rodrigo-fernandez/botonera>

## Pluings

* **wildfly_deployments**
	
	*Abre el explorador de windows en la carpeta de deploy de wildfly.*
	
* **a_dodeploy**
	
	*Cambia **proyecto**.war.<deployed|fail> a **proyecto**.war.dodeploy*
	
* **calendario**
	
	*Prueba uso de calendario.*
	
* **copiar_a_portapapeles**

	*Copia el contenido del campo estado de la botonera.*
	
* **deployador**
	
	*Copia el war generado en un proyecto y lo copia en la carpeta de deploy de wildfly, cambia o genera el archivo **proyecto**.war.dodeploy*
	
* **generar_url_app**

	*Genera la url para acceder a una aplicación teniendo en cuenta el ambiente al que se quiere ingresar.*
	
* **get_hoy**

	*Genera la fecha de hoy en formato YYYYMMDD y la copia en el campo estado.*
	
* **ip_hoy**
	
	*Copia en el campo estado la ip actual de la máquina.*
	
* **limpiar_deploy**
	
	*Elimina los war en la carpeta deploy del servidor Jboss.*
	
* **limpiar_deployments**
	
	*Elimina los war en la carpeta deploy del servidor Wildfly.*
	
* **limpiar_estado**

	*Elimina el contenido del campo estado.*
	
* **limpiar_logs**

	*Vacía los archivos server.log, boot.log del servidor Wildfly y de Jboss (agrega 2 botones)*
	
* **manipulador_cadenas**

	*Permite hacer acciones sobre una cadena que se ingresa.*
	
* **nombre_branch**

	*Genera un nombre de branch con el formato *Usuario*<fecha_formato_YYYYMMDD> y lo copia en el campo estado.*
	
* **nombre_tag**

	*Genera el nombre de un tag con formato TAG_PROYECTO_VVERSIONRELEASE_FECHA_VERSIONPOM*
	
* **nombre_war**
	
	*Genera el nombre del war a deployar en Wildfly indicando la versión del pom, por ejemplo: Proyecto-1.2.3.war*
	
* **preparar_deploy**

	*Genera una carpeta con nombre fecha de hoy en formato YYYYMMDD en la carpeta del proyecto a deployarse, dentro de esta carpeta se genera un txt con el tag y el nombre del war en cuestión.*

## Reporte de puesta en marcha de Botonera

### Objetivo

Preparar el proyecto para ejecutarse con un entorno virtual de Python, instalar sus dependencias y resolver los problemas encontrados durante el arranque y uso de los plugins.

### Entorno utilizado

- Sistema: Debian/Ubuntu Linux.
- Python disponible: `Python 3.10.12`.
- Entorno virtual: `.venv/`.
- La versión de Python del sistema no fue reemplazada.

Aunque `main.pyw` contiene la indicación `#! python312`, la aplicación se ejecutó con Python 3.10.12. Esa línea no obliga al programa a utilizar Python 3.12 cuando se inicia explícitamente con `python main.pyw`.

### Creación del entorno virtual

Al ejecutar inicialmente:

```bash
python3 -m venv .venv
```

faltaba el módulo `ensurepip`. En Debian/Ubuntu se solucionó instalando el paquete del sistema:

```bash
sudo apt update
sudo apt install python3.10-venv
```

Después se eliminó el entorno incompleto y se creó nuevamente:

```bash
rm -rf .venv
python3 -m venv .venv
```

El directorio `.venv` está excluido por `.gitignore` y no debe versionarse.

### Activación e instalación de dependencias Python

Desde la raíz del proyecto:

```bash
cd /home/rodrigofernandez/artear/git/botonera
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install PySide6
python -m pip install pyperclip
```

Las dependencias externas detectadas en el código son:

- `PySide6`: interfaz gráfica.
- `pyperclip`: acceso al portapapeles usado por los plugins de copiar al portapapeles y limpiar estado.

Para registrar las versiones instaladas y poder reproducir el entorno:

```bash
python -m pip freeze > requirements.txt
```

### Soporte del portapapeles en Linux

`pyperclip` quedó instalado, pero inicialmente no encontró un mecanismo del sistema para copiar texto. El problema se resolvió instalando `xclip`:

```bash
sudo apt install xclip
```

En una sesión Wayland podría ser necesario usar en su lugar:

```bash
sudo apt install wl-clipboard
```

### Correcciones de sintaxis en plugins

La aplicación no podía cargar los plugins debido a dos `f-string` con comillas anidadas incorrectamente. Se corrigieron los siguientes archivos:

- `plugins/generar_url_app/generarUrlApp.py`
- `plugins/wildfly_deployments/wildflyDeployments.py`

El patrón utilizado fue guardar primero el valor del contexto en una variable y luego interpolar esa variable en el `f-string`. Esto evita conflictos entre las comillas del `f-string` y las comillas utilizadas para acceder al diccionario.

### Verificaciones

Para comprobar que PySide6 está disponible:

```bash
python -c "from PySide6.QtWidgets import QApplication; print('PySide6 OK')"
```

Para comprobar que `pyperclip` está disponible:

```bash
python -c "import pyperclip; print('pyperclip OK')"
```

Para verificar la sintaxis de los módulos del proyecto:

```bash
python -m compileall -q base plugins main.pyw
```

### Ejecución normal

Cada vez que se abra una terminal nueva:

```bash
cd /home/rodrigofernandez/artear/git/botonera
source .venv/bin/activate
python main.pyw
```

### Script de ejecución

Se creó `botonera.sh`. El script localiza el directorio del proyecto, activa automáticamente `.venv` y ejecuta `main.pyw`. También permite pasar argumentos a la aplicación.

Para iniciar la aplicación:

```bash
./botonera.sh
```

Si no se especifica `--config`, la aplicación utiliza automáticamente el archivo:

```text
config/.botonera
```

Para utilizar una configuración alternativa:

```bash
./botonera.sh --config /ruta/a/mi/configuracion
```

Conviene conservar `requirements.txt` en el repositorio, pero no incluir `.venv/`.

### Integración en el menú de aplicaciones

Para agregar Botonera como una aplicación más del sistema, se creó un lanzador `.desktop` en el perfil del usuario:

```text
~/.local/share/applications/botonera.desktop
```

El contenido utilizado es:

```ini
[Desktop Entry]
Version=1.0
Type=Application
Name=Botonera
Comment=Aplicación de botones y herramientas
Exec=/home/rodrigofernandez/artear/git/botonera/botonera.sh
Path=/home/rodrigofernandez/artear/git/botonera
Icon=/home/rodrigofernandez/artear/git/botonera/config/iconos/navaja_suiza.svg
Terminal=false
Categories=Utility;
StartupNotify=true
```

Para habilitar el lanzador:

```bash
chmod +x ~/.local/share/applications/botonera.desktop
```

Botonera queda disponible en el menú de aplicaciones del entorno gráfico y utiliza `config/.botonera` cuando se inicia sin argumentos.
