# Sistema de Monitoreo de Crecidas de Ríos - IoT

![Estado: En desarrollo](https://img.shields.io/badge/Estado-En%20Desarrollo-yellow)
![Versión](https://img.shields.io/badge/Versión-1.0.0-blue)
![ESP32](https://img.shields.io/badge/ESP32-Compatible-green)

![imagen_inicio](https://img.freepik.com/free-vector/raining-forest_1308-27711.jpg)

## 📝 **Resumen General**

Este proyecto implementa un sistema IoT para el monitoreo y detección temprana de crecidas en ríos, con notificación in situ y a través de un dashboard web.Para esto se creó un prototipo funcional, que a través del uso de una ESP-32 actuaria como microcontrolador central con un sistema embebido, junto a sensores tales tomo el TMP-36, HC-SR04 y actuadores como el buzar y una pantalla de visualización LCD que fueron usados como Challenge#1.

**¿Qué relación existe entre la temperatura y su ayuda a la detección de precipitaciones?**
## 🌡️ Importancia del Sensor de Temperatura en el Sistema  

El sensor de temperatura no solo complementa al sensor de lluvia, sino que también permite predecir mejor el comportamiento de las crecidas al:  

- **Mejorar la precisión en las alertas:** Si la temperatura es baja y hay lluvias recurrentes, se pueden activar alertas tempranas ante el riesgo de crecidas.  
- **Diferenciar entre lluvias con alto o bajo impacto:** Una lluvia ligera en clima cálido puede evaporarse rápidamente, mientras que en clima frío se acumula en el suelo y en el río.  

📌Aunque el sensor de lluvia proporciona datos directos sobre las precipitaciones, el sensor de temperatura permite interpretar mejor su impacto en el río, especialmente en climas fríos, donde la acumulación de agua y la escorrentía dependen en gran medida de la temperatura ambiente.  
![imagen_temp](https://nicaraguainvestiga.com/wp-content/uploads/2024/05/calor-temperatura-lluvia-clima.jpg)

# Correlación Temperatura-Precipitación

## Rango de Temperaturas y Probabilidad de Lluvia

Según análisis meteorológicos en la ciudad de Bogotá Colombia, se observa mayor probabilidad de precipitación en los siguientes rangos de temperatura:

1. **Rango de 10°C a 14°C**
   * Mayor frecuencia de precipitaciones
   * Aproximadamente 60-70% de probabilidad de lluvia
   * Típico de los períodos de transición entre estaciones

2. **Rango de 14°C a 16°C**
   * Alta probabilidad de lluvia
   * Alrededor del 55-65% de precipitaciones
   * Común durante los períodos de lluvias intermedias

3. **Rango de 16°C a 18°C**
   * Probabilidad moderada de lluvia
   * Aproximadamente 40-50% de precipitaciones
   * Característico de temporadas de transición
### **Motivación y Justificación**
El monitoreo de ríos y cuerpos de agua es una necesidad crítica en muchas regiones propensas a inundaciones, desbordamientos y fenómenos climáticos extremos. La falta de sistemas de alerta temprana confiables puede generar pérdidas humanas y materiales significativas. Este proyecto nace de la necesidad de ofrecer una solución accesible y eficiente para la detección temprana de crecidas de ríos, proporcionando información en tiempo real a las autoridades y comunidades afectadas.

El desarrollo de un sistema basado en IoT con ESP32 permite la integración de sensores de bajo costo para medir variables ambientales relevantes, como el nivel del agua, la temperatura y la humedad. Además, la conectividad inalámbrica de este microcontrolador posibilita la transmisión de datos en tiempo real a un panel de monitoreo web, facilitando la toma de decisiones oportunas.


## 📋 Contenido
- [Resumen general](#Resumen-General)
- [Descripción](#descripción)
- [Solución propuesta](#solución-propuesta)
- [Estructura del Proyecto](#estructura-del-proyecto)
- [Requisitos](#requisitos)
- [Guía de Instalación](#guía-de-instalación)
  - [Modo Simulador](#modo-simulador-sin-hardware)
  - [Modo Hardware Real](#modo-hardware-real-esp32)
- [Características](#características)
- [Estado del Proyecto](#estado-del-proyecto)
- [Contribuidores](#contribuidores)

## 📝 Descripción

El sistema está diseñado para monitorizar en tiempo real las variables físicas que indican posibles crecidas en ríos. Utiliza sensores para medir la distancia (nivel del agua), temperatura y otros parámetros. Los datos se muestran en un tablero de control web, donde las autoridades pueden visualizar el estado actual y un histórico de las variables, así como recibir notificaciones y desactivar alarmas.

## ⚙️ **Solución Propuesta**

### **Restricciones de Diseño**
- **Técnicas:** _(limitaciones del ESP32, consumo de energía, precisión de sensores)_
- **Económicas:** _(costos de componentes, presupuesto)_
- **Regulatorias:** _(normativas sobre monitoreo ambiental)_
- **Espacio:** _(tamaño del hardware)_
- **Escalabilidad:** _(El servidor web debe manejar múltiples solicitudes simultáneas sin afectar el rendimiento.)_
- **Temporales:** _(restricciones de tiempo en desarrollo)_

### **Arquitectura del Sistema**
```mermaid
graph TD;
    Usuario -->|Accede a| Dashboard_Web;
    Dashboard_Web -->|Consulta datos| Servidor_Web_ESP32;
    Servidor_Web_ESP32 -->|Obtiene datos de| Sensores;
    Sensores -->|Mide nivel de agua| sensor_ultrasónico;
    Sensores -->|Mide temperatura| sensor_temperatura;
    Sensores -->|Mide lluvia| sensor_de_lluvia ;
    Servidor_Web_ESP32 -->|Envia alertas| Notificaciones;
    Notificaciones -->|Activa| Buzzer;
    Notificaciones -->|Activa| LED;
    Notificaciones -->|Muestra mensaje en| LCD;

    style Dashboard_Web fill:#f9f,stroke:#333,stroke-width:2px;
    style Servidor_Web_ESP32 fill:#9ff,stroke:#333,stroke-width:2px;
    style Sensores fill:#ff9,stroke:#333,stroke-width:2px;
    style Notificaciones fill:#f99,stroke:#333,stroke-width:2px;
    style sensor_ultrasónico fill:#ff0,stroke:#333,stroke-width:2px;
    style sensor_temperatura fill:#ff0,stroke:#333,stroke-width:2px;
    style sensor_de_lluvia fill:#ff0,stroke:#333,stroke-width:2px;
```
### 🔹 Explicación  
Este diagrama muestra el **flujo de datos en el sistema**:  
- **Los usuarios** acceden al **Dashboard Web**.  
- **El dashboard** consulta datos al **ESP32**.  
- **El ESP32** recibe información de los **sensores**, midiendo **nivel del agua y temperatura**.  
- **Si detecta un nivel crítico**, activa **notificaciones y alertas** en **buzzer, LEDs y LCD**.  

### **Desarrollo Teórico Modular**
- **Diagramas general del sistema y módulos**

```mermaid
classDiagram
    class ESP32 {
        +void leerSensores()
        +void procesarDatos()
        +void enviarDatosServidor()
        +void activarAlarma()
    }

    class SensorUltrasonico {
        +int obtenerDistancia()
    }

    class SensorTemperatura {
        +float obtenerTemperatura()
    }
    class Sensordelluvia {
        +float obtenerLluvia()
    }

    class ServidorWeb {
        +void recibirDatos()
        +void mostrarDashboard()
        +void almacenarHistorico()
    }

    class Usuario {
        +visualizarDashboard()
        +configurarAlertas()
    }

    ESP32 --> SensorUltrasonico
    ESP32 --> SensorTemperatura
    ESP32 --> ServidorWeb
    ESP32 --> Sensordelluvia
    ServidorWeb --> Usuario
```
- **Diagramas UML de los módulos**

```mermaid
classDiagram
    class ServidorWeb {
        +void recibirDatos()
        +void actualizarDashboard()
        +void almacenarHistorico()
    }

    class BaseDatos {
        +void guardarDatos()
        +void consultarHistorico()
    }

    class Usuario {
        +visualizarDashboard()
        +configurarAlertas()
    }

    ServidorWeb --> BaseDatos
    ServidorWeb --> Usuario
```

- **Diagramas UML esquemático del Hardware **
```mermaid
graph TD;
    ESP32 -->|GPIO 5| HC-SR04_Trigger;
    ESP32 -->|GPIO 4| HC-SR04_Echo;
    ESP32 -->|GPIO 34| TMP36;
    ESP32 -->|GPIO 16| Buzzer;
    ESP32 -->|GPIO 17| LED_Verde;
    ESP32 -->|GPIO 18| LED_Amarillo;
    ESP32 -->|GPIO 19| LED_Rojo;
    ESP32 -->|I2C SDA| LCD;
```
---

## 📁 Estructura del Proyecto

```
challenge_2/
│
├── main/                          # Código para el ESP32 en ESP-IDF
│   ├── CMakeLists.txt              # Archivos de compilacion para CMake 
│   └── challenge_2.c               # Main de C para la ESP32
│   
├── CMakeList.txt                  # Archivo auto generado por ESP-IDF
│
├─ build/                          # Carpeta auto generado por ESP-IDF 
│   └── .../                        # ...
│
└─ spiffs/                         # Simulador para pruebas sin hardware
   ├── server.js                    # Servidor de simulación
   ├── package.json                 # Dependencias Node.js
   ├── index.html                   # Index de la pagina web 
   ├── historico.html               # Segunda pagina para revisión de historico
   ├── CSS/
   └── JS/
```

## 🔧 Requisitos

### Para el modo hardware real:
- ESP32
- Sensor ultrasónico HC-SR04
- Sensor de temperatura TMP36GZ
- LCD I2C 16x2
- LEDs (verde, amarillo, rojo)
- Buzzer
- Cables y protoboard
- Arduino IDE con soporte para ESP32

### Para el modo simulador:
- Node.js (v14 o superior)
- npm (incluido con Node.js)

## 🚀 Guía de Instalación

### Modo Simulador (sin hardware)

Este modo permite probar el sistema sin necesidad de hardware físico, utilizando datos simulados.

1. **Clonar el repositorio**
   ```bash
   git clone [URL_REPOSITORIO]
   cd proyecto-monitoreo-crecidas/simulador
   ```

2. **Instalar dependencias**
   ```bash
   npm install
   ```

3. **Iniciar el simulador**
   ```bash
   npm start
   ```

4. **Acceder al dashboard**
   - Abre tu navegador y visita:
     - Dashboard: http://localhost:3000
     - Histórico: http://localhost:3000/historico

5. **Controlar la simulación**
   - En la terminal donde ejecutaste el servidor, puedes usar estos comandos:
     - `distance X` - Establece la distancia a X cm
     - `temp X` - Establece la temperatura a X °C
     - `humidity X` - Establece la humedad a X %
     - `scenario [normal|caution|warning|critical]` - Establece un escenario predefinido
     - `help` - Muestra la ayuda
     - `exit` - Detiene el servidor

### Modo Hardware Real (ESP32)

1. **Configurar Arduino IDE para ESP32**
   - Instalar el soporte para placas ESP32 en Arduino IDE
   - Instalar las bibliotecas necesarias:
     * ESP32
     * ESPAsyncWebServer
     * AsyncTCP
     * ArduinoJson
     * WebSocketsServer
     * LiquidCrystal_I2C
     * SPIFFS

2. **Conexiones del hardware**
   - Conectar los componentes según el esquema en `/docs/esquemas/conexiones_esp32.png`
   - **Sensor HC-SR04**: 
     * Trigger -> GPIO 5
     * Echo -> GPIO 4
   - **Sensor de temperatura**: Pin analógico 34
   - **Buzzer**: GPIO 16
   - **LEDs**:
     * Verde (Normal) -> GPIO 17
     * Amarillo (Warning) -> GPIO 18
     * Rojo (Critical) -> GPIO 19
   - **LCD I2C**:
     * SDA -> GPIO 21
     * SCL -> GPIO 22

3. **Cargar archivos al sistema de archivos SPIFFS**
   - Copiar todos los archivos de la carpeta `/esp32/data/` a la carpeta de datos del proyecto Arduino
   - Usar la herramienta ESP32 Sketch Data Upload para subir los archivos

4. **Configurar credenciales WiFi**
   - Editar el archivo `monitoreo_crecidas.ino` y modificar:
     ```cpp
     const char* ssid = "TuRedWiFi";
     const char* password = "TuContraseña";
     ```

5. **Cargar el sketch al ESP32**
   - Compilar y subir el sketch `monitoreo_crecidas.ino` al ESP32

6. **Acceder al dashboard**
   - Conectarse a la misma red WiFi del ESP32
   - Abrir un navegador y acceder a la IP mostrada en el monitor serial del ESP32
   - Normalmente: http://[IP_ESP32]/

## ✨ Características

- **Dashboard en tiempo real** con menú lateral y diseño responsive
- **Medidores visuales** para temperatura y humedad
- **Indicador de nivel** para distancia/nivel del agua
- **Sistema de estados** (NORMAL, CAUTION, WARNING, CRITICAL)
- **Alertas sonoras** mediante buzzer físico
- **Histórico de datos** con filtros y exportación a CSV
- **Estadísticas** sobre las mediciones realizadas
- **Servidor Web incorporado** en el ESP32
- **Comunicación mediante WebSockets** para actualizaciones inmediatas

## 📊 Estado del Proyecto

El proyecto se encuentra en fase de desarrollo activo. Se han implementado las funcionalidades básicas:

- ✅ Lectura de sensores
- ✅ Procesamiento de datos
- ✅ Dashboard web con histórico
- ✅ Sistema de alertas
- ✅ Simulador para pruebas

Próximas mejoras:
- ⬜ Implementación de gráficos de tendencias
- ⬜ Sistema de autenticación
- ⬜ Alertas por correo electrónico/SMS
- ⬜ Conexión con múltiples nodos sensores

## 🧪 **Resultados y Análisis**

### **🛠️ Metodología de Pruebas**

Para garantizar el correcto funcionamiento del sistema de monitoreo de crecidas de ríos, se realizaron pruebas en distintas fases del desarrollo. Estas pruebas incluyeron la verificación de los sensores, la comunicación entre los dispositivos y la estabilidad del sistema.  

### **Pruebas de Sensores**  
Se realizaron pruebas individuales para cada sensor con el objetivo de verificar su precisión y respuesta en diferentes condiciones ambientales y su correcta visualización dentro del dashboard web.  

#### **Sensor Ultrasónico (HC-SR04) – Medición de Nivel de Agua**  
- Se probó con distintos niveles de agua en un recipiente, verificando la distancia medida y su correspondencia con la realidad.  
- Se evaluó el comportamiento del sensor en diferentes ángulos. 


#### **Sensor de Temperatura (TMP36GZ)**  
- Se probó en entornos con temperaturas controladas y con cambios graduales de temperatura.   
- Se validó la estabilidad de las lecturas en exposiciones prolongadas.  

#### **Sensor de Lluvia**  
- Se evaluó la detección de humedad sobre la superficie del sensor.  
- Se realizaron pruebas con diferentes niveles de agua sobre el sensor para analizar su tiempo de respuesta.  

### **Pruebas de Comunicación y Dashboard Web**  
- **Conectividad WiFi:** Se realizaron pruebas con distintas redes WiFi para verificar la estabilidad de la conexión del ESP32.  
- **WebSockets:** Se probó la actualización en tiempo real de los datos enviados desde los sensores hacia el dashboard web.  
- **Interfaz Gráfica:** Se verificó la correcta visualización de las variables monitoreadas en diferentes dispositivos (PC, tablet, móvil).  

### **Pruebas del Sistema de Alertas**  
- Se probó la activación del **buzzer** y los **LEDs de alerta** en escenarios de riesgo simulados.  
- Se verificó que las notificaciones se generaran correctamente en el dashboard web.  
- Se evaluó el retardo en la activación de las alertas desde la detección hasta la notificación.  

### **Pruebas en Escenarios Simulados**  
- Se utilizaron datos generados en el modo simulador para evaluar el comportamiento del sistema en diferentes escenarios de crecida.  
 
### **Datos Recolectados y Análisis**
_(Incluir gráficos o tablas con los resultados obtenidos)_



---

## Autoevaluación del protocolo de pruebas

Para garantizar la efectividad del protocolo de pruebas aplicado en el sistema de monitoreo de crecidas de ríos, se realizó una evaluación basada en los siguientes criterios:  

### 📌 **1. Cobertura de Pruebas**  
✔️ Se probaron todos los sensores (ultrasónico, temperatura, lluvia) en condiciones controladas y en entornos reales.  
✔️ Se validó la comunicación entre los sensores y el servidor web.  
✔️ Se realizaron pruebas de estrés para evaluar la estabilidad del sistema ante condiciones extremas.  

**Evaluación:** ⭐⭐⭐⭐ (Cobertura completa y adecuada para la validación del sistema)  

### 📌 **2. Reproducibilidad**  
✔️ Las pruebas pueden ser replicadas siguiendo las mismas condiciones de prueba definidas en el protocolo.  
**Evaluación:** ⭐⭐⭐⭐⭐ (Resultados consistentes en diferentes ejecuciones)  

### 📌 **3. Precisión de Resultados**  
✔️ Se compararon las mediciones de los sensores con equipos de referencia para verificar su precisión.  
✔️ Se detectaron pequeñas desviaciones en el sensor ultrasónico en condiciones de alta humedad.  
✔️ Se registró una ligera variabilidad en la medición de temperatura en cambios bruscos.  

**Evaluación:** ⭐⭐⭐☆ (Precisión decente, con margen de mejora en ciertos escenarios)  

### 📌 **4. Tiempo de Respuesta del Sistema**  
✔️ Se verificó que las alertas se activaran en menos de 10 segundos tras la detección de un evento crítico.  

**Evaluación:** ⭐⭐⭐⭐⭐ (Tiempo de respuesta óptimo para detección temprana)  

### 📌 **5. Robustez y Estabilidad**  
✔️ El sistema mantuvo su funcionamiento continuo sin fallas durante pruebas prolongadas.  
✔️ Se realizaron pruebas con fallos simulados de conectividad para evaluar la recuperación automática.  
✔️ Se identificaron mejoras en el manejo de desconexiones temporales de WiFi.  

**Evaluación:** ⭐⭐⭐⭐☆ (Sistema estable, con margen de mejora en conectividad)  

##Conclusiones

--

##CÓDIGO

--

## 👥 Contribuidores

- [Oscar David Vergara Moreno](oscarvemo@unisabana.edu.co)
- [Santiago Gavilán Páez](santiagogapa@unisabana.edu.co)
- [John Jairo Rojas Vergara](johnrove@unisabana.edu.co)

---

Desarrollado para la Universidad de La Sabana - Challenge #2 - 2025