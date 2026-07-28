# Tokyo Tourist Congestion Analysis

Análisis de la congestión turística en estaciones de Tokyo Metro y Yurikamome usando datos abiertos de la API de ODPT, Python y Power BI.

**ODPT Open Data Challenge 2026**

🇬🇧 [English version](README.md)

---

## El problema

Tokio recibe millones de turistas al año, y muchos se concentran en un puñado de estaciones icónicas. Este proyecto responde una pregunta concreta:

> **¿Cuándo y dónde pueden los turistas moverse por el metro de Tokio sin encontrarse con congestión severa?**

Para responderla, cruza dos variables: la **oferta de transporte** (frecuencia de trenes por hora) y la **demanda turística** (puntos de interés alrededor de cada estación).

---

## Metodología

El indicador central es un **índice de saturación** que relaciona la carga turística de una estación con su capacidad de servicio:

```
índice de saturación = (POIs turísticos / trenes por hora) x 100
```

- Un valor **cercano a 100** indica equilibrio entre demanda y capacidad.
- Un valor **superior a 100** indica que la demanda turística supera la capacidad de servicio de la estación en esa franja horaria: es la señal de congestión que el índice busca detectar.

El índice se calcula por estación, hora (6:00-23:00) y tipo de calendario (día de semana / fin de semana).

---

## Datos

| | |
|---|---|
| **Fuente** | [ODPT API](https://developer.odpt.org) (Open Data for Public Transportation) |
| **Operadores** | Tokyo Metro, Yurikamome |
| **Estaciones** | 11 estaciones turísticas |
| **Registros** | 396 (tras filtrar a horario turístico) |
| **Franja horaria** | 6:00 - 23:00 |
| **Calendarios** | Día de semana y fin de semana / feriado |

**Estaciones analizadas:** Shibuya, Shinjuku, Ueno, Akihabara, Ginza, Asakusa, Meiji-jingumae (Harajuku), Roppongi, Nakameguro, Ikebukuro, Daiba.

Los conteos de POIs turísticos fueron curados manualmente por estación. La estación etiquetada como "Harajuku" corresponde a la parada de metro **Meiji-jingumae (C-03)**, que es la que sirve realmente a esa zona en la red de Tokyo Metro.

---

## Proceso

El análisis sigue tres fases, documentadas en el notebook:

1. **Extracción** - Consultas a la API de ODPT para obtener los horarios de salida de cada estación, por línea y calendario. Cada salida de tren se registra individualmente.

2. **Transformación** - Los horarios se agregan en una tabla de frecuencia (trenes por hora), se cruzan con los conteos de POIs, y se calcula el índice de saturación. Se filtra a horario turístico.

3. **Enriquecimiento** - Se añaden atributos de cada estación: nombre en japonés (kanji), código oficial de estación, línea y operador. Esto prepara el dataset para visualización bilingüe y para integrar más operadores.

---

## Dashboard (Power BI)

El dashboard interactivo incluye:

- **KPIs** - estaciones analizadas, registros, estación más saturada y mejor hora para viajar.
- **Mapa de calor** - saturación por estación y hora, con nombres bilingües (kanji + romaji).
- **Ranking de estaciones** - ordenadas por saturación promedio, con escala de color inspirada en las líneas del metro.
- **Frecuencia de trenes** - comparación día de semana vs. fin de semana.
- **Filtros** - por tipo de estación, calendario y estación.

La paleta de colores está inspirada en los colores oficiales de las líneas de Tokyo Metro y Yurikamome.

---

## Stack técnico

- **Python** (pandas, requests) - extracción y procesamiento
- **Jupyter Notebook** - entorno de análisis
- **Power BI** - dashboard y visualización
- **ODPT API** - fuente de datos abiertos

---

## Cómo reproducirlo

1. Regístrate gratis en [developer.odpt.org](https://developer.odpt.org) para obtener un token de acceso.
2. Guarda el token como variable de entorno:
   ```bash
   export ODPT_ACCESS_TOKEN="tu_token_aqui"
   ```
3. Abre el notebook y ejecútalo por fases.

El notebook no incluye tokens por seguridad: usa variables de entorno o un valor por defecto que debes reemplazar.

---

## Roadmap

- [ ] Integrar datos de **JR East (línea Yamanote)**, disponibles desde agosto 2026. Las estaciones compartidas combinarán la frecuencia de ambos operadores en una sola fila, ya que los POIs son geográficos y no dependen del operador.
- [ ] Publicar el dashboard en Power BI Service.
- [ ] Distintivos visuales de línea en las estaciones.

---

## Autor

**Robin Albarracín** - Estudiante de Data Science Engineering (AIEP, Chile).
Análisis de datos aplicado a turismo y hospitalidad.

[GitHub](https://github.com/Robinalbarracin18)
