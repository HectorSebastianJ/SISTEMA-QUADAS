<div align="center">

# QUADAS Multi-Framework Risk of Bias Evaluator

**Herramienta web gratuita y de código abierto para evaluar la calidad metodológica de estudios de precisión diagnóstica en revisiones sistemáticas, con QUADAS-2, QUADAS-3 o un marco personalizado.**

[![Demo](https://img.shields.io/badge/demo-proyecto--quadas.vercel.app-0a7cff?style=flat-square)](https://proyecto-quadas.vercel.app/)
[![Licencia: MIT](https://img.shields.io/badge/Licencia-MIT-green.svg?style=flat-square)](LICENSE)

[**Probar en línea**](https://proyecto-quadas.vercel.app/) · [Read in English](README.md)

</div>

---

> La interfaz de la herramienta está en inglés.

## Funciones principales

- **Tres marcos de evaluación:** QUADAS-2 (2011), QUADAS-3 (2026) y Custom (dominios, preguntas, opciones y colores definidos por ti).
- **Espacios de trabajo y revisiones** independientes.
- **Importación desde CSV** de estudios y, opcionalmente, de la configuración de dominios.
- **Cálculo automático del riesgo de sesgo** a partir de las preguntas de señalización, con **ajuste manual justificado** que queda marcado en las exportaciones.
- **Guardado automático** e indicador de progreso.
- **Gráficas:** traffic light plot, resumen de riesgo de sesgo y resumen de aplicabilidad.
- **Tabla resumen y estadísticas** de la revisión.
- **Exportación** a CSV, Excel, SVG y PNG; vista de impresión.
- **Guía integrada** con las reglas de cálculo y un flujo de trabajo de siete pasos.

## Uso

**En línea:** abre https://proyecto-quadas.vercel.app/ — no requiere instalación ni cuenta.

**Local:**

```bash
git clone https://github.com/HectorSebastianJ/SISTEMA-QUADAS.git
cd SISTEMA-QUADAS
python3 -m http.server 8000
# abre http://localhost:8000
```

## Contribuir

Lee [CONTRIBUTING.md](CONTRIBUTING.md). Los reportes de errores y sugerencias se reciben en [Issues](../../issues).

## Aviso

Proyecto independiente, **sin afiliación ni respaldo** de los autores de QUADAS-2 o QUADAS-3. Los instrumentos QUADAS pertenecen a sus autores; este software solo ofrece una interfaz para aplicarlos.

## Autores

- **Hector Sebastian Jimenez Jimenez** — desarrollo · [Orion Studio](https://orionstudiohq.com)
- **Jorge Fernando Ambros Antemate** — asesoría metodológica y revisión

## Licencia

[MIT](LICENSE).
