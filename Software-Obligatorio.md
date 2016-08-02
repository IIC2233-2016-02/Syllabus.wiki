> Basado en el tutorial para IIC2233 (semestre 2015-2) por Patricio López Juri ([@mrpatiwi](https://github.com/mrpatiwi))

> Cualquier duda sobre instalación, abre una [**issue en el foro**](../issues/new?labels=Setup&body=-%20**Sistema%20Operativo%3A**%0A-%20**Programa%20a%20instalar%3A**%0A%0A-%20Foto%20del%20error%3A%0A%0A-%20Descripci%C3%B3n%20del%20problema%3A)

Ante cualquier error/duda que tengas **¡no dudes en avisarnos a través del foro!** 

Una vez que termines las instalaciones recuerda revisar que puedes usar los programas desde consola y que la versión de Python es la correcta: `3.5.x`

Puedes verificar la versión de python con los siguientes comandos:

```
python -V
```

```
python3 -V
```

## [Git](https://git-scm.com/)

Git es un sistema distribuido de **control de versiones**, pero no te preocupes ahora. Durante la primera semana de clases tendremos una ayudantía de Git y aprenderás qué es, para qué sirve y cómo usarlo. Por ahora: a instalar!

### Windows 

Puedes descargar el instalador directamente desde la página de [Git](https://git-scm.com/).

### Linux

Es posible que ya esté instalado, pero por si acaso...

* Si tienes una distribución Debian-*Like*:
```
sudo apt-get install git
```
* Si tienes una distribución Arch-*Like*:
```
sudo pacman -S git
```

### Mac OSX

Viene instalado por defecto :grin:

### Configuración de Git
```
# [OPCIONAL] Para evitar ingresar nuestros datos una y otra vez...
git config --global user.name "NOMBRE APELLIDO"
git config --global user.email correo@foo.com

# Habilitamos los colores
git config --global color.ui auto
```


## [Python 3.5.x](https://www.python.org/)

Recomendamos **remover la versión de Python usada en Introducción a la Programación**. En este curso usaremos Python 3.5 :snake:

### Windows

Otra vez, confiaremos en [el instalador que nos ofrece Python en su página](https://www.python.org/downloads/release/python-352/)

Instalaremos algunas de las librerías que usaremos en el curso
```
pip install --upgrade simpy
pip install -i https://pypi.binstar.org/carlkl/simple numpy
pip install --upgrade matplotlib
```

### Linux

Nuevamente, es posible que ya tengas Python instalado, pero por si acaso...

* Si tienes una distribución Debian-Like:
```
sudo apt-get install python3 python3-pip
```
* Si tienes una distribución Arch-Like:
```
sudo pacman -S python python-pip
```
* Si eres usuario de Ubuntu:
```
sudo apt-get install libfreetype6-dev libxft-dev
```
Instalaremos algunas de las librerías que usaremos en el curso
```
sudo pip3 install --upgrade simpy
sudo pip3 install --upgrade numpy
sudo pip3 install --upgrade matplotlib
```

### Mac OSX

Para evitar problemas de versiones usemos [el instalador que nos ofrece Python en su página](https://www.python.org/downloads/release/python-352/)

Instalaremos algunas de las librerías que usaremos en el curso
```
pip3 install --upgrade simpy
pip3 install --upgrade numpy
pip3 install --upgrade matplotlib
```

## [PyQt4](http://pyqt.sourceforge.net/Docs/PyQt4/)

Llegado el momento, te pediremos usar y desarrollar interfaces gráficas, para lo que usaremos esta librería.

## Windows

Para instalar PyQt4 en Windows ve a [esta sección de esta página](http://www.lfd.uci.edu/~gohlke/pythonlibs/#pyqt4) y descarga la versión que necesitas. Como estamos trabajando en Python 3.5 necesitarás `PyQt4-4.11.4-cp35-none-win32.whl
` (32 bits) o `PyQt4-4.11.4-cp35-none-win_amd64.whl` (64 bits). Una vez que descargues completamente el archivo usa `pip install` sobre la ruta al archivo que acabas de descargar:

```
pip install C:/.../PyQt4-4.11.4-cp35-none-win_amd64.whl
```


## Linux

* Si tienes una distribución Debian-Like
```
sudo apt-get install python3-pyqt4
```
* Si tienes una distribución Arch-Like
```
sudo pacman -S python-pyqt4
```

## Mac OSX

Brew nos dará una mano (el archivo es pesado y toma un tiempo en instalarse):

```
brew install pyqt --with-python3
```

## Configuración de PyQt4

Solo tenemos que revisar que podamos importarlo para verificar que se instaló correctamente:

```python
import PyQt4
```