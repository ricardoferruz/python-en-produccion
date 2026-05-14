# Python en Producción — Recursos Complementarios

Este repositorio contiene el material complementario de la trilogía **Python en Producción** de Ricardo Ferruz Quintana: el *Volumen Bonus* en formato descargable y las plantillas de código listas para copiar.

---

## 📥 Descargar el Volumen Bonus

**[⬇️ Descargar Volumen Bonus (PDF)](bonus/volumen-bonus.pdf)**

*Última actualización: 1ª edición · 2026*

El Volumen Bonus *Herramientas del Profesional* es un anexo de referencia rápida pensado para tener al lado del teclado mientras llevas un servicio Python a producción. Contiene:

- **Parte I** — Matriz de decisiones: tablas comparativas de dependencias, frameworks, bases de datos, observabilidad, despliegue, comunicación y resiliencia
- **Parte II** — Ruta de migración en 7 pasos de entorno local a clúster productivo
- **Parte III** — Checklist de readiness con 55 puntos críticos antes de exponer un servicio
- **Parte IV** — Glosario cruzado con la terminología consolidada de los tres libros
- **Parte V** — Índice cruzado de referencias entre los tres libros y el bonus
- **Parte VI** — Plantillas listas para copiar (`pyproject.toml`, `Dockerfile`, CI/CD, K8s, `.gitignore`)
- **Parte VII** — Diagrama de decisión del arquitecto: ¿microservicios o monolito modular?, ¿Kubernetes o algo más simple?
- **Parte VIII** — Plantilla de post-mortem para documentar incidentes con cultura blameless

---

## 📋 Plantillas listas para copiar

Las plantillas del Anexo VI están disponibles aquí como archivos reales. Cópialas a tu proyecto y ajusta los nombres y valores.

| Archivo | Descripción |
|---------|-------------|
| [`plantillas/pyproject.toml`](plantillas/pyproject.toml) | Configuración del proyecto con `uv`, `ruff`, `mypy` y `pytest` |
| [`plantillas/Dockerfile`](plantillas/Dockerfile) | Imagen multi-stage canónica con `uv` y usuario no-root |
| [`plantillas/.github/workflows/ci.yml`](plantillas/.github/workflows/ci.yml) | Pipeline CI completo: tests, lint, build, push firmado con cosign |
| [`plantillas/compose.yml`](plantillas/compose.yml) | Entorno local con servicio + Postgres + Redis |
| [`plantillas/k8s/`](plantillas/k8s/) | Manifiestos mínimos de Kubernetes (Deployment, Service, HPA, PDB) |
| [`plantillas/.gitignore`](plantillas/.gitignore) | `.gitignore` canónico actualizado para el ecosistema de 2026 |

---

## 📚 Sobre la trilogía

**Python en Producción** es una trilogía de tres libros que cubren el oficio completo del desarrollo profesional con Python:

- **Libro 1 — El Artesano**: Código Limpio y Lógica Sólida
- **Libro 2 — El Ingeniero**: Sistemas Robustos y Pipelines de Calidad *(en preparación)*
- **Libro 3 — El Arquitecto**: Arquitecturas Distribuidas y Plataformas a Escala *(en preparación)*

Disponibles en Amazon KDP en formato tapa blanda.

---

## 🐛 Erratas

¿Has encontrado un error en el libro o en el bonus? Repórtalo en [Issues](../../issues) con la etiqueta `errata` indicando:
- Libro y página afectada
- Texto actual
- Corrección propuesta

Las erratas aceptadas se publican en [`erratas.md`](erratas.md) y se incorporan a la siguiente edición.

---

## 📝 Licencia

- El **contenido escrito** del Volumen Bonus está sujeto al copyright del autor (todos los derechos reservados).
- Las **plantillas de código** en `plantillas/` están publicadas bajo [licencia MIT](LICENSE): puedes usarlas, modificarlas y distribuirlas libremente.

---

*Si este material te ha sido útil, considera dejar una reseña del libro en Amazon. Las reseñas honestas son la mejor forma de ayudar a que otros desarrolladores lo encuentren.*
