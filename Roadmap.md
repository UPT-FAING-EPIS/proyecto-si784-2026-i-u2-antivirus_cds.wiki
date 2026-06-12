# Roadmap Oficial de RustGuard Antivirus

El ciclo de vida de desarrollo de RustGuard está planificado en tres versiones incrementales, enfocadas en ofrecer mayor seguridad y control con cada release.

---

## 🟢 Versión 1.0: Fundación y Protección Base (MVP)
**Estado:** *En Desarrollo Activo (Fase 2 de 16 semanas)*

El objetivo inicial es proveer una protección reactiva local y confiable.

- [x] Arquitectura de Monorepo (Electron + React + Vite).
- [x] Interfaz de Usuario "Frameless" y soporte a Modo Oscuro.
- [x] Motor Antivirus IPC invocando binarios nativos de ClamAV (`clamscan`).
- [ ] Módulo de Persistencia SQLite (`better-sqlite3`) para registrar `scan_history`.
- [ ] Aislamiento de Amenazas (Cuarentena).
- [ ] Watcher Activo en Background (`chokidar`) para monitorear `/Downloads`.
- [ ] Empaquetado de Instaladores de Windows (NSIS).

---

## 🟡 Versión 2.0: Telemetría y Ecosistema en la Nube
**Estado:** *Planificado (Duración estimada: 12 semanas)*

Integración de un backend en la nube utilizando AWS y Terraform para recopilar metadatos y proveer análisis globales.

- [ ] Despliegue de Infraestructura Cloud as Code (Terraform).
- [ ] Endpoints Serverless (AWS Lambda) y API Gateway.
- [ ] Base de Datos de Telemetría (AWS RDS PostgreSQL).
- [ ] Motor local de RustGuard enviando hashes anónimos de amenazas (Opt-in).
- [ ] Panel Web público para visualizar un mapa de calor mundial de amenazas bloqueadas por la comunidad.

---

## 🔴 Versión 3.0: Análisis Heurístico con Machine Learning (Zero-Day)
**Estado:** *Visión Futura (Duración estimada: 16 semanas)*

Evolución del motor hacia la inteligencia artificial, para detectar virus nuevos que aún no existen en la base de firmas de Cisco.

- [ ] Recolección de Datasets limpios y de malware (PE Headers, Entropy).
- [ ] Entrenamiento de un Modelo de Clasificación (Random Forest / Red Neuronal).
- [ ] Exportación del modelo a formato `ONNX`.
- [ ] Inferencia estática y offline incorporada en el pipeline del Watcher de Electron, logrando detección de amenazas de "Día Cero".
