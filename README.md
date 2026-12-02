# AeroBench · banco de diseño aerodinámico para competiciones de aeromodelismo

![Estado](https://img.shields.io/badge/estado-terminado-8250df) ![Plataforma](https://img.shields.io/badge/Escritorio-PySide6-informational) ![Código](https://img.shields.io/badge/código-privado-lightgrey)

> Configuras el avión (ala, cola, motor, hélice, batería) y AeroBench calcula sus actuaciones, lo puntúa con el reglamento de la competición y te sugiere diseños mejores.

![Configurador](assets/configurador.jpg)

## El problema

En competiciones universitarias de aeromodelismo (como las que hacemos en **UCA&Air**), cada decisión de diseño cambia la puntuación final: envergadura, perfil, motor o carga útil.
Esos cálculos solían vivir en hojas de Excel sueltas, sin conexión con el reglamento ni con los datos reales de los vuelos.

AeroBench junta en una sola herramienta el **cálculo**, la **puntuación por reglamento** y la **optimización**, y la calibra con mediciones reales.

## Demo

| Catálogo de componentes | Optimizador multiobjetivo |
|---|---|
| ![Catálogo](assets/catalogo.jpg) | ![Optimizador](assets/optimizador.jpg) |

> 📸 *Pendiente*: captura de la pestaña **Análisis** con una configuración real del club.

## Qué hace

- **Catálogo** de motores, hélices, baterías y **1.624 perfiles alares** importados.
- **Configurador** de ala (perfil, cuerdas, flecha, diedro, winglets), cola, propulsión y masas.
- **Análisis**: aerodinámica (perfiles con **NeuralFoil**), propulsión, energía y autonomía, estabilidad, despegue, estimación estructural y de peso, y avisos térmicos.
- **Calibración** con datos medidos en vuelo y banco, con un indicador de **confianza de los datos**.
- **Motor de puntuación genérico** por competición: cada reglamento es un JSON (XtraChallenge 2025 y ACC 2026 incluidos). Las fórmulas se evalúan de forma segura, sin `eval`.
- **Optimizador NSGA-II** (pymoo) que encuentra la frontera de Pareto y deja **sugerencias que siempre revisa una persona**.
- **Comparador** entre configuraciones, **histórico** y **exportación a PDF**.
- **Servicio sin GUI en Docker** para lanzar optimizaciones largas en un servidor.

## Arquitectura

```mermaid
flowchart LR
    subgraph Desktop["AeroBench Desktop (PySide6)"]
        UI["8 pestañas: catálogo · configurador · análisis ·<br/>calibración · optimizador · sugerencias ·<br/>comparador · histórico"]
    end
    subgraph Compute["compute/ (sin dependencias de UI)"]
        AE["Aero (NeuralFoil)"] & PR["Propulsión · energía"] & ST["Estabilidad · despegue ·<br/>estructura · peso"]
        SC["Motor de puntuación<br/>(reglamento JSON + simpleeval)"]
        OP["Optimizador NSGA-II (pymoo)"]
    end
    DB[("SQLite<br/>catálogo · configs · calibración ·<br/>historial · sugerencias")]
    RULES[/"Reglamentos JSON<br/>XtraChallenge 2025 · ACC 2026"/]
    SRV["Servicio optimizador<br/>(Docker, sin GUI)"]
    UI <--> Compute
    Compute <--> DB
    RULES --> SC
    SRV --> OP
    SRV --> DB
```

## Stack

Python, PySide6, NumPy, SciPy, NeuralFoil, pymoo, simpleeval, matplotlib, pyqtgraph, SQLite, ReportLab y Docker.

## Resultados

- **~7.400 líneas** de Python en **50 módulos**.
- **1.624 perfiles** en el catálogo y **2 reglamentos reales** modelados.
- Separar cálculo e interfaz permite ejecutar el mismo optimizador en el escritorio y en un contenedor de servidor.

## Qué aprendí

- **NeuralFoil en lugar de XFoil**: es Python puro, sin binarios externos, y no sufre los fallos de convergencia de XFoil cerca de la entrada en pérdida.
- Una puntuación **"pendiente" no es lo mismo que 0**. Si falta un dato manual, no hay que inventar un total.
- Un optimizador no debe decidir solo: sus salidas son **sugerencias**, y la validación es humana.
- Modelar el reglamento como **datos (JSON)** y no como código permite adaptarse a otra competición sin tocar el programa.

## Estado actual

🟣 **Terminado.** La versión de escritorio está completa, con todas sus fases. El servicio de optimización en servidor quedó en modo manual.

## ¿Por qué no está el código?

Es un proyecto propio, en desarrollo o con posibilidades comerciales, así que el repositorio de código es privado.
Este repo es solo un **escaparate**: qué hace, cómo está construido y qué resultados ha dado.

Estoy abierto a **colaborar, licenciarlo o hacer una demo en directo**.

## Contacto

Si te interesa este proyecto o algo parecido, escríbeme:

- ✉️ **frjadimu06@gmail.com**
- 💼 [LinkedIn · Francisco Javier Díaz Muñoz](https://www.linkedin.com/in/francisco-javier-d%C3%ADaz-mu%C3%B1oz-183b7a363/)

---

<sub>Parte de mi portfolio → [github.com/javidimu](https://github.com/javidimu)</sub>
