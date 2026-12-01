# 📊 Diagnóstico Financiero PyME

**ES · EN** — *Una app de escritorio 100 % offline que audita, concilia y prepara los datos financieros de una PyME, sin que un solo dato salga de la computadora.*
*A 100 % offline desktop app that audits, reconciles and prepares an SME's financial data — without a single byte leaving the machine.*

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-UI_offline-FF4B4B?logo=streamlit&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-SQL_in--memory-FFF000?logo=duckdb&logoColor=black)
![SQLite](https://img.shields.io/badge/SQLite-local-003B57?logo=sqlite&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-data-150458?logo=pandas&logoColor=white)
![Pytest](https://img.shields.io/badge/pytest-263_passing-0A9EDC?logo=pytest&logoColor=white)
![Offline](https://img.shields.io/badge/100%25-Offline-2ea44f)
![Windows](https://img.shields.io/badge/Windows-doble_clic-0078D6?logo=windows&logoColor=white)

> 🔒 **Nota / Note:** este es un producto comercial. Este repositorio es una **vitrina** (documentación, capturas y demo); el código fuente es propietario y no se publica.
> This is a commercial product. This repository is a **showcase** (docs, screenshots and demo); the source code is proprietary and not published.

---

## 🎬 Demo

https://github.com/juliomarianocampuzano-git/diagnostico-financiero-pyme/raw/main/media/demo.mp4

*(Si tu navegador no lo reproduce acá, descargá [`media/demo.mp4`](media/demo.mp4) — 68 s.)*

| Inicio | Auditor de rendiciones |
| :---: | :---: |
| ![Inicio](media/01-inicio.jpg) | ![Hallazgos](media/02-hallazgos.jpg) |
| **Contabilidad y RT** | **Modelo Estrella para Power BI** |
| ![Contable](media/03-contable.jpg) | ![Modelo estrella](media/04-modelo-estrella.jpg) |

![Medidas DAX](media/05-dax.jpg)

---

## 🇦🇷 Español

### ¿Qué problema resuelve?
Las PyMEs y los estudios contables de Argentina pierden horas revisando rendiciones, conciliando extractos y limpiando planillas para llevarlas a Power BI. Y casi todas las herramientas modernas piden subir datos sensibles a la nube.

**Diagnóstico Financiero PyME** unifica tres flujos críticos en una sola aplicación que corre en una PC común (4–8 GB de RAM), **sin internet, sin cuentas y sin nube**: normativa ARCA/AFIP, impuestos locales, índices FACPCE y modelado analítico.

### Los 3 motores

| Motor | Qué hace |
| --- | --- |
| 🧾 **Auditor determinista** | Valida CUIT (módulo 11 ARCA), controla Neto + IVA vs Total con tolerancia de redondeo (±$0,05), contempla Notas de Crédito, detecta duplicados y calcula un **score transparente 0–100**. El mismo resultado sale en pantalla, Excel y HTML. |
| 📚 **Motor Contable** | 53 módulos heredados, protegidos con verificación **SHA-256** (0 bytes modificados). Concilia extractos bancarios y arma libros IVA y papeles de trabajo. |
| 📈 **Preparador Power BI** | Limpia planillas multi-sucursal, genera un **Modelo Estrella** validado, detecta *outliers* estadísticos, propone **medidas DAX** automáticas y ofrece un visor SQL sobre DuckDB. |

### Arquitectura

```mermaid
flowchart LR
    subgraph UI["Capa UI · Streamlit (offline, sin CDNs)"]
        H[Inicio]
        A[Auditor]
        C[Contabilidad]
        P[Power BI]
    end
    subgraph Motores["Motores"]
        MA["Auditor determinista<br/>CUIT · Neto+IVA · scoring"]
        MC["Motor Contable<br/>53 módulos · SHA-256"]
        MP["Preparador Power BI<br/>Modelo Estrella · DAX"]
    end
    subgraph Datos["Datos 100 % locales"]
        SQ[(SQLite)]
        DK[(DuckDB<br/>solo lectura)]
        PD[Pandas]
    end
    subgraph Salidas["Salidas consistentes"]
        S1[Pantalla]
        S2[Excel]
        S3[HTML]
        S4[Paquete Power BI]
    end
    A --> MA
    C --> MC
    P --> MP
    MA <-- "puente de paridad numérica" --> MC
    MC <-- "puente de paridad numérica" --> MP
    MA & MC & MP --> PD --> SQ
    MP --> DK
    MA --> S1 & S2 & S3
    MP --> S4
```

### 🛠️ Desafíos de ingeniería resueltos
- **Integridad SHA-256:** los 53 módulos contables heredados se verifican criptográficamente en cada arranque; la lógica contable no se toca, solo se rediseñó la interfaz.
- **Paridad numérica entre motores:** puentes que garantizan que el mismo dato da el mismo número en el Auditor, el Contable y Power BI.
- **Encodings legacy:** lectura robusta de archivos `latin-1` / `cp1252` típicos de sistemas contables argentinos.
- **Arquitectura offline liviana:** DuckDB en memoria y de solo lectura, sin modelos de IA pesados ni descargas de gigas; instalación y arranque con doble clic (`.bat`).
- **Scoring explicable:** cada punto del puntaje 0–100 se puede rastrear hasta la regla que lo generó.

### ✅ Calidad (QA)
- **263 tests automáticos** en pytest — **0 fallas**.
- **Simulacro empresarial** de estrés integral: detectó **17 hallazgos críticos**, un salto bancario oculto de **$250.000** y un error de carga de **$48,5 M** en reportes gerenciales.

---

## 🌎 English

### What problem does it solve?
Argentine SMEs and accounting firms spend hours reviewing expense reports, reconciling bank statements and cleaning spreadsheets for Power BI — and most modern tools ask them to upload sensitive data to the cloud.

**Diagnóstico Financiero PyME** brings three critical workflows into one app that runs on an ordinary PC (4–8 GB RAM) with **no internet, no accounts and no cloud**: Argentine tax rules (ARCA/AFIP), local taxes, FACPCE indices and analytical modeling.

### The 3 engines
- 🧾 **Deterministic Auditor** — tax-ID (CUIT) mod-11 validation, Net + VAT vs Total checks (±$0.05 rounding tolerance), credit notes, duplicate detection and a transparent **0–100 score**, delivered identically as UI, Excel and HTML.
- 📚 **Accounting Engine** — 53 legacy Python modules guarded by **SHA-256** integrity checks (0 bytes modified); bank reconciliation, VAT ledgers and work papers.
- 📈 **Power BI Preparer** — multi-branch spreadsheet cleaning, validated **Star Schema**, statistical outlier detection, automatic **DAX measures** and a DuckDB SQL viewer.

### Engineering highlights
SHA-256 integrity of legacy code · numeric parity bridges between engines · robust legacy-encoding handling (`latin-1`/`cp1252`) · lightweight offline architecture (in-memory read-only DuckDB, no heavy AI models) · explainable scoring.

### Quality
**263 automated pytest tests, 0 failures.** An end-to-end stress simulation surfaced **17 critical findings**, a hidden **$250,000** bank-statement gap and a **$48.5M** data-entry error in management reports.

---

## 🧰 Stack
`Python 3.12` · `Streamlit` · `SQLite` · `DuckDB` · `Pandas` · `OpenPyXL` · `pytest` · Windows `.bat` launchers

## 👤 Autor / Author
**Julio Mariano Campuzano** — [Portfolio](https://juliomarianocampuzano-git.github.io/Portfolio-Julio-Mariano-Campuzano/) · [GitHub](https://github.com/juliomarianocampuzano-git)

¿Querés una demo o tenés feedback técnico? Escribime. / Want a demo or have technical feedback? Get in touch.
