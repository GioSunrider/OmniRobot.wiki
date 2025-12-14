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

# Guía de inicio rápido

Esta guía te lleva desde cero hasta mover el robot en modo simulado o real en pocos pasos.

1. Preparar el entorno
   - Sigue la página de Instalación.

2. Ejecutar en simulación (si existe soporte)
   - Iniciar simulador (ejemplo con Gazebo/ROS):
     ```bash
     roslaunch omni_robot_gazebo sim.launch
     ```
   - Ejecutar nodo de control básico:
     ```bash
     rosrun omni_robot_control teleop_node.py
     ```

3. Ejecutar en hardware
   - Asegúrate de que la controladora está conectada y que tienes los permisos.
   - Iniciar el daemon de hardware:
     ```bash
     ./bin/omni_hardware_daemon --config config/hardware.yaml
     ```
   - Enviar comando de movimiento de prueba:
     ```bash
     python3 tools/send_velocity.py --vx 0.1 --vy 0 --omega 0
     ```

4. Verificación
   - Ver logs:
     ```bash
     tail -f logs/omni.log
     ```
   - Mostrar estado de sensores:
     ```bash
     python3 tools/read_sensors.py
     ```

Si encuentras errores, consulta la página de Resolución de problemas.

# Uso

Descripción de las funcionalidades principales y cómo utilizarlas.

Comandos disponibles
- omni start — Inicia los procesos principales del robot.
- omni stop — Detiene todos los procesos de control y seguridad.
- omni status — Muestra estado de motores, sensores y conexiones.

Ejemplo: mover el robot por teleoperación
```bash
# Abrir teleop
python3 tools/teleop.py
# Pulsar teclas para mover (WASD) — ver ayuda de teleop.py
```

Modo programación (API local)
- Importar librería:
  ```python
  from omni_robot import Robot

  r = Robot(config_path="config/default.yaml")
  r.connect()
  r.set_velocity(vx=0.1, vy=0.0, omega=0.0)
  r.disconnect()
  ```

Consejos de seguridad
- Siempre activar estop antes de manipular hardware.
- Comprobar frenos y cables.
- Limitar velocidad en pruebas iniciales.

# Arquitectura del sistema

Resumen de alto nivel de los componentes del sistema y sus interacciones.

Componentes principales
- Controlador de bajo nivel (firmware/microcontrolador)
  - Responsable de la lectura de sensores y control de motores.
- Daemon de hardware (PC embarcado)
  - Traduce comandos de alto nivel a comandos del controlador.
- Nodo de navegación / control (algoritmos de alto nivel)
  - Planificación de trayectorias, control cinemático omnidireccional.
- Interfaces:
  - API local (sockets / gRPC / serial)
  - Interfaces ROS (publicadores/subscriptores)
  - UI/Teleop (web o CLI)

Diagramas sugeridos
- Diagrama de componentes (incluir imagen)
- Diagrama de flujo de datos (sensores -> controlador -> planificador -> actuadores)
- Esquema eléctrico básico (controladora, alimentación, motores)

Estructura del repositorio
- /src — código fuente principal
- /firmware — código para microcontroladores
- /config — archivos de configuración (robot, controladores, calibración)
- /docs — documentación adicional / manuales
- /tools — scripts útiles para pruebas y mantenimiento

# API y protocolo de comunicación

Describe las interfaces para controlar el robot programáticamente.

API local (ejemplos)
- Conexión:
  - connect(host, port) -> establece conexión con el daemon de hardware
- Comandos:
  - set_velocity(vx, vy, omega)
  - set_pose(x, y, theta)
  - get_state() -> retorna posición, velocidades, estados sensores
- Eventos y callbacks:
  - on_sensor_update(callback)
  - on_estop(callback)

Ejemplo en Python
```python
from omni_robot.client import OmniClient

c = OmniClient("192.168.1.10", 9000)
c.connect()
state = c.get_state()
print(state)
c.set_velocity(0.2, 0.0, 0.0)
c.disconnect()
```

Protocolos soportados
- Serial / UART: puerto /dev/ttyUSB0, velocidad 115200
- TCP/IP: host:puerto
- ROS topics: /omni/cmd_vel, /omni/odometry

Formato de mensajes (ejemplo JSON sobre TCP)
- Comando set_velocity:
  ```json
  {
    "type": "set_velocity",
    "vx": 0.1,
    "vy": 0.0,
    "omega": 0.0
  }
  ```
- Respuesta de estado:
  ```json
  {
    "type": "state",
    "pose": {"x":0.0,"y":0.0,"theta":0.0},
    "battery": 12.4
  }
  ```

Seguridad y autenticación
- Si expones sockets en red, usar TLS o red interna protegida.
- Implementar autenticación mínima (token) para evitar accesos no autorizados.

# Desarrollo

Guía para configurar el entorno de desarrollo, flujo de trabajo y buenas prácticas.

