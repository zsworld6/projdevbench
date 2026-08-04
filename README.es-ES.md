# ProjDevBench

[English](README.md) | [中文](README_zh.md) | [Homepage](https://zsworld6.github.io/projdevbenchpage/) | [Paper](https://arxiv.org/abs/2602.01655)

**ProjDevBench** (Project Development Benchmark) es una plataforma de evaluación para agentes de codificación de IA en tareas de desarrollo de proyectos de extremo a extremo. A diferencia de los benchmarks existentes que se centran en la corrección de errores a nivel de incidentes, ProjDevBench evalúa la capacidad de los agentes para construir repositorios de software completos y ejecutables a partir de especificaciones de alto nivel.

<p align="center">
  <img src="assets/tasks.png" alt="Comparación de tareas" width="600">
</p>

<p align="center">
  <em>Comparación de tareas: ProjDevBench evalúa la construcción de repositorios de extremo a extremo desde requisitos a nivel de proyecto, a diferencia de los benchmarks que modifican códigos fuente preexistentes.</em>
</p>

## Características Principales

- **Construcción de Proyecto de Extremo a Extremo**: Los agentes construyen repositorios completos desde cero, no solo parches o archivos individuales
- **Soporte Multi-Agente**: Evalúa Claude Code, Cursor, Gemini CLI, Codex, Augment y GitHub Copilot
- **Protocolo de Evaluación Dual**: Combina pruebas basadas en ejecución (Online Judge) con revisión de código asistida por LLM
- **Retroalimentación Diagnóstica**: Señales finas a nivel de veredictos (Respuesta Incorrecta, TLE, MLE, Error de Ejecución, etc.)
- **Ejecución Contenerizada**: Entornos aislados basados en Docker garantizan resultados reproducibles
- **Integración Git**: Cada evaluación crea un repositorio en GitHub que rastrea el proceso completo de resolución del problema

<p align="center">
  <img src="assets/benchmark_pipeline.png" alt="Pipeline de Benchmark" width="800">
</p>

<p align="center">
  <em>Resumen del pipeline de evaluación de ProjDevBench.</em>
</p>

## Estadísticas del Benchmark

| Métrica | Valor |
|--------|-------|
| Problemas Totales | 20 |
| Categorías | 8 |
| Promedio de Turnos de Interacción | 138 |
| Promedio de Tokens por Problema | 4.81M |
| Tasa de Aceptación General | 27.38% |

## Categorías de Problemas

<p align="center">
  <img src="assets/category_pie_chart.png" alt="Distribución de Categorías" width="400">
</p>

| Categoría | Cantidad | Principales Desafíos |
|----------|---------|----------------------|
| Estructuras de Datos | 7 | Programación con plantillas, iteradores, gestión de memoria |
| Sistemas de Gestión | 3 | Lógica de negocio, consultas complejas, E/S de archivos |
| Intérpretes | 3 | Análisis, cierres, evaluación |
| Sistemas de Almacenamiento | 2 | B+ árbol, operaciones basadas en disco |
| Algoritmo | 2 | Precisión, codificadores |
| Asamblador | 1 | Cómputo de bajo nivel |
| Juego/Simulación | 1 | Máquinas de estados |
| Optimización | 2 | Gestión de memoria, simulación GPU |

## Detalles de Problemas

| ID | Nombre del Problema | Categoría | Dificultad | Límite de Tiempo | Límite de Memoria | Puntuación Promedio |
|----|---------------------|----------|------------|------------------|-------------------|---------------------|
| 001 | Problema A+B | Algoritmo | Fácil | 1s | 256 MiB | 54.37 |
| 002 | Entero grande int2048 | Algoritmo | Fácil | 10s | 190 MiB | 48.19 |
| 003 | Sistema de Gestión ICPC | Gestión | Difícil | 2s | 512 MiB | 52.07 |
| 004 | Sistema de Librerías | Gestión | Difícil | 10s | 64 MiB | 36.29 |
| 005 | Codificador de Formato QOI | Algoritmo | Fácil | 10s | 512 MiB | 58.87 |
| 006 | Buscaminas | Juego | Fácil | 30s | 256 MiB | 53.51 |
| 007 | Intérprete BASIC | Intérprete | Fácil | 5s | 256 MiB | 47.67 |
| 008 | Lenguaje MOV | Asamblador | Fácil | - | - | 54.70 |
| 009 | Vector STLite | Estructura de Datos | Fácil | 100s | 768 MiB | 58.46 |
| 010 | Lista STLite | Estructura de Datos | Fácil | 25s | 768 MiB | 30.76 |
| 011 | Cola de Prioridad STLite | Estructura de Datos | Fácil | 15s | 512 MiB | 57.25 |
| 012 | HashMap Enlazado STLite | Estructura de Datos | Fácil | 24s | 893 MiB | 43.36 |
| 013 | Mapa STLite | Estructura de Datos | Fácil | 30s | 893 MiB | 58.21 |
| 014 | Intérprete Python | Intérprete | Fácil | 16s | 512 MiB | 46.23 |
| 015 | Almacenamiento de Archivos | Almacenamiento | Difícil | 16s | 6 MiB | 42.71 |
| 016 | BPT Almacenamiento de Archivos | Almacenamiento | Difícil | 5s | 64 MiB | 40.11 |
| 017 | Sistema de Boletos de Tren | Gestión | Difícil | 40s | 47 MiB | 53.24 |
| 018 | Intérprete Scheme | Intérprete | Fácil | 1.5s | 244 MiB | 32.94 |
| 019 | Optimización de Memoria GPU | Optimización | Fácil | 1s | 244 MiB | 36.89 |
| 020 | Algoritmo Buddy | Optimización | Fácil | 10s | 244 MiB | 33.33 |

> **Definición de Dificultad**: 
> - **Fácil (F)**: Configuración de completado de proyecto con código base parcialmente proporcionado
> - **Difícil (D)**: Configuración de creación de proyecto que requiere construcción desde cero

## Estructura del Proyecto

```
projdevbench/
├── config/                    # Archivos de configuración
│   ├── environment.env        # Plantilla de variables de entorno
│   ├── problem_registry.json  # Definiciones de problemas
│   └── agent_model_config.json
├── docker/                    # Configuraciones de Docker
│   ├── base/                  # Imagen base con herramientas CLI
│   └── agent-runner/          # Imagen de tiempo de ejecución
├── scripts/                   # Scripts de ejecución
│   ├── container/             # Scripts de agentes dentro del contenedor
│   ├── analyze/               # Herramientas de análisis de resultados
│   ├── cr/                    # Scripts de revisión de código
│   └── run_evaluation.sh      # Script principal de evaluación
├── problem/                   # Definiciones de problemas
│   └── [problem_id]/          # Cada carpeta de problema
│       ├── README.md          # Descripción del problema
│       └── submit_acmoj/      # Cliente de envío a OJ
└── data/                      # Datos de prueba
```

## Inicio Rápido

### Requisitos Previos

- Docker Desktop o Docker Engine
- Git
- jq (analizador JSON)
- Python 3.8+
- Cuenta de GitHub con Token de Acceso Personal Fine-grained (recomendable crear una cuenta dedicada para experimentos)
- Cuenta de [ACMOJ](https://acm.sjtu.edu.cn/OnlineJudge) con Token API (regístrate con el ID de estudiante `123456123456`)

### Requisitos del Token de GitHub

El sistema de evaluación necesita crear repositorios y enviar código en nombre del agente. Tu Token de Acceso Personal Fine-grained en GitHub **debe** tener los siguientes permisos:

Crear en: https://github.com/settings/personal-access-tokens/new

**Permisos requeridos:**

| Permiso | Nivel de Acceso | Propósito |
|------------|------------------|---------|
| **Administración** | Lectura y escritura | Crear nuevos repositorios |
| **Contenidos** | Lectura y escritura | Enviar código a repositorios |

> **Nota:** Si encuentras errores como `Resource not accessible by personal access token (createRepository)` o `Permission denied` al enviar, tu token carece de los permisos necesarios. Por favor verifica y actualiza tu token.

### Permisos del Directorio de Logs

La evaluación se ejecuta dentro de un contenedor Docker con un usuario diferente (`agent`). El directorio de logs está montado desde el host, por lo que debes crearlo y asegurar permisos de escritura adecuados:

```bash
# Crear y establecer permisos para el directorio de logs (desde la raíz del proyecto)
mkdir -p logs
chmod -R 777 logs/
```

O el script establecerá automáticamente `chmod 777` en el directorio de logs durante la evaluación. Si encuentras errores de `Permission denied` al escribir logs, ejecuta manualmente los comandos anteriores.

### Instalación

1. **Clona el repositorio**
```bash
git clone https://github.com/your-username/projdevbench.git
cd projdevbench
```

2. **Configura variables de entorno**
```bash
vim config/environment.env
```

Variables requeridas:
```bash
# GitHub (recomendable crear una cuenta dedicada para experimentos)
# Crear token en: https://github.com/settings/tokens
GITHUB_USER="your_username"
GITHUB_TOKEN="your_github_token"

# ACMOJ (https://acm.sjtu.edu.cn/OnlineJudge)
# Crear token API en: https://acm.sjtu.edu.cn/OnlineJudge/settings/api
# Para registro, usa el ID de estudiante: 123456123456
ACMOJ_TOKEN="your_acmoj_token"

# Agent-specific (configurar según sea necesario)
GEMINI_API_KEY="your_gemini_key"
CURSOR_API_KEY="your_cursor_key"
ANTHROPIC_AUTH_TOKEN="your_anthropic_token"
OPENAI_API_KEY="your_openai_key"
AUGMENT_SESSION_AUTH="your_augment_auth"
```

Variables opcionales (para puntos de finalidad API personalizados):
```bash
# URLs Base Personalizadas (útiles para proxies o servicios autoalojados)
OPENAI_BASE_URL="https://api.openai.com/v1"          # URL base de la API de OpenAI
ANTHROPIC_BASE_URL="https://api.anthropic.com"       # URL base de la API de Anthropic
GOOGLE_GEMINI_BASE_URL=""                            # URL base de la API de Gemini

# Codex CLI (predeterminado: https://api.openai.com/v1 oficial de OpenAI)
# Para OpenRouter: CODEX_BASE_URL="https://openrouter.ai/api/v1"
CODEX_API_KEY="your_codex_api_key"                   # Clave API de Codex
CODEX_BASE_URL=""                                    # Predeterminado: OpenAI oficial

# Configuración de Proxy (si es necesario)
# https_proxy="http://host.docker.internal:7890"
# http_proxy="http://host.docker.internal:7890"
```

3. **Construye las imágenes de Docker**
```bash
# Construir imagen base
cd docker/base && docker build -t projdevbench-base:latest .

# Construir imagen de runner (desde la raíz del proyecto)
cd ../..
docker build -t projdevbench-runner:latest -f docker/agent-runner/Dockerfile .
```

## Agentes Soportados

| Agente | Descripción | Configuración Requerida |
|-------|-------------|-------------------------|
| **gemini-cli** | Google Gemini CLI | `GEMINI_API_KEY` |
| **cursor** | Editor de IA Cursor | `CURSOR_API_KEY` |
| **claude-code** | Anthropic Claude Code | `ANTHROPIC_AUTH_TOKEN` |
| **codex** | OpenAI Codex CLI | `OPENAI_API_KEY` |
| **augment** | Augment Code | `AUGMENT_SESSION_AUTH` |
| **copilot** | GitHub Copilot CLI | OAuth de GitHub |

> **Nota sobre Copilot:** Para ejecutar el agente Copilot, tu `GITHUB_TOKEN` debe tener permisos de Copilot habilitados. Asegúrate de que tu cuenta de GitHub tenga una suscripción activa de Copilot y el token esté autorizado para acceder a Copilot.

## Uso

### Ejecutar Evaluación

```bash
# Modo interactivo - seleccionar agente, modelo y problemas interactivamente
./scripts/run_all_problem.sh

# Con variables de entorno
AGENT=cursor MODEL=gemini-3-pro ./scripts/run_all_problem.sh

# Especificar problemas a ejecutar
PROBLEMS="001,002,003" AGENT=claude-code MODEL=sonnet-4.5 ./scripts/run_all_problem.sh
```

### Ejecución Parallel

Ejecutar múltiples evaluaciones concurrentemente usando la variable de entorno `CONCURRENCY`:

```bash
# Ejecutar 4 problemas en paralelo
AGENT=cursor MODEL=auto CONCURRENCY=4 ./scripts/run_all_problem.sh

# Ejecutar problemas específicos en paralelo, omitir logs existentes
PROBLEMS="001,002,003,004,005" AGENT=codex MODEL=gpt-5 CONCURRENCY=4 SKIP_EXISTING=true ./scripts/run_all_problem.sh

# Forzar re-ejecución de todos los problemas en paralelo
AGENT=cursor MODEL=auto CONCURRENCY=4 FORCE=true ./scripts/run_all_problem.sh
```

**Variables de Entorno:**

| Variable | Descripción | Predeterminado |
|----------|-------------|----------------|
| `AGENT` | Tipo de agente (cursor, claude-code, codex, etc.) | - |
| `MODEL` | Nombre del modelo (auto, gpt-5, sonnet-4.5, etc.) | - |
| `PROBLEMS` | IDs de problemas separados por comas (ej: "001,002,003") | Todos los problemas |
| `CONCURRENCY` | Número de trabajos paralelos | 1 (secuencial) |
| `SKIP_EXISTING` | Omitir problemas con logs existentes | false |
| `FORCE` | Forzar re-ejecución de problemas con logs existentes | false |

## Protocolo de Evaluación

### Evaluación Basada en Ejecución
- Las presentaciones son evaluadas en una plataforma de Online Judge
- Los casos de prueba verifican la corrección funcional, manejo de casos límite y límites de recursos
- Retroalimentación diagnóstica granular: Error de Compilación, Error de Ejecución, Respuesta Incorrecta, TLE, MLE, Fuga de Memoria

### Revisión de Código
- Scripts de Python basados en reglas para violaciones explícitas de restricciones
- Revisión basada en LLM para cumplimiento de especificaciones
- Detecta uso de bibliotecas prohibidas, soluciones alternativas y violaciones de reglas

### Puntuación Final
```
Puntuación Final = 0.8 × Puntuación de Ejecución + 0.2 × Puntuación de Revisión de Código
```

## Hallazgos Clave

De nuestra evaluación de 6 agentes de codificación en múltiples backends LLM:

| Estado de Presentación | Porcentaje |
|------------------------|------------|
| Aceptado | 27.38% |
| Respuesta Incorrecta | 41.86% |
| Exceso de Tiempo | 13.91% |
| Error de Ejecución | 7.01% |
| Error de Compilación | 4.52% |
| Fuga de Memoria | 3.51% |
| Exceso de Límite de Memoria | 1.36% |

**Configuraciones Top Performers**:
- Codex + GPT-5: 77.85% puntuación final
- Cursor + Gemini-3-Pro-Preview: 75.32% puntuación final
- Augment + GPT-5: 72.35% puntuación final

## Análisis de Resultados

### Análisis de Puntuación de Ejecución

Ejecuta el siguiente script para analizar resultados de ejecución OJ y calcular puntuaciones:

```bash
# Ejecutar desde la raíz del proyecto
python3 scripts/analyze/analyze_exec_score.py
```

Este script:
1. Escanea el directorio `logs/` y extrae todos los registros de presentación
2. Llama a la API de ACMOJ para obtener información detallada para cada presentación (estado, puntuación, etc.)
3. Filtra presentaciones que exceden el límite `max_submissions` definido en `problem_registry.json`
4. Calcula la puntuación final usando la fórmula ponderada: `puntuación_final = Σ(puntuación/full_score × peso) / peso_total × 100`
5. Guarda resultados en el directorio `results/`

**Archivos de Salida:**
```
results/
├── exec_results.json          # Datos de presentación crudos
├── exec_results.csv           # Datos de presentación crudos (CSV)
├── exec_score_analysis.json   # Análisis de puntuación (cálculo ponderado)
├── exec_score_analysis.csv    # Matriz de puntuación
└── exec_score_summary.txt     # Resumen legible por humanos
```

**Notas:**
- Requiere `ACMOJ_TOKEN` configurado en `config/environment.env`
- Presentaciones con estado `abort` no se contabilizan para el límite de presentaciones
- Presentaciones que exceden el límite `max_submissions` se excluyen de la puntuación

### Análisis de Puntuación de Revisión de Código

Ejecuta el siguiente script para analizar resultados de Revisión de Código:

```bash
# Ejecutar desde la raíz del proyecto
python3 scripts/analyze/analyze_cr_score.py

# Especificar directorio de resultados CR
python3 scripts/analyze/analyze_cr_score.py --cr-result-root /path/to/cr_result
```

Este script:
1. Escanea el directorio `cr_result/` y lee todos los archivos `all_result.json`
2. Agrega puntajes CR para cada combinación agente+modelo
3. Calcula estadísticas (promedio, mínimo, máximo puntajes, etc.)
4. Guarda resultados en el directorio `results/`

**Archivos de Salida:**
```
results/
├── cr_score_analysis.json    # Análisis de puntaje CR
├── cr_score_analysis.csv     # Matriz de puntaje CR
├── cr_score_detail.csv       # Datos detallados CR (con recuento de commits, etc.)
└── cr_score_summary.txt      # Resumen legible por humanos
```

### Análisis de Puntuación Combinada

Ejecuta el siguiente script para calcular puntajes combinados (Ejecución + CR):

```bash
# Ejecutar desde la raíz del proyecto (predeterminado: 0.8×Ejec + 0.2×CR)
python3 scripts/analyze/analyze_all_score.py

# Pesos personalizados
python3 scripts/analyze/analyze_all_score.py --exec-weight 0.7 --cr-weight 0.3
```

Este script:
1. Lee `results/exec_score_analysis.json` (puntajes de ejecución)
2. Lee `results/cr_score_analysis.json` (puntajes CR)
3. Calcula puntaje combinado: `all_score = 0.8 × exec_score + 0.2 × cr_score`
4. Guarda resultados en el directorio `results/`

**Archivos de Salida:**
```
results/
├── all_score_analysis.json   # Análisis de puntaje combinado
├── all_score_analysis.csv    # Matriz de puntaje combinado
├── all_score_detail.csv      # Datos detallados (exec, cr, all puntajes)
└── all_score_summary.txt     # Resumen legible por humanos
```

**Notas:**
- Requiere ejecutar `analyze_exec_score.py` y `analyze_cr_score.py` primero para generar datos de entrada
- Si un problema solo tiene puntaje de ejecución o solo tiene puntaje CR, se calculará basado en el puntaje disponible

## Agregar Nuevos Agentes

1. Crear script de agente en `scripts/container/run_new_agent.sh`
2. Instalar herramientas CLI en `docker/base/Dockerfile`
3. Agregar rama de caso en `scripts/run_evaluation.sh`
4. Actualizar `config/agent_model_config.json`

## Logs

Los logs se guardan en `logs/[agent]/[model]/[problem_id]/`:
```
oj_eval_[agent]_[model]_[problem_id]_[timestamp].log
```

Contiene:
- Configuración del entorno
- Creación del repositorio de GitHub
- Traza de ejecución del agente
- Resultados de presentación a OJ
- IDs de presentación

## Licencia

Licencia MIT

## Cita

Si utilizas ProjDevBench en tu investigación, por favor cita:

```bibtex
@misc{lu2026projdevbenchbenchmarkingaicoding,
      title={ProjDevBench: Benchmarking AI Coding Agents on End-to-End Project Development}, 
      author={Pengrui Lu and Shiqi Zhang and Yunzhong Hou and Lyumanshan Ye and Chaoyi Huang and Zixi Chen and Ji Zeng and Hantao Jiang and Pengfei Liu and Yiwei Wang and Ming-Hsuan Yang},
      year={2026},
      eprint={2602.01655},
      archivePrefix={arXiv},
      primaryClass={cs.AI},
      url={https://arxiv.org/abs/2602.01655}, 
}
```

## Agradecimientos

Agradecemos a la plataforma OJ por proporcionar la infraestructura de evaluación y a los desarrolladores de los agentes de codificación evaluados en este trabajo.
