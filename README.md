# 🌦️ Estación Meteorológica IoT — ESP32 + DHT22

Proyecto académico SEM4 — CSE6011 Advanced Computer Structures
Autora: **Nelly Parrado** — BIU (Broward International University)

## 📡 ¿Qué hace?

Una estación meteorológica simulada en **Wokwi** (ESP32 + sensor DHT22) que mide
temperatura y humedad cada 20 segundos y envía los datos a **4 destinos**:

| Destino | Función |
|---|---|
| **Arduino Cloud** | Dashboard en vivo con medidores (Gauge) y gráficas (Chart) |
| **ThingSpeak** | Canal histórico con gráficas |
| **Supabase** | Base de datos PostgreSQL (tabla `datos_sensor`) |
| **Firebase RTDB** | Nodo `ultima` (última medición) + nodo `historial` (acumulado) |

La fecha y hora se obtienen por **NTP** (servidor de hora por internet).

## 📁 Archivos

| Archivo | Descripción |
|---|---|
| `sketch.ino` | Código principal del ESP32 |
| `thingProperties.h` | Configuración del dispositivo en Arduino Cloud (generado automáticamente) |
| `diagram.json` | Circuito de Wokwi (ESP32 + DHT22 en GPIO 15) |
| `arduino_secrets.h` | **Plantilla** con marcadores — NO contiene claves reales |
| `.gitignore` | Excluye el `arduino_secrets.h` real del repositorio |
| `reglas.json` | Reglas de seguridad de Firebase Realtime Database |

## 🔐 Seguridad de las credenciales

Todas las claves (Arduino Cloud, ThingSpeak, Supabase, Firebase) se concentran en
`arduino_secrets.h`, **excluido del repositorio** mediante `.gitignore`.

Para ejecutar el proyecto:

1. Copia la plantilla `arduino_secrets.h`
2. Reemplaza los marcadores (`TU_DEVICE_ID`, `TU_WRITE_API_KEY`, etc.) con tus propias credenciales
3. Abre el proyecto en [Wokwi](https://wokwi.com) y ejecuta la simulación

## 🔥 Firebase — reglas de seguridad

Las reglas (`reglas.json`) exigen una sesión autenticada (`auth != null`) para leer
y escribir, y el nodo `historial` es de solo-insertar, para proteger los datos
históricos contra modificaciones o borrados.