Ramas y flujo de trabajo
- main / master: versión estable
- develop: integración y pruebas
- feature/*: para nuevas funcionalidades
- hotfix/*: correcciones críticas

Configuración local
1. Clonar y crear entorno:
   ```bash
   git clone https://github.com/GioSunrider/OmniRobot.git
   cd OmniRobot
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements-dev.txt
   ```
2. Pre-commit y linters:
   - Configura pre-commit:
     ```bash
     pip install pre-commit
     pre-commit install
     ```
   - Ejecutar linters:
     ```bash
     flake8
     black --check .
     ```

Tests y CI
- Ejecutar tests:
  ```bash
  pytest tests/
  ```
- Recomendación: integrar con GitHub Actions para pruebas en push y PR.

Hardware-in-the-loop (HITL)
- Mantén una rama/entorno separado para pruebas con hardware.
- Scripts de CI no deberían tocar hardware físico.

Documentación del código
- Seguir convenciones de docstring (Google o NumPy style).
- Mantener README en cada submódulo con propósito y cómo usarlo.

# Pruebas

Estrategia de pruebas y ejemplos para ejecutar suites automatizadas y pruebas de integración.

Tipos de pruebas
- Unitarias: lógica pura, sin hardware.
- Integración: comunicación entre módulos de software.
- End-to-end: pruebas con simulación.
- Hardware-in-the-loop: pruebas reales con control de seguridad.

Ejecutar tests unitarios
```bash
pytest tests/unit
```

Ejecutar pruebas de integración
```bash
pytest tests/integration --env=sim
```

Métricas y cobertura
- Usar coverage.py y generar reporte:
  ```bash
  coverage run -m pytest
  coverage html
  ```
- Objetivo de cobertura: TODO: % objetivo (p.ej. 80%)

Tests en CI
- Incluir jobs para:
  - instalar dependencias
  - ejecutar linters
  - ejecutar tests unitarios/integración
  - publicar artefactos de build

# Contribuir

Gracias por querer contribuir a OmniRobot. Aquí tienes cómo hacerlo.

Primeros pasos
1. Fork del repositorio y clona tu fork.
2. Crea una rama con nombre descriptivo:
   ```bash
   git checkout -b feature/nombre-de-la-funcionalidad
   ```

Guía de contribución
- Abre issues antes de implementar grandes cambios para discutir diseño.
- Sigue el estilo de código y linters del proyecto.
- Escribe tests para nuevas funcionalidades o para errores corregidos.
- Empuja commits limpios y con mensajes descriptivos.

Pull requests
- Dirige PRs contra la rama develop (o main si se especifica).
- Incluye descripción del cambio, cómo probarlo y screenshots/logs si aplica.
- Referencia issues relacionados: "Fixes #123"

Código de conducta
- Añade un Code of Conduct si todavía no existe y sigue normas básicas de respeto y colaboración.

Plantilla de PR (sugerida)
- Título: tipo: breve descripción
- Descripción:
  - Qué hace este PR
  - Por qué es necesario
  - Cómo probar
  - Checklist (tests, docs, linter)

# Roadmap

Plan de evolución del proyecto (cronograma y características previstas).

Prioridades a corto plazo (1-3 meses)
- Estabilizar controladores de motor
- Tests de integración con sensores
- Documentación de instalación completa

Prioridades a medio plazo (3-9 meses)
- Soporte para múltiples plataformas de hardware
- Mejoras en la navegación y evasión de obstáculos
- Creación de UI web para teleoperación

Ideas a largo plazo
- SDK para terceros
- Integración con servicios de visión por IA
- Soporte para múltiples robots (fleet management)

Cómo ayudar
- Revisa issues etiquetados con "help wanted" o "good first issue".
- Propón mejoras y vota en discusiones para priorización.

# FAQ

Preguntas frecuentes.

P: ¿Cómo conecto la controladora?
R: Conecta por USB y verifica /dev/ttyUSB* o COMx. Actualiza permisos si es necesario.

P: ¿Por qué el robot no se mueve?
R: Comprueba:
- Estado del estop
- Alimentación de motores
- Logs del daemon (logs/omni.log)
- Parámetros de seguridad (limitadores de velocidad)

P: ¿Cómo restauro la configuración por defecto?
R: Copia el archivo de configuración por defecto:
```bash
cp config/default.yaml config/local.yaml
```

P: ¿Dónde informo bugs?
R: Abre un issue en el repositorio con título, pasos para reproducir, logs y configuración.

# Resolución de problemas

Guía para diagnosticar problemas comunes.

No se detecta la controladora
- Verificar cables y alimentación.
- Ejecutar:
  ```bash
  dmesg | grep tty
  ls -l /dev/ttyUSB*
  ```
- Revisar permisos (agregar usuario a `dialout`):
  ```bash
  sudo usermod -a -G dialout $USER
  ```

Errores de comunicación TCP
- Comprobar que el puerto está escuchando:
  ```bash
  ss -ltnp | grep 9000
  ```
- Asegurar firewall/ufw permite la comunicación.

Errores de calibración de sensores
- Ejecutar script de calibración:
  ```bash
  python3 tools/calibrate_imu.py --device /dev/ttyUSB0
  ```
- Verificar versiones de firmware y coincidencia con el cliente.

Logs y debugging
- Habilita modo verbose:
  ```bash
  export OMNI_LOG_LEVEL=DEBUG
  ./bin/omni_hardware_daemon --config config/hardware.yaml
  ```
- Enviar logs al issue para soporte remoto.

# Licencia

This robot is licensed under a [Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/). Please read the LICENSE files for more details.

Este robot tiene una licencia [Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/). Por favor, lea los ficheros LICENSE para más detalles