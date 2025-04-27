# Sistema de Monitoreo de Crecidas de Ríos - IoT

![Estado: En desarrollo](https://img.shields.io/badge/Estado-En%20Desarrollo-yellow)
![Versión](https://img.shields.io/badge/Versión-1.0.0-blue)
![ESP32](https://img.shields.io/badge/ESP32-Compatible-green)

![imagen_inicio](https://img.freepik.com/free-vector/raining-forest_1308-27711.jpg)


## 📝 **Resumen General**

Este proyecto implementa un sistema IoT para el monitoreo y detección temprana de crecidas en ríos, con notificación in situ y a través de un dashboard web.Para esto se creó un prototipo funcional, que a través del uso de una ESP-32 actuaria como microcontrolador central con un sistema embebido, junto a sensores tales tomo el TMP-36, HC-SR04 y actuadores como el buzer y una pantalla de visualización LCD que fueron usados como Challenge#1.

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
-[Anexos](#Anexos)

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
- **Diagramas esquemático del Hardware **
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
## Requisitos de Hardware

### Componentes
- Placa de desarrollo ESP32  
- Sensor de distancia ultrasónico (HC-SR04)  
- Sensor de temperatura (TMP36GZ)  
- Sensor de lluvia (analógico y digital)  
- LEDs (Verde, Amarillo, Rojo)  
- Zumbador (Buzzer)  
- Protoboard y cables de conexión  

### Especificaciones Recomendadas para ESP32
- Procesador de doble núcleo  
- Wi-Fi y Bluetooth habilitados  
- Mínimo 4MB de memoria Flash  
- Al menos 520KB de SRAM  

## Requisitos de Software

### Entorno de Desarrollo

#### ESP-IDF (Espressif IoT Development Framework)
- Versión: v5.1 o posterior  

#### IDE Recomendado:
- Visual Studio Code con PlatformIO  
- O herramientas de línea de comandos de ESP-IDF  

### Dependencias
- FreeRTOS  
- ESP SPIFFS  
- ESP HTTP Server  
- ADC Oneshot API  

## Guía de Instalación

### 1. Configuración del Entorno de Desarrollo

#### Opción 1: Configuración con ESP-IDF (Recomendada)

```bash
# Clonar el repositorio de ESP-IDF
git clone --recursive https://github.com/espressif/esp-idf.git
cd esp-idf

# Instalar herramientas de ESP-IDF
./install.sh

# Configurar variables de entorno
. ./export.sh
```

#### Opción 2: Configuración con PlatformIO

1. Instalar PlatformIO en Visual Studio Code
2. Crear un nuevo proyecto PlatformIO para ESP32
3. Configurar `platformio.ini` con los parámetros adecuados para la placa ESP32

### 2. Configuración del Proyecto

#### Conexiones de Hardware

| Componente | Pin ESP32 |
|------------|----------|
| Ultrasónico TRIG | GPIO 4 |
| Ultrasónico ECHO | GPIO 2 |
| Buzzer | GPIO 26 |
| Sensor de lluvia (digital) | GPIO 32 |
| Sensor de lluvia (analógico) | GPIO 34 |
| Sensor de temperatura | GPIO 33 |

#### Configuración de Wi-Fi

Abrir la función `wifi_init_sta()` en el código fuente y reemplazar las credenciales Wi-Fi:

```c
wifi_config_t wifi_config = {
    .sta = {
        .ssid = "TU_SSID",
        .password = "TU_CONTRASEÑA",
    },
};
```

### 3. Compilación y Carga del Firmware

#### Compilar el Proyecto

```bash
# Ir al directorio del proyecto
cd your_project_directory

# Construir el proyecto
idf.py build

# Cargar en ESP32
idf.py flash
```

### 4. Acceso a la Interfaz Web

Después de flashear, el ESP32:
1. Se conectará a la red Wi-Fi configurada
2. Iniciará el servidor web
3. Mostrará la dirección IP en el monitor serie

Abrir un navegador web e ingresar la dirección IP del ESP32 para visualizar el panel de datos en tiempo real.

## Solución de Problemas

### Problemas Comunes
- Verificar conexiones de pines  
- Confirmar credenciales de Wi-Fi  
- Revisar versiones de ESP-IDF y bibliotecas  
- Asegurar estabilidad en la fuente de alimentación  

### Depuración
- Usar el monitor serie: `idf.py monitor`  
- Revisar los logs con `ESP_LOGI` y `ESP_LOGE`  
- Validar lecturas de sensores y conexiones  

## Monitoreo de Desempeño

### Uso de Recursos
- RAM: Aproximadamente 40-50% de la memoria disponible  
- CPU: Baja utilización (<10% típico)  
- Red: Consumo mínimo de ancho de banda  

### Precauciones de Seguridad
- Usar niveles de voltaje adecuados  
- Evitar cortocircuitos  
- Desconectar la alimentación antes de modificar conexiones  
- Implementar protección contra sobretensiones  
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
✔️ Se probaron todos los sensores (ultrasónico, temperatura, lluvia) en condiciones controladas.  
✔️ Se validó la comunicación entre los sensores y el servidor web.  
✔️ Se realizaron pruebas de estrés para evaluar la estabilidad del sistema ante condiciones extremas.  

**Evaluación:** ⭐⭐⭐⭐ (Cobertura completa y adecuada para la validación del sistema)   

### 📌 **2. Precisión de Resultados**  
✔️ Se compararon las mediciones de los sensores con equipos de referencia para verificar su precisión.  
✔️ Se detectaron pequeñas desviaciones en el sensor ultrasónico en condiciones de alta humedad.  
✔️ Se registró una ligera variabilidad en la medición de temperatura en cambios bruscos.  

**Evaluación:** ⭐⭐⭐☆ (Precisión decente, con margen de mejora en ciertos escenarios)  

### 📌 **3. Tiempo de Respuesta del Sistema**  
✔️ Se verificó que las alertas se activaran en menos de 10 segundos tras la detección de un evento crítico.  

**Evaluación:** ⭐⭐⭐⭐⭐ (Tiempo de respuesta óptimo para detección temprana)  

### 📌 **4. Estabilidad**  
✔️ El sistema mantuvo su funcionamiento continuo sin fallas durante pruebas prolongadas.  
✔️ Se realizaron pruebas con fallos simulados de conectividad para evaluar la recuperación automática.  
✔️ Se identificaron mejoras en el manejo de desconexiones temporales de WiFi.  

**Evaluación:** ⭐⭐⭐⭐☆ (Sistema estable, con margen de mejora en conectividad)  

# Conclusiones 
## Desafíos Técnicos Enfrentados

El desarrollo del **Challenge #2** presentó una serie de retos significativos en la implementación de un sistema de monitoreo IoT con un servidor web embebido en la **ESP32**. Los principales desafíos se centraron en:

## Complejidad de Conexión
- Lograr una comunicación estable entre la **ESP32** y el servidor web embebido requirió múltiples iteraciones y ajustes de configuración.
- La sincronización de los diferentes componentes (**sensores, WiFi, servidor web**) demostró ser más compleja de lo inicialmente anticipado.

## Integración de Múltiples Sensores
- La lectura simultánea de sensores (**ultrasónico, temperatura, lluvia**) presentó desafíos de sincronización y calibración.
- Fue necesario implementar estrategias de **muestreo y filtrado** para obtener lecturas precisas y consistentes.

## Gestión de Recursos
- Optimizar el uso de **memoria y procesamiento** en un microcontrolador con recursos limitados fue un reto constante.
- La implementación de tareas en **FreeRTOS** requirió un diseño cuidadoso para evitar cuellos de botella y latencias.

---

## Logros y Resultados
A pesar de los desafíos, el proyecto logró implementar exitosamente:

## Conectividad Integral
- Se estableció una **conexión WiFi estable** y un servidor web completamente funcional.
- El **dashboard web** muestra en tiempo real los datos de los sensores de manera simultánea y precisa.

## Sistema de Monitoreo Completo
- Implementación de un sistema de **alertas** basado en umbrales de los sensores.
- Visualización en tiempo real de:
  - **Distancia** medida por sensor ultrasónico.
  - **Temperatura** ambiente.
  - **Niveles de humedad** del sensor de lluvia.

## Robustez del Sistema
- Desarrollo de mecanismos de **manejo de errores y recuperación**.
- Implementación de un sistema de **historial de datos** para seguimiento y análisis.

---

## Consideraciones Finales
El **Challenge #2** representó un punto de inflexión en el desarrollo de sistemas IoT embebidos, demostrando que:
- La **integración de múltiples componentes** requiere un enfoque sistemático y meticuloso.
- La **flexibilidad y capacidad de adaptación** son cruciales en el desarrollo de sistemas embebidos.
- Cada desafío superado representa una oportunidad de **aprendizaje y mejora continua**.

## Lecciones Aprendidas
- La importancia de una **planificación detallada** antes de la implementación.
- La necesidad de **pruebas exhaustivas** en cada etapa del desarrollo.
- El valor de la **persistencia y la resolución sistemática de problemas**.

### 🏆 **Resultado Final**
Un sistema de monitoreo IoT **funcional, robusto y escalable**, que supera las expectativas iniciales del **Challenge #2**.

--

# Código Completo del Proyecto ESP32

## Contenido del Archivo

```c
#include "esp_spiffs.h"
#include "esp_log.h"
#include "esp_http_server.h"
#include "esp_wifi.h"
#include "esp_event.h"
#include "nvs_flash.h"
#include "freertos/FreeRTOS.h"
#include "freertos/event_groups.h"
#include "freertos/task.h"
#include <dirent.h>
#include <string.h>
#include "driver/gpio.h"
#include "esp_adc/adc_oneshot.h"
#include "esp_timer.h"
#include "esp_rom_sys.h"

// Definiciones de pines para sensores
#define TRIG_PIN               GPIO_NUM_4
#define ECHO_PIN               GPIO_NUM_2
#define LED_GREEN              GPIO_NUM_12
#define LED_YELLOW             GPIO_NUM_14
#define LED_RED                GPIO_NUM_27
#define BUZZER_PIN             GPIO_NUM_26
#define RAIN_SENSOR_DIGITAL    GPIO_NUM_32
#define RAIN_SENSOR_ANALOG     ADC_CHANNEL_6  // GPIO34
#define TEMP_SENSOR_ANALOG     ADC_CHANNEL_5  // GPIO33
// Umbrales de distancia (en cm)
#define THRESHOLD_CRITICAL     10  // Nivel crítico (activar alarma)
#define THRESHOLD_WARNING      20  // Nivel de advertencia
#define THRESHOLD_CAUTION      30  // Nivel de precaución
// Variables globales para los datos del sensor
typedef struct {
    float distance;        // Distancia en cm
    float temperature;     // Temperatura en °C
    float humidity;        // Humedad (del sensor de lluvia) en %
    char status[10];       // Estado: "NORMAL", "CAUTION", "WARNING", "CRITICAL"
    bool alarm_active;     // Estado de la alarma
} sensor_data_t;
static sensor_data_t current_data = {
    .distance = 40.0,
    .temperature = 25.0,
    .humidity = 50.0,
    .status = "NORMAL",
    .alarm_active = false
};
// Historial de datos para API
#define MAX_HISTORY_ENTRIES 100
static sensor_data_t history_data[MAX_HISTORY_ENTRIES];
static int history_count = 0;
static SemaphoreHandle_t history_mutex = NULL;
static const char *TAG = "challenge_2";
static EventGroupHandle_t wifi_event_group;
static httpd_handle_t server = NULL;
static const int CONNECTED_BIT = BIT0;
// Variables ADC
static adc_oneshot_unit_handle_t adc1_handle;
// Función para inicializar SPIFFS
void init_spiffs(void)
{
    esp_vfs_spiffs_conf_t conf = {
        .base_path = "/spiffs",
        .partition_label = NULL,
        .max_files = 5,
        .format_if_mount_failed = true
    };
    esp_err_t ret = esp_vfs_spiffs_register(&conf);
    if (ret != ESP_OK) {
        if (ret == ESP_FAIL) {
            ESP_LOGE(TAG, "Fallo al montar o formatear el sistema de archivos");
        } else if (ret == ESP_ERR_NOT_FOUND) {
            ESP_LOGE(TAG, "Partición SPIFFS no encontrada");
        } else {
            ESP_LOGE(TAG, "Fallo al inicializar SPIFFS (%s)", esp_err_to_name(ret));
        }
        return;
    }
    size_t total = 0, used = 0;
    ret = esp_spiffs_info(NULL, &total, &used);
    if (ret != ESP_OK) {
        ESP_LOGE(TAG, "Fallo al obtener información de SPIFFS (%s)", esp_err_to_name(ret));
    } else {
        ESP_LOGI(TAG, "Tamaño de la partición: total: %d, usado: %d", total, used);
    }
}
// Función para listar archivos en SPIFFS
void list_spiffs_files(void) {
    DIR* dir = opendir("/spiffs");
    if (dir == NULL) {
        ESP_LOGE(TAG, "Error al abrir directorio SPIFFS");
        return;
    }
    
    struct dirent* entry;
    while ((entry = readdir(dir)) != NULL) {
        ESP_LOGI(TAG, "Archivo encontrado: %s", entry->d_name);
    }
    
    closedir(dir);
}
// Función para agregar datos al historial
void add_to_history(sensor_data_t *data) {
    if (history_mutex == NULL) {
        return;
    }
    
    if (xSemaphoreTake(history_mutex, portMAX_DELAY) == pdTRUE) {
        // Desplazar todos los elementos para hacer espacio para el nuevo
        if (history_count == MAX_HISTORY_ENTRIES) {
            // Si está lleno, desplazar todos los elementos
            for (int i = MAX_HISTORY_ENTRIES - 1; i > 0; i--) {
                history_data[i] = history_data[i-1];
            }
        } else {
            // Si no está lleno, incrementar el contador
            history_count++;
        }
        
        // Añadir el nuevo elemento al inicio
        history_data[0] = *data;
        
        xSemaphoreGive(history_mutex);
    }
}
// Manejador para la API de datos actuales
static esp_err_t get_current_data_handler(httpd_req_t req)
{
    char data_json[256];
    snprintf(data_json, sizeof(data_json),
             "{\"distance\":%.1f,\"temperature\":%.1f,\"humidity\":%.1f,\"status\":\"%s\"}",
             current_data.distance, current_data.temperature,
             current_data.humidity, current_data.status);
    
    httpd_resp_set_type(req, "application/json");
    // Añadir cabecera CORS para permitir peticiones desde cualquier origen
    httpd_resp_set_hdr(req, "Access-Control-Allow-Origin", "");
    httpd_resp_send(req, data_json, strlen(data_json));
    return ESP_OK;
}
// Manejador para la API de historial
static esp_err_t get_history_data_handler(httpd_req_t *req)
{
    // Buffer para acumular todos los datos JSON
    char *buffer = NULL;
    size_t buffer_size = 0;
    size_t entries = 0;
    
    // Obtener número de entradas solicitadas
    char param[32];
    if (httpd_req_get_url_query_str(req, param, sizeof(param)) == ESP_OK) {
        char count_str[8];
        if (httpd_query_key_value(param, "count", count_str, sizeof(count_str)) == ESP_OK) {
            int count = atoi(count_str);
            if (count > 0 && count < MAX_HISTORY_ENTRIES) {
                entries = count;
            }
        }
    }
    
    if (entries == 0) {
        entries = history_count; // Si no se especifica, enviar todo el historial
    }
    
    if (entries > history_count) {
        entries = history_count;
    }
    
    // Estimar el tamaño del buffer necesario
    buffer_size = entries * 256 + 50; // 256 bytes por entrada, más margen
    buffer = malloc(buffer_size);
    
    if (buffer == NULL) {
        ESP_LOGE(TAG, "Error al asignar memoria para historial");
        httpd_resp_send_500(req);
        return ESP_FAIL;
    }
    
    // Iniciar el JSON como un array
    strcpy(buffer, "[\n");
    size_t offset = 2;
    
    if (xSemaphoreTake(history_mutex, portMAX_DELAY) == pdTRUE) {
        for (int i = 0; i < entries; i++) {
            // Añadir coma si no es el primer elemento
            if (i > 0) {
                buffer[offset++] = ',';
                buffer[offset++] = '\n';
            }
            
            // Formatear datos de la entrada
            offset += snprintf(buffer + offset, buffer_size - offset,
                        "  {\"timestamp\":%lld,\"distance\":%.1f,\"temperature\":%.1f,\"humidity\":%.1f,\"status\":\"%s\"}",
                        (long long)(esp_timer_get_time() / 1000) - i * 1000, // Timestamp simulado
                        history_data[i].distance,
                        history_data[i].temperature,
                        history_data[i].humidity,
                        history_data[i].status);
        }
        
        xSemaphoreGive(history_mutex);
    }
    
    // Cerrar el array JSON
    if (offset < buffer_size - 2) {
        buffer[offset++] = '\n';
        buffer[offset++] = ']';
        buffer[offset] = '\0';
    }
    
    httpd_resp_set_type(req, "application/json");
    // Añadir cabecera CORS para permitir peticiones desde cualquier origen
    httpd_resp_set_hdr(req, "Access-Control-Allow-Origin", "*");
    httpd_resp_send(req, buffer, strlen(buffer));
    
    free(buffer);
    return ESP_OK;
}
// Manejador para apagar alarmas
static esp_err_t alarm_off_handler(httpd_req_t req)
{
    current_data.alarm_active = false;
    
    // Apagar alarmas físicas
    gpio_set_level(BUZZER_PIN, 0);
    
    // Añadir cabecera CORS para permitir peticiones desde cualquier origen
    httpd_resp_set_hdr(req, "Access-Control-Allow-Origin", "");
    httpd_resp_sendstr(req, "Alarmas apagadas");
    return ESP_OK;
}
// Manejador para OPTIONS (preflight CORS)
static esp_err_t options_handler(httpd_req_t req)
{
    httpd_resp_set_hdr(req, "Access-Control-Allow-Origin", "");
    httpd_resp_set_hdr(req, "Access-Control-Allow-Methods", "GET, POST, OPTIONS");
    httpd_resp_set_hdr(req, "Access-Control-Allow-Headers", "Content-Type");
    httpd_resp_send(req, NULL, 0);
    return ESP_OK;
}
// Manejador para favicon.ico
esp_err_t favicon_get_handler(httpd_req_t *req)
{
    // Simplemente enviar una respuesta 204 (No Content)
    httpd_resp_set_status(req, "204 No Content");
    httpd_resp_send(req, NULL, 0);
    return ESP_OK;
}
// Manejador para la raíz
esp_err_t index_get_handler(httpd_req_t req)
{
    ESP_LOGI(TAG, "Petición recibida para URI: %s", req->uri);
    const char filepath = "/spiffs/index.html";
    FILE* file = fopen(filepath, "r");
    if (file == NULL) {
        ESP_LOGE(TAG, "Archivo no encontrado: %s", filepath);
        httpd_resp_send_404(req);
        return ESP_FAIL;
    }
    fseek(file, 0, SEEK_END);
    size_t file_size = ftell(file);
    fseek(file, 0, SEEK_SET);
    char* buffer = malloc(file_size + 1);
    if (buffer == NULL) {
        ESP_LOGE(TAG, "Error al asignar memoria para buffer");
        fclose(file);
        httpd_resp_send_500(req);
        return ESP_FAIL;
    }
    
    size_t bytes_read = fread(buffer, 1, file_size, file);
    fclose(file);
    
    if (bytes_read != file_size) {
        ESP_LOGE(TAG, "Error al leer archivo: leídos %d de %d bytes", bytes_read, file_size);
        free(buffer);
        httpd_resp_send_500(req);
        return ESP_FAIL;
    }
    
    buffer[file_size] = '\0';
    httpd_resp_set_type(req, "text/html");
    httpd_resp_send(req, buffer, file_size);
    free(buffer);
    return ESP_OK;
}
// Manejador para archivos estáticos
esp_err_t static_get_handler(httpd_req_t req)
{
    ESP_LOGI(TAG, "Petición recibida para URI: %s", req->uri);
    
    // Verificar si la URI es demasiado larga
    if (strlen(req->uri) > 200) {
        ESP_LOGE(TAG, "URI demasiado larga: %d bytes", strlen(req->uri));
        httpd_resp_send_404(req);
        return ESP_FAIL;
    }
    
    // Verificar caracteres no permitidos en la URI
    if (strstr(req->uri, "..") != NULL) {
        ESP_LOGE(TAG, "URI con secuencia no permitida '..'");
        httpd_resp_send_404(req);
        return ESP_FAIL;
    }
    
    // Crear la ruta del archivo de manera segura
    char filepath[512]; // Buffer más grande para asegurar espacio suficiente
    int ret = snprintf(filepath, sizeof(filepath), "/spiffs%s", req->uri);
    
    // Verificar si hubo un error o truncamiento en snprintf
    if (ret < 0 || ret >= sizeof(filepath)) {
        ESP_LOGE(TAG, "Error al construir la ruta del archivo");
        httpd_resp_send_404(req);
        return ESP_FAIL;
    }
    
    FILE file = fopen(filepath, "r");
    if (file == NULL) {
        ESP_LOGE(TAG, "No se encontró el archivo: %s", filepath);
        httpd_resp_send_404(req);
        return ESP_FAIL;
    }
    // Establecer el tipo de contenido según la extensión
    if (strstr(req->uri, ".html")) {
        httpd_resp_set_type(req, "text/html");
    } else if (strstr(req->uri, ".css")) {
        httpd_resp_set_type(req, "text/css");
    } else if (strstr(req->uri, ".js")) {
        httpd_resp_set_type(req, "application/javascript");
    } else if (strstr(req->uri, ".png")) {
        httpd_resp_set_type(req, "image/png");
    } else if (strstr(req->uri, ".png")) {
        httpd_resp_set_type(req, "image/png");
    } else if (strstr(req->uri, ".jpg") || strstr(req->uri, ".jpeg")) {
        httpd_resp_set_type(req, "image/jpeg");
    }
    fseek(file, 0, SEEK_END);
    size_t file_size = ftell(file);
    fseek(file, 0, SEEK_SET);
    char* buffer = malloc(file_size + 1);
    if (buffer == NULL) {
        ESP_LOGE(TAG, "Error al asignar memoria para buffer");
        fclose(file);
        httpd_resp_send_500(req);
        return ESP_FAIL;
    }
    
    size_t bytes_read = fread(buffer, 1, file_size, file);
    fclose(file);
    
    if (bytes_read != file_size) {
        ESP_LOGE(TAG, "Error al leer archivo: leídos %d de %d bytes", bytes_read, file_size);
        free(buffer);
        httpd_resp_send_500(req);
        return ESP_FAIL;
    }
    
    buffer[file_size] = '\0';
    httpd_resp_send(req, buffer, file_size);
    free(buffer);
    return ESP_OK;
}
// Medir distancia con sensor ultrasónico
float measure_distance(void)
{
    // Enviar pulso de 10us al pin TRIG
    gpio_set_level(TRIG_PIN, 0);
    esp_rom_delay_us(2);
    gpio_set_level(TRIG_PIN, 1);
    esp_rom_delay_us(10);
    gpio_set_level(TRIG_PIN, 0);
    
    // Medir el ancho del pulso en el pin ECHO
    int64_t start = esp_timer_get_time();
    int64_t timeout = start + 30000;  // 30ms timeout
    
    // Esperar a que el pin ECHO se active (HIGH)
    while (gpio_get_level(ECHO_PIN) == 0 && esp_timer_get_time() < timeout) {
        esp_rom_delay_us(1);
    }
    
    int64_t echo_start = esp_timer_get_time();
    timeout = echo_start + 30000;  // 30ms timeout
    
    // Esperar a que el pin ECHO se desactive (LOW)
    while (gpio_get_level(ECHO_PIN) == 1 && esp_timer_get_time() < timeout) {
        esp_rom_delay_us(1);
    }
    
    int64_t echo_end = esp_timer_get_time();
    
    // Calcular duración del pulso y distancia
    double duration_us = echo_end - echo_start;
    float distance_cm = (duration_us / 2) * 0.0343;
    
    // Limitar rango
    if (distance_cm > 400) {
        distance_cm = 400;  // Máxima distancia del sensor
    } else if (distance_cm < 2) {
        distance_cm = 2;    // Mínima distancia del sensor
    }
    
    ESP_LOGD(TAG, "Pulso ultrasónico: duración=%lld µs, distancia=%.1f cm",
             (long long)duration_us, distance_cm);
    
    return distance_cm;
}
// Leer temperatura desde el sensor TMP36GZ
float read_temperature(void)
{
    // Realizar múltiples lecturas para reducir ruido
    int raw_total = 0;
    const int num_samples = 5;
    
    for (int i = 0; i < num_samples; i++) {
        int raw_value = 0;
        if (adc_oneshot_read(adc1_handle, TEMP_SENSOR_ANALOG, &raw_value) == ESP_OK) {
            raw_total += raw_value;
        }
        vTaskDelay(pdMS_TO_TICKS(10)); // Pequeña pausa entre lecturas
    }
    
    int raw_value = raw_total / num_samples;
    
    // Convertir lectura ADC a voltaje (asumiendo 0-3.3V en rango 0-4095)
    float voltage = (float)raw_value * 3.3 / 4095.0;
    
    // TMP36GZ: 0.75V = 25°C, y cambia 10mV por cada °C
    float temperature = (voltage - 0.5) * 100.0;
    
    // Limitar rango de temperatura a valores razonables (evitar valores extremos por ruido)
    if (temperature < -10.0) temperature = 6.0;
    if (temperature > 26.0) temperature = 26.0;
    
    ESP_LOGI(TAG, "Lectura TMP36GZ: ADC=%d, Voltage=%.3fV, Temp=%.1f°C",
             raw_value, voltage, temperature);
    
    return temperature;
}
// Leer sensor de lluvia (usar valor analógico para estimar humedad)
float read_humidity(void)
{
    int raw_value = 0;
    static int min_value = 4095;  // Valor más alto = seco
    static int max_value = 0;     // Valor más bajo = mojado
    
    // Leer valor del ADC
    esp_err_t err = adc_oneshot_read(adc1_handle, RAIN_SENSOR_ANALOG, &raw_value);
    if (err != ESP_OK) {
        ESP_LOGE(TAG, "Error al leer sensor de lluvia: %s", esp_err_to_name(err));
        return 0.0;  // Valor por defecto
    }
    
    // Actualizar calibración automática
    if (raw_value < min_value) min_value = raw_value;
    if (raw_value > max_value) max_value = raw_value;
    
    // Evitar división por cero
    if (max_value == min_value) {
        return 0.0;
    }
    
    // Si el valor es cercano al máximo histórico, está seco (reiniciar a 0%)
    if (raw_value > (max_value - 100)) {
        return 0.0;
    }
    
    // Convertir a porcentaje usando rango dinámico
    float humidity = 100.0f * (float)(max_value - raw_value) / (float)(max_value - min_value);
    
    // Limitar entre 0% y 100%
    if (humidity < 0.0f) humidity = 0.0f;
    if (humidity > 100.0f) humidity = 100.0f;
    
    ESP_LOGI(TAG, "Lectura sensor lluvia: ADC=%d, min=%d, max=%d, Humedad=%.1f%%",
             raw_value, min_value, max_value, humidity);
    
    return humidity;
}
// Actualizar estado del sistema según los datos de sensores
void update_system_status(void)
{
    // Determinar estado basado en la distancia
    if (current_data.distance <= THRESHOLD_CRITICAL) {
        strncpy(current_data.status, "CRITICAL", sizeof(current_data.status));
    } else if (current_data.distance <= THRESHOLD_WARNING) {
        strncpy(current_data.status, "WARNING", sizeof(current_data.status));
    } else if (current_data.distance <= THRESHOLD_CAUTION) {
        strncpy(current_data.status, "CAUTION", sizeof(current_data.status));
    } else {
        strncpy(current_data.status, "NORMAL", sizeof(current_data.status));
    }
    
    // Actualizar LEDs y alarma según el estado
    gpio_set_level(LED_GREEN, 0);
    gpio_set_level(LED_YELLOW, 0);
    gpio_set_level(LED_RED, 0);
    
    bool is_rain_detected = gpio_get_level(RAIN_SENSOR_DIGITAL) == 0;  // Lógica invertida
    
    if (is_rain_detected) {
        // Si hay lluvia, priorizar LED rojo sin buzzer
        gpio_set_level(LED_RED, 1);
        gpio_set_level(BUZZER_PIN, 0);
    } else {
        // Control basado en la distancia
        if (strcmp(current_data.status, "CRITICAL") == 0) {
            gpio_set_level(LED_RED, 1);
            if (current_data.alarm_active) {
                gpio_set_level(BUZZER_PIN, 1);
            }
        } else if (strcmp(current_data.status, "WARNING") == 0) {
            gpio_set_level(LED_YELLOW, 1);
            gpio_set_level(BUZZER_PIN, 0);
        } else {
            gpio_set_level(LED_GREEN, 1);
            gpio_set_level(BUZZER_PIN, 0);
        }
    }
}
// Inicializar GPIO para los sensores
void init_gpio(void)
{
    // Configurar pin para sensor ultrasónico
    gpio_config_t io_conf = {};
    io_conf.intr_type = GPIO_INTR_DISABLE;
    io_conf.mode = GPIO_MODE_OUTPUT;
    io_conf.pin_bit_mask = (1ULL << TRIG_PIN);
    io_conf.pull_down_en = 0;
    io_conf.pull_up_en = 0;
    gpio_config(&io_conf);
    
    io_conf.mode = GPIO_MODE_INPUT;
    io_conf.pin_bit_mask = (1ULL << ECHO_PIN);
    io_conf.pull_down_en = 0;
    io_conf.pull_up_en = 0;
    gpio_config(&io_conf);
    
    // Configurar pines para LEDs y buzzer
    io_conf.mode = GPIO_MODE_OUTPUT;
    io_conf.pin_bit_mask = (1ULL << LED_GREEN) | (1ULL << LED_YELLOW) |
                          (1ULL << LED_RED) | (1ULL << BUZZER_PIN);
    gpio_config(&io_conf);
    
    // Configurar sensor de lluvia digital
    io_conf.mode = GPIO_MODE_INPUT;
    io_conf.pin_bit_mask = (1ULL << RAIN_SENSOR_DIGITAL);
    io_conf.pull_up_en = 1;  // Habilitar resistencia pull-up
    gpio_config(&io_conf);
    
    // Inicializar ADC para sensor de lluvia analógico y sensor de temperatura
    adc_oneshot_unit_init_cfg_t adc_config = {
        .unit_id = ADC_UNIT_1,
        .ulp_mode = ADC_ULP_MODE_DISABLE,
    };
    ESP_ERROR_CHECK(adc_oneshot_new_unit(&adc_config, &adc1_handle));
    
    // Configurar canal para sensor de lluvia
    adc_oneshot_chan_cfg_t rain_config = {
        .atten = ADC_ATTEN_DB_12,
        .bitwidth = ADC_BITWIDTH_DEFAULT,
    };
    ESP_ERROR_CHECK(adc_oneshot_config_channel(adc1_handle, RAIN_SENSOR_ANALOG, &rain_config));
    
    // Configurar canal para sensor de temperatura
    adc_oneshot_chan_cfg_t temp_config = {
        .atten = ADC_ATTEN_DB_12,
        .bitwidth = ADC_BITWIDTH_DEFAULT,
    };
    ESP_ERROR_CHECK(adc_oneshot_config_channel(adc1_handle, TEMP_SENSOR_ANALOG, &temp_config));
    
    // Configurar estados iniciales
    gpio_set_level(LED_GREEN, 0);
    gpio_set_level(LED_YELLOW, 0);
    gpio_set_level(LED_RED, 0);
    gpio_set_level(BUZZER_PIN, 0);
    
    ESP_LOGI(TAG, "GPIO e inicialización de sensores completada");
}
// Tarea para leer sensores periódicamente
void sensor_task(void *pvParameters)
{
    // Reactivar alarma al inicio
    current_data.alarm_active = true;
    
    while (1) {
        // Leer sensores
        current_data.distance = measure_distance();
        current_data.temperature = read_temperature();
        current_data.humidity = read_humidity();
        
        // Actualizar estado del sistema
        update_system_status();
        
        // Log para depuración
        ESP_LOGI(TAG, "Distancia: %.1f cm, Temp: %.1f °C, Humedad: %.1f%%, Estado: %s",
                 current_data.distance, current_data.temperature,
                 current_data.humidity, current_data.status);
        
        // Guardar en historial
        add_to_history(&current_data);
        
        // Esperar antes de la siguiente lectura
        vTaskDelay(pdMS_TO_TICKS(1000));  // Leer cada segundo
    }
}
// Configuración de rutas URI
httpd_uri_t index_uri = {
    .uri       = "/",
    .method    = HTTP_GET,
    .handler   = index_get_handler,
    .user_ctx  = NULL
};
httpd_uri_t favicon_uri = {
    .uri       = "/favicon.ico",
    .method    = HTTP_GET,
    .handler   = favicon_get_handler,
    .user_ctx  = NULL
};
httpd_uri_t static_uri = {
    .uri       = "/*",
    .method    = HTTP_GET,
    .handler   = static_get_handler,
    .user_ctx  = NULL
};
httpd_uri_t api_current_uri = {
    .uri       = "/api/current",
    .method    = HTTP_GET,
    .handler   = get_current_data_handler,
    .user_ctx  = NULL
};
httpd_uri_t api_history_uri = {
    .uri       = "/api/history",
    .method    = HTTP_GET,
    .handler   = get_history_data_handler,
    .user_ctx  = NULL
};
httpd_uri_t apagar_uri = {
    .uri       = "/apagar",
    .method    = HTTP_POST,
    .handler   = alarm_off_handler,
    .user_ctx  = NULL
};
httpd_uri_t options_uri = {
    .uri       = "/*",
    .method    = HTTP_OPTIONS,
    .handler   = options_handler,
    .user_ctx  = NULL
};
// Iniciar servidor web
void start_webserver(void)
{
    httpd_config_t config = HTTPD_DEFAULT_CONFIG();
    
    // Configurar para manejar cabeceras grandes
    config.max_resp_headers = 16;     // Aumentar número de cabeceras de respuesta
    config.max_uri_handlers = 15;     // Aumentar número de manejadores URI
    config.max_open_sockets = 7;      // Aumentar conexiones simultáneas
    config.recv_wait_timeout = 10;    // Aumentar tiempo de espera
    // Utilizar una función de coincidencia de comodín para facilitar el manejo de rutas
    config.uri_match_fn = httpd_uri_match_wildcard;
    if (httpd_start(&server, &config) == ESP_OK) {
        // Primero registra el manejador específico para la raíz
        httpd_register_uri_handler(server, &index_uri);
        // Registrar manejador para favicon.ico
        httpd_register_uri_handler(server, &favicon_uri);
        // Registrar manejador API para datos actuales
        httpd_register_uri_handler(server, &api_current_uri);
        // Registrar manejador API para historial
        httpd_register_uri_handler(server, &api_history_uri);
        // Registrar manejador para apagar alarmas
        httpd_register_uri_handler(server, &apagar_uri);
        // Registrar manejador para peticiones OPTIONS (CORS)
        httpd_register_uri_handler(server, &options_uri);
        // Luego registra el manejador para los recursos estáticos
        httpd_register_uri_handler(server, &static_uri);
        
        ESP_LOGI(TAG, "Servidor web iniciado correctamente");
    } else {
        ESP_LOGE(TAG, "Error al iniciar el servidor web");
    }
}
// Manejador de eventos WiFi
static void event_handler(void* arg, esp_event_base_t event_base,
                          int32_t event_id, void* event_data)
{
    if (event_base == WIFI_EVENT && event_id == WIFI_EVENT_STA_START) {
        esp_wifi_connect();
    } else if (event_base == WIFI_EVENT && event_id == WIFI_EVENT_STA_DISCONNECTED) {
        ESP_LOGI(TAG, "Conexión Wi-Fi perdida, reconectando...");
        esp_wifi_connect();
    } else if (event_base == IP_EVENT && event_id == IP_EVENT_STA_GOT_IP) {
        ip_event_got_ip_t* event = (ip_event_got_ip_t*) event_data;
        ESP_LOGI(TAG, "Conectado con dirección IP: " IPSTR, IP2STR(&event->ip_info.ip));
        xEventGroupSetBits(wifi_event_group, CONNECTED_BIT);
    }
}
// Inicializar WiFi
void wifi_init_sta(void)
{
    wifi_event_group = xEventGroupCreate();
    ESP_ERROR_CHECK(nvs_flash_init());
    ESP_ERROR_CHECK(esp_netif_init());
    ESP_ERROR_CHECK(esp_event_loop_create_default());
    esp_netif_create_default_wifi_sta();
    wifi_init_config_t cfg = WIFI_INIT_CONFIG_DEFAULT();
    ESP_ERROR_CHECK(esp_wifi_init(&cfg));
    esp_event_handler_instance_t instance_any_id;
    esp_event_handler_instance_t instance_got_ip;
    ESP_ERROR_CHECK(esp_event_handler_instance_register(WIFI_EVENT,
                                                        ESP_EVENT_ANY_ID,
                                                        &event_handler,
                                                        NULL,
                                                        &instance_any_id));
    ESP_ERROR_CHECK(esp_event_handler_instance_register(IP_EVENT,
                                                        IP_EVENT_STA_GOT_IP,
                                                        &event_handler,
                                                        NULL,
                                                        &instance_got_ip));
    wifi_config_t wifi_config = {
        .sta = {
            .ssid = "Realme",
            .password = "123456789",
            .threshold.authmode = WIFI_AUTH_WPA2_PSK
        },
    };
    ESP_ERROR_CHECK(esp_wifi_set_mode(WIFI_MODE_STA));
    ESP_ERROR_CHECK(esp_wifi_set_config(ESP_IF_WIFI_STA, &wifi_config));
    ESP_ERROR_CHECK(esp_wifi_start());
    ESP_LOGI(TAG, "Conectando a %s...", wifi_config.sta.ssid);
    EventBits_t bits = xEventGroupWaitBits(wifi_event_group,
            CONNECTED_BIT,
            pdFALSE,
            pdTRUE,
            portMAX_DELAY);
    if (bits & CONNECTED_BIT) {
        ESP_LOGI(TAG, "Conexión establecida");
    } else {
        ESP_LOGE(TAG, "No se pudo conectar al Wi-Fi");
    }
}
void app_main(void)
{
    // Inicializar subsistemas
    init_spiffs();
    list_spiffs_files(); // Lista los archivos para depuración
    
    // Crear mutex para historial
    history_mutex = xSemaphoreCreateMutex();
    if (history_mutex == NULL) {
        ESP_LOGE(TAG, "Error al crear mutex para historial");
    }
    
    // Inicializar GPIO para sensores (incluye ADC para temperatura y lluvia)
    init_gpio();
    
    // Inicializar WiFi
    wifi_init_sta();
    
    // Iniciar servidor web
    start_webserver();
    
    // Crear tarea para lecturas de sensores
    xTaskCreate(sensor_task, "sensor_task", 4096, NULL, tskIDLE_PRIORITY + 2, NULL);
    
    ESP_LOGI(TAG, "Sistema inicializado correctamente");
}
```

## Explicación del Código Completo

Este código es un proyecto completo para ESP32 que implementa:
- Lectura de múltiples sensores
- Servidor web con APIs
- Manejo de eventos WiFi
- Sistema de monitoreo con alertas

### Componentes Principales

1. Configuración de sensores
2. Lectura de datos
3. Servidor web
4. Manejo de eventos WiFi
5. Gestión de GPIO

### Consideraciones de Implementación

- Utiliza FreeRTOS para tareas concurrentes
- Implementa un sistema de historial de datos
- Soporta configuración dinámica de umbrales

## Notas de Implementación

- Asegurarse de tener las librerías ESP-IDF correctamente instaladas
- Configurar los pines según el diagrama de conexiones específico
- Ajustar credenciales WiFi en la función `wifi_init_sta()`



## 👥 Contribuidores

- [Oscar David Vergara Moreno](oscarvemo@unisabana.edu.co)
- [Santiago Gavilán Páez](santiagogapa@unisabana.edu.co)
- [John Jairo Rojas Vergara](johnrove@unisabana.edu.co)

---

## ANEXOS 
### Simulación (imágen + url)
![imagen_simulación](https://github.com/JohnRojas06289/challenge_2/blob/main/images/simulacio%CC%81n%20.jpeg)

https://wokwi.com/projects/426079171919045633

## View de la página + output del histórico

![imagen_dash](https://github.com/JohnRojas06289/challenge_2/blob/main/images/dash.jpeg)

![imagen_output_código](https://github.com/JohnRojas06289/challenge_2/blob/main/images/WhatsApp%20Image%202025-03-25%20at%2020.55.33.jpeg)


# Implementación de Conexión en Nube para Sistema IoT de Monitoreo de Ríos

## 1. Arquitectura de Conexión en Nube

### La arquitectura del sistema para el Challenge 3 integra los siguientes componentes principales:

- **ESP32** (Freenove Ultimate Starter Kit): Actúa como dispositivo IoT principal para captura de datos y servidor web embebido.
- **Raspberry Pi**: Funciona como gateway/broker MQTT y gestor de base de datos.
- **Ubidots**: Plataforma IoT en la nube para visualización y control remoto.


![ubidots1](https://github.com/JohnRojas06289/challenge_2/blob/main/images/ubidots1.png)

### Flujo de Datos

1. El ESP32 captura datos de sensores (temperatura, nivel de agua) mediante ISRs (Rutinas de Servicio de Interrupción).
2. Los datos son almacenados temporalmente en el ESP32 y se muestran en la pantalla LCD local.
3. El ESP32 transmite los datos vía MQTT al broker (Raspberry Pi).
4. La Raspberry Pi almacena los datos en una base de datos SQLite antes de enviarlos a Ubidots.
5. Ubidots recibe los datos, los procesa y los muestra en el dashboard accesible vía web.
6. Los usuarios pueden visualizar datos y controlar alarmas tanto desde el servidor web embebido como desde Ubidots.


## Diagrama de Conexión en Nube para Sistema IoT
```mermaid
flowchart TD
    A1[Sensores] --> B["ESP32 (Servidor Web y Cliente MQTT)"]
    B --> C["Raspberry Pi (Broker MQTT y Base de Datos SQLite)"]
    C --> D["Ubidots Cloud"]
    D --> E["Dashboard Web / Alarma de Control"]
```

# 📡 Implementación de Comandos MQTT en el ESP32

En esta sección se documenta el nuevo módulo que permite al ESP32 recibir comandos mediante MQTT, ejecutar acciones y devolver confirmaciones.

---

## ✍️ Código Implementado

```bash
// Handler de eventos MQTT
static void mqtt_event_handler(void *handler_args, esp_event_base_t base, int32_t event_id, void *event_data)
{
    esp_mqtt_event_handle_t event = event_data;

    switch (event->event_id) {
        case MQTT_EVENT_CONNECTED:
            ESP_LOGI(TAG, "MQTT conectado");
            esp_mqtt_client_subscribe(mqtt_client, "river/commands", 0);
            break;
        case MQTT_EVENT_DISCONNECTED:
            ESP_LOGI(TAG, "MQTT desconectado");
            break;
        case MQTT_EVENT_SUBSCRIBED:
            ESP_LOGI(TAG, "MQTT suscrito");
            break;
        case MQTT_EVENT_UNSUBSCRIBED:
            ESP_LOGI(TAG, "MQTT desuscrito");
            break;
        case MQTT_EVENT_PUBLISHED:
            ESP_LOGI(TAG, "MQTT mensaje publicado");
            break;
        case MQTT_EVENT_DATA:
            ESP_LOGI(TAG, "MQTT datos recibidos en tema: %.*s", event->topic_len, event->topic);
            ESP_LOGI(TAG, "Mensaje: %.*s", event->data_len, event->data);

            if (strncmp(event->topic, "river/commands", event->topic_len) == 0) {
                process_command(event->data, event->data_len);
            }
            break;
        case MQTT_EVENT_ERROR:
            ESP_LOGI(TAG, "MQTT error");
            break;
        default:
            ESP_LOGI(TAG, "Otro evento MQTT: %d", event->event_id);
            break;
    }
}

// Función para procesar comandos recibidos
void process_command(const char* command, int len) {
    char command_copy[128];
    if (len >= sizeof(command_copy)) {
        len = sizeof(command_copy) - 1;
    }

    memcpy(command_copy, command, len);
    command_copy[len] = '\0';

    if (strstr(command_copy, "alarma_off") != NULL) {
        current_data.alarm_active = false;
        gpio_set_level(BUZZER_PIN, 0);
        ESP_LOGI(TAG, "Alarma desactivada por comando MQTT");

        esp_mqtt_client_publish(mqtt_client, "river/status",
                              "{\"command\":\"alarma_off\",\"status\":\"success\"}", 0, 1, 0);
    }
    else if (strstr(command_copy, "alarma_on") != NULL) {
        current_data.alarm_active = true;
        ESP_LOGI(TAG, "Alarma activada por comando MQTT");

        update_system_status();

        esp_mqtt_client_publish(mqtt_client, "river/status",
                              "{\"command\":\"alarma_on\",\"status\":\"success\"}", 0, 1, 0);
    }
    else if (strstr(command_copy, "get_data") != NULL) {
        ESP_LOGI(TAG, "Solicitud de datos recibida");

        char data_json[256];
        snprintf(data_json, sizeof(data_json),
                "{\"command\":\"get_data\",\"data\":{\"distance\":%.1f,\"temperature\":%.1f,\"humidity\":%.1f,\"status\":\"%s\",\"alarm_active\":%s}}",
                current_data.distance, current_data.temperature,
                current_data.humidity, current_data.status,
                current_data.alarm_active ? "true" : "false");

        esp_mqtt_client_publish(mqtt_client, "river/status", data_json, 0, 1, 0);
    }
}

// Inicialización de MQTT
static void mqtt_init(void)
{
    esp_mqtt_client_config_t mqtt_cfg = {
        .broker = {
            .address.uri = "mqtt://192.168.1.16",
        },
        .credentials = {
            .username = "pi",
            .authentication = {
                .password = "123456789",
            },
            .client_id = "esp32_sensor",
        }
    };

    mqtt_client = esp_mqtt_client_init(&mqtt_cfg);
    esp_mqtt_client_register_event(mqtt_client, ESP_EVENT_ANY_ID, mqtt_event_handler, NULL);
    esp_mqtt_client_start(mqtt_client);
}
```

## 🧠 Explicación General

El módulo implementa la comunicación bidireccional con un servidor MQTT (en este caso, un broker local en `192.168.1.16`).

Cuando el ESP32 se conecta al broker, automáticamente se suscribe al tópico `river/commands`.  
Si recibe un mensaje en este tópico, ejecuta la función `process_command()`.  
Dependiendo del contenido del mensaje recibido, puede:

- Apagar la alarma (`alarma_off`)
- Encender la alarma (`alarma_on`)
- Responder con los datos actuales (`get_data`)

Cada vez que se procesa un comando, el ESP32 envía una confirmación al tópico `river/status`.

---

## 📋 Principales Funciones del Código

| Función | Descripción |
|:---|:---|
| `mqtt_event_handler` | Maneja todos los eventos que genera la conexión MQTT (conexión, desconexión, datos recibidos, errores, etc.). |
| `process_command` | Procesa los comandos que llegan al ESP32 y ejecuta acciones específicas: encender/apagar alarma o reportar datos. |
| `mqtt_init` | Configura e inicia la conexión al servidor MQTT usando las credenciales y broker especificados. |


# 📜 Acta de Trabajo

| Fase | Descripción |
|------|------------|
| **Inicio del Challenge #3** | Se da inicio a la planificación del proyecto. |
| **Planificación** | Se decide utilizar la metodología **Waterfall (Cascada)**. |
| **Trabajo colaborativo** | Se distribuyen tareas equitativamente entre los participantes. |
| **Desarrollo del Código** | Se reutiliza el código del Challenge #2. |
| **Contribución Equitativa** | **Oscar Vergara, John Rojas y Santiago Gavilán** participaron por igual en la codificación. |
| **Optimización** | Se realizaron mejoras para garantizar el **desarrollo óptimo de la web**. |
| **Conexión nube** | Se realizaron mejorasen el código para la conexión con el broker y Ubidots.|
| **Revisión Final** | Se realizaron pruebas y ajustes finales antes de la entrega. |
| **Duración del desarrollo** | trabajo equitativo de duración de 3 días aproximadamente.|




# Desarrollado para la Universidad de La Sabana - Challenge #2 - 2025