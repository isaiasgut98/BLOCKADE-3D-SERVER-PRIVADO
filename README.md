# BLOCKADE-3D-SERVER-PRIVADO

# 🎮 Servidor Local de Juego con Python 3

Tutorial para instalar, configurar y ejecutar un servidor local de videojuegos utilizando Python 3 en Linux.

## 📋 Requisitos

- Linux Ubuntu o distribución compatible.
- Python 3.
- Navegador web (Chrome o Firefox).
- Archivos del juego.
- Archivo `api_server41.py`.

## 🐍 1. Comprobar Python

Abre una terminal y ejecuta:

```bash
python3 --version
```

Si Python no está instalado:

```bash
sudo apt update
sudo apt install python3
```

## 📁 2. Preparar el proyecto

Organiza los archivos del juego dentro de una carpeta llamada `juego`.

Ejemplo:

```text
juego/
├── api_server41.py
├── index.html
├── playgama-bridge.js
├── data.bin
├── ClassicBundles/
├── capturas/
├── maps/
├── respuestas/
└── webgl/
```

## 💻 3. Entrar en la carpeta

```bash
cd ~/Descargas/juego
```

Comprobar los archivos:

```bash
ls -la
```

## ⚙️ 4. Configurar la ruta del juego

El servidor permite indicar la carpeta donde están los archivos.

Para utilizar la carpeta actual, ejecuta:

```bash
python3 api_server41.py . 8080
```

El punto `.` representa la carpeta actual.

También puedes indicar una ruta completa:

```bash
python3 api_server41.py "/home/USUARIO/Descargas/juego" 8080
```

Sustituye `USUARIO` por el nombre de usuario de tu sistema.

## 🚀 5. Iniciar el servidor

Desde la carpeta del proyecto:

```bash
python3 api_server41.py . 8080
```

Si funciona correctamente, aparecerá un mensaje indicando la carpeta utilizada y la dirección local.

## 🌐 6. Abrir el juego

Abre Chrome o Firefox y visita:

http://127.0.0.1:8080

El navegador cargará los archivos servidos desde la carpeta del proyecto.

## 🔧 7. Solucionar errores frecuentes

### Error: No existe la carpeta

Comprueba que estás dentro de la carpeta correcta:

```bash
pwd
ls -la
```

Inicia el servidor indicando la carpeta actual:

```bash
python3 api_server41.py . 8080
```

### Error: Address already in use

Significa que otro programa está utilizando el puerto.

Comprueba quién lo utiliza:

```bash
sudo lsof -i :8000
```

Puedes utilizar otro puerto, por ejemplo:

```bash
python3 api_server41.py . 8080
```

No es necesario detener otros servicios.

### Error: Python no encontrado

Instala Python 3:

```bash
sudo apt update
sudo apt install python3
```

### El navegador no carga el juego

Comprueba que existe el archivo principal:

```bash
ls -l index.html
```

Comprueba que el servidor está respondiendo:

```bash
curl -I http://127.0.0.1:8080
```

## 🛑 8. Detener el servidor

Para detener el servidor, vuelve a la terminal donde está ejecutándose y presiona:

```text
CTRL + C
```

## 📌 9. Resumen de comandos

| Acción | Comando |
|---|---|
| Entrar en la carpeta | `cd ~/Descargas/juego` |
| Ver archivos | `ls -la` |
| Comprobar Python | `python3 --version` |
| Iniciar servidor | `python3 api_server41.py . 8080` |
| Comprobar servidor | `curl -I http://127.0.0.1:8080` |
| Detener servidor | `CTRL + C` |

## 📂 10. Estructura recomendada de GitHub

```text
juego-servidor-python/
├── README.md
├── api_server41.py
├── requirements.txt
└── .gitignore
```

## 🔒 11. Seguridad y distribución

Antes de publicar el proyecto:

- No compartas contraseñas ni tokens.
- No publiques información personal.
- Revisa los archivos de registro y capturas.
- Comprueba las licencias de los recursos del juego.
- No distribuyas archivos protegidos sin autorización.

## 👨‍💻 Créditos

Proyecto de servidor local desarrollado en Python 3.

Documentación de instalación y configuración para Linux.

Este tutorial tiene fines educativos y de experimentación.

CREATE BY ISAIASGUT98
