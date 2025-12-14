# OmniRobot

OmniRobot es un proyecto para desarrollar una plataforma robótica omnidireccional (nombre temporal). Esta wiki documenta la arquitectura, instalación, uso, desarrollo y contribución al proyecto.

# Instalación

Esta página describe cómo preparar el entorno para ejecutar OmniRobot.

Requisitos previos (hardware y software)
- Sistema operativo recomendado: Ubuntu 20.04 / 22.04 LTS (o macOS para desarrollo local, Windows con WSL)
- Kernel y permisos: asegurarse de permisos para puerto serie / USB (p.ej. agregar usuario a grupo `dialout`)
- Dependencias de sistema:
  - build-essential, cmake, git, python3, python3-venv (ajustar según lenguaje)
- Dependencias de hardware:
  - Controlador motor: TODO: modelo y drivers
  - Sensores: TODO: tipos (LIDAR, IMU, cámaras)
- Requisitos de ROS (si aplica): ROS Noetic / Humble — instalar siguiendo docs oficiales

Instalación paso a paso (ejemplo genérico)
1. Clonar el repositorio:
   ```bash
   git clone https://github.com/GioSunrider/OmniRobot.git
   cd OmniRobot
   ```
2. Crear entorno virtual (Python):
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```
3. Compilar componentes nativos (si aplica):
   ```bash
   mkdir build && cd build
   cmake ..
   make -j$(nproc)
   ```
4. Configurar variables de entorno:
   ```bash
   export OMNI_CONFIG_PATH=/ruta/a/config.yaml
   ```
5. Conectar hardware:
   - Conectar controladora a puerto USB.
   - Verificar conexión (ejemplo):
     ```bash
     ls /dev/ttyUSB*
     dmesg | tail
     ```

Nota: Ajusta los comandos anteriores según las dependencias reales del proyecto. Añade enlaces a instaladores oficiales cuando sea necesario.