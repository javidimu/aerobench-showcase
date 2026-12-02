# AeroBench: herramienta de diseño aerodinámico para competiciones de aeromodelismo

![Estado](https://img.shields.io/badge/estado-terminado-8250df) ![Plataforma](https://img.shields.io/badge/Escritorio-PySide6-informational) ![Código](https://img.shields.io/badge/código-privado-lightgrey)

Aplicación de escritorio para el diseño de aeronaves de competición. A partir de la configuración del avión (ala, cola, motor, hélice y batería), calcula sus actuaciones, las puntúa según el reglamento de la competición y propone diseños optimizados.

![Configurador](assets/configurador.jpg)

## Problema

En las competiciones universitarias de aeromodelismo en las que participa **UCA&Air**, cada decisión de diseño afecta a la puntuación final: envergadura, perfil, motorización o carga útil. Estos cálculos solían estar repartidos en hojas de cálculo independientes, sin relación con el reglamento ni con los datos de vuelo reales.

AeroBench integra en una sola herramienta el **cálculo de actuaciones**, la **puntuación según reglamento** y la **optimización**, y se calibra con mediciones reales.

## Demostración

| Catálogo de componentes | Optimizador multiobjetivo |
|---|---|
| ![Catálogo](assets/catalogo.jpg) | ![Optimizador](assets/optimizador.jpg) |

## Funcionalidades

- **Catálogo** de motores, hélices, baterías y **1.624 perfiles alares**.
- **Configurador** de ala (perfil, cuerdas, flecha, diedro, winglets), empenaje, propulsión y masas.
- **Análisis** de:
  - Aerodinámica, con perfiles calculados mediante **NeuralFoil**.
  - Propulsión, energía y autonomía.
  - Estabilidad y despegue.
  - Estimación estructural y de peso.
  - Avisos térmicos.
- **Calibración** con datos medidos en vuelo y en banco, con un indicador de la **fiabilidad de los datos**.
- **Motor de puntuación genérico**: cada reglamento se define en JSON. Incluye XtraChallenge 2025 y ACC 2026, y las fórmulas se evalúan de forma segura, sin `eval`.
- **Optimizador NSGA-II** (pymoo) que obtiene la frontera de Pareto. Genera **propuestas sujetas siempre a revisión humana**.
- **Comparador** de configuraciones, **historial** y **exportación a PDF**.
- **Servicio sin interfaz en Docker** para ejecutar optimizaciones largas en servidor.

## Arquitectura

```mermaid
flowchart LR
    subgraph Desktop["AeroBench Desktop (PySide6)"]
        UI["8 pestañas: catálogo · configurador · análisis ·<br/>calibración · optimizador · propuestas ·<br/>comparador · historial"]
    end
    subgraph Compute["compute/ (independiente de la interfaz)"]
        AE["Aerodinámica (NeuralFoil)"] & PR["Propulsión · energía"] & ST["Estabilidad · despegue ·<br/>estructura · peso"]
        SC["Motor de puntuación<br/>(reglamento JSON + simpleeval)"]
        OP["Optimizador NSGA-II (pymoo)"]
    end
    DB[("SQLite<br/>catálogo · configuraciones · calibración ·<br/>historial · propuestas")]
    RULES[/"Reglamentos JSON<br/>XtraChallenge 2025 · ACC 2026"/]
    SRV["Servicio de optimización<br/>(Docker, sin interfaz)"]
    UI <--> Compute
    Compute <--> DB
    RULES --> SC
    SRV --> OP
    SRV --> DB
```

## Stack

Python, PySide6, NumPy, SciPy, NeuralFoil, pymoo, simpleeval, matplotlib, pyqtgraph, SQLite, ReportLab y Docker.

## Resultados

- Unas **7.400 líneas** de Python en **50 módulos**.
- **1.624 perfiles** en el catálogo y **2 reglamentos reales** modelados.
- La separación entre cálculo e interfaz permite ejecutar el mismo optimizador en escritorio y en un contenedor de servidor.

## Conclusiones técnicas

- **NeuralFoil frente a XFoil**: está escrito en Python puro, no depende de binarios externos y no sufre los problemas de convergencia de XFoil cerca de la entrada en pérdida.
- Una puntuación **pendiente no equivale a cero**. Si falta un dato manual, el sistema no debe calcular un total.
- Un optimizador no debe decidir de forma autónoma: sus resultados son **propuestas** y la validación es humana.
- Modelar el reglamento como **datos (JSON)** y no como código permite adaptar la herramienta a otra competición sin modificar el programa.

## Estado

**Terminado.** La aplicación de escritorio está completa en todas sus fases. El servicio de optimización en servidor funciona en modo de ejecución manual.

## ¿Por qué no está el código?

El código fuente de este proyecto es privado. Este repositorio documenta su funcionamiento, su arquitectura y los resultados obtenidos.

Bajo petición, puedo hacer una demostración técnica o estudiar colaboraciones y licencias.

## Contacto

- Correo: [frjadimu06@gmail.com](mailto:frjadimu06@gmail.com)
- LinkedIn: [Francisco Javier Díaz Muñoz](https://www.linkedin.com/in/francisco-javier-d%C3%ADaz-mu%C3%B1oz-183b7a363/)

---

<sub>Portfolio: [github.com/javidimu](https://github.com/javidimu)</sub>
