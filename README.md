![SPAIN 2035](assets/portfolio-banner.svg)

# SPAIN 2035 | Málaga Housing & Affordability Analytics

**Inteligencia de datos inmobiliarios · Machine Learning · Business Intelligence**

¿Es económicamente viable vivir en Málaga con un salario de Data Analyst? Este caso de estudio combina análisis territorial, regresión predictiva y simulación financiera para explorar la evolución del alquiler y la capacidad adquisitiva.

**[Explorar dashboard interactivo](https://spain-2035-malaga.streamlit.app/)** · [Notebook](SPAIN_2035_Malaga.ipynb) · [Documentación técnica](DOCUMENTACION_MULTIPAGINA.md)

### Cómo utilizar este análisis

- **Comparar zonas:** usa los alquileres observados por sección censal para explorar diferencias de precio.
- **Probar un presupuesto:** ajusta ingresos y gastos en el dashboard. Los escenarios no sustituyen cotizaciones ni recomendaciones financieras.
- **Revisar el modelo:** la regresión lineal obtuvo el menor error en la comparación retrospectiva. El simulador conserva Gradient Boosting; comparar modelos y elegir cuál se despliega son decisiones distintas.

![Vista del atlas de Málaga](web/SPAIN2035_vista_simulador.png)

## Resultados destacados

| Indicador | Resultado documentado |
|---|---:|
| Registros sección–año | 6.104 |
| Secciones censales | 436 |
| Mejor MAE retrospectivo de los cinco métodos originales | 27,12 €/mes |
| R² del mismo modelo | 0,9375 |

Los resultados corresponden a la evaluación retrospectiva de 2023–2024; no representan una validación independiente de escenarios a 2035.

## Resultados reproducidos · 24/11/2026

[GitHub Actions: ejecución correcta y artefacto de métricas](https://github.com/EddySantanaBootcamp3/SPAIN-2035-Malaga/actions/runs/45363015965). Entrenamiento: 3.549 filas; evaluación retrospectiva 2023–2024: 786 filas.

| Modelo | MAE train | MAE retrospectivo | R² retrospectivo | Brecha MAE |
|---|---:|---:|---:|---:|
| Persistencia | 28,50 | 47,67 | 0,8601 | 67,25 % |
| Lineal completa | 22,98 | 27,12 | 0,9375 | 18,02 % |
| Ridge 10 | 22,97 | 27,28 | 0,9368 | 18,76 % |
| Gradient Boosting | 21,37 | 30,52 | 0,9244 | 42,78 % |

La brecha de R² de la lineal completa es 0,30 puntos porcentuales; la brecha relativa de MAE es 18,02 %. No se alcanza el objetivo de 5 % en MAE. Ridge 10 gana entre candidatos lineales por CV ponderada (29,09 €/mes), pero no mejora la lineal completa en la evaluación retrospectiva. No comparar directamente ese ranking con el MAE CV no ponderado del ensemble. Se mantiene el modelo del simulador para no alterar su comportamiento; cualquier sustitución requiere validación prospectiva y pruebas del dashboard.

## Competencias demostradas

Python · pandas · NumPy · scikit-learn · Streamlit · Plotly · Leaflet · análisis exploratorio · integración de fuentes públicas · visualización geoespacial · regresión · validación temporal · Git/GitHub.

## Solución y funcionalidades

La aplicación integra ocho vistas de vivienda, salarios, presupuesto, compra, economía, bienestar y evaluación predictiva. Transforma datos públicos en indicadores y escenarios interactivos para apoyar decisiones de residencia y planificación financiera.

El código y la exposición distinguen datos observados, estimaciones del modelo y
escenarios hasta 2035. No se interpreta un escenario de diez años como una
predicción validada a ese horizonte.

| Página | Funcionalidad |
|---|---|
| Dashboard | Indicadores, serie municipal y margen mensual por perfil salarial. |
| Simulador original | Atlas conservado con mapa, código postal, año y consultas de alquiler. |
| Vivienda y territorio | Evolución, cobertura, distribución, mapa y cambio observado 2023–2024. |
| Presupuesto y ahorro | Neto orientativo, gastos editables, saldo, objetivo de ahorro y escenarios. |
| Acceso a la compra | Tasación u oferta municipal, entrada, provisión de gastos, ahorro y cuota. |
| Economía y bienestar | PIB y WHR de siete países, escenarios de España y contexto local ESMA. |
| Modelo y evaluación | Comparación de métodos, MAE, RMSE, R², residuos y brechas de rendimiento. |
| El proyecto · Exposición | Pregunta, autoría, organización, fuentes y proceso completo hasta la app. |

## Datos, metodología y resultados

- Panel de **6.104 registros sección–año**, **436 secciones** y **5.182 medianas
  publicadas**; se documentan **922 ausencias de mediana**.
- Objetivo: **alquiler mediano mensual declarado por sección censal**, en euros.
- Entradas del ensemble: alquiler anterior, cambio previo de la sección y cambio
  previo del municipio. El modelo aprende el cambio respecto al alquiler anterior.
- Ajuste hasta 2022 y búsqueda de hiperparámetros con cinco cortes temporales
  de 2018 a 2022. Evaluación retrospectiva sobre **786 filas de 2023–2024**.
- Se comparan una referencia de persistencia, tres regresiones lineales y el
  Gradient Boosting que conserva el simulador.

| Método | MAE · €/mes | RMSE · €/mes | R² |
|---|---:|---:|---:|
| Repetir el último alquiler | 47,67 | 59,69 | 0,8601 |
| Lineal · alquiler previo | 31,65 | 44,25 | 0,9231 |
| Lineal · tendencia local | 31,85 | 44,27 | 0,9231 |
| Lineal · tendencia local y municipal | **27,12** | **39,90** | **0,9375** |
| Gradient Boosting del simulador | 30,52 | 43,90 | 0,9244 |

La lineal con tendencia local y municipal obtiene menor MAE en esta evaluación.
La ampliación hace visible esa comparación y mantiene el ensemble del atlas.
Estos resultados proceden de los datos y versiones probados al preparar la
ampliación; la página de evaluación los recalcula al ejecutarse.

## Reproducción local

Desde la carpeta del repositorio, con Python 3.11 o posterior:

```powershell
python -m pip install -r requirements.txt
python -m streamlit run app_streamlit.py
```

Abrir la dirección local indicada por Streamlit. El callejero del simulador usa
teselas de OpenStreetMap y requiere Internet. Las bases de datos se distribuyen
en `datos/Atlas_Malaga_datos.zip`, que debe mantenerse comprimido.

## Arquitectura del repositorio

| Archivo | Función |
|---|---|
| `app_streamlit.py` | Entrada y navegación de las ocho páginas. |
| `analisis.py` | Datos, validación temporal, modelos y cálculos de escenarios. |
| `vistas.py` | Interfaz, gráficas, explicaciones e inventario de fuentes. |
| `simulador_original.py` | Implementación del atlas reutilizada por la multipágina. |
| `autor.json` | Datos editables de autoría y organización. |
| `datos/Atlas_Malaga_datos.zip` | Bases originales y documentación de procedencia. |
| `recursos/panorama.jpg` | Recurso visual de Málaga. |
| `SPAIN_2035_Malaga.ipynb` | Análisis exploratorio, experimentos y conclusiones. |
| `requirements.txt` | Dependencias de ejecución y análisis. |

El notebook y el simulador original se conservan. La copia idéntica `app_streamlit_antes_multipagina.py` permanece recuperable en el historial Git. La única copia del ZIP reside en `datos/Atlas_Malaga_datos.zip`; el servidor HTTP, su prueba y el notebook utilizan esa ruta.

## Auditoría técnica y reproducibilidad

- [Plan de validación y mantenimiento](AUDITORIA_TECNICA.md)
- Aplicación principal: `app_streamlit.py`. La aplicación HTTP anterior (`app_malaga.py`) se conserva como alternativa histórica.
- Las métricas de la auditoría han sido reproducidas por GitHub Actions; el periodo retrospectivo no constituye una evaluación independiente nueva.

### Validación reproducible del modelo

Ejecutar desde la raíz:

```bash
python -m unittest discover -s tests -v
python validar_modelo.py
```

El informe JSON compara persistencia, tres regresiones lineales, cuatro Ridge y Gradient Boosting, con MAE, RMSE, R² y brechas de generalización. La selección lineal/Ridge utiliza únicamente cortes 2018–2022. El MAE de CV de Gradient Boosting usa una agregación distinta y se presenta por separado. Los resultados 2023–2024 son retrospectivos, no un test independiente nuevo. La integración continua ejecuta las pruebas y publica el informe como artefacto de GitHub Actions.

## Límites que deben tenerse presentes

- La evaluación 2023–2024 es retrospectiva: esos años se inspeccionaron durante
  el desarrollo. Una evaluación definitiva requiere un periodo posterior independiente.
- Una brecha relativa de R² inferior al 5 % no implica que la brecha de MAE también
  cumpla ese umbral. No se afirma ausencia universal de sobreajuste.
- Los valores posteriores a 2025 del alquiler de sección son escenarios del 2 %
  anual desde 2024. No están validados como previsión de mercado hasta 2035.
- Los resúmenes de CP son medianas sin ponderar de medianas de sus secciones
  asociadas. No son precios postales oficiales ni estiman oferta disponible.
- Salarios, neto orientativo y gastos parten de referencias de 2024. La compra usa
  referencias municipales; no hay precios de venta verificados para cada CP.
- PIB, evaluación general de vida y satisfacción con vivir en Málaga son indicadores
  distintos. Sus relaciones descriptivas no prueban causalidad individual.
- No se ha implementado registro persistente ni reentrenamiento automático en
  la aplicación multipágina.

## Fuentes y trazabilidad

SERPAVI y estadísticas de tasación del Ministerio de Vivienda; INE; Ayuntamiento
de Málaga; IndesIA/TalentHackers; Eurostat; BCE; Banco Mundial; World Happiness
Report; Universidad de Málaga/ESMA; referencias municipales de oferta de Idealista.

El inventario de la página **El proyecto · Exposición** distingue las bases usadas
en cálculos, las fuentes contextuales y la documentación conservada. Incluye
enlaces de procedencia y descargas. Renta INE, indicadores SIMA y paro se conservan
como contexto y no se atribuyen como entradas del modelo de alquiler.

**La memoria técnica amplía estas decisiones:** [DOCUMENTACION_MULTIPAGINA.md](DOCUMENTACION_MULTIPAGINA.md).


## Contexto y autoría

Proyecto de portafolio desarrollado por Eddy Santana Batista, iniciado durante la formación de Data Analyst en Factoría F5. La documentación histórica se conserva como trazabilidad del desarrollo.

## English summary

An interactive housing affordability analytics case study for Málaga, Spain. The application combines public housing data, geospatial analysis, regression models and financial scenarios. Historical model performance is reported separately from long-term assumptions. The repository includes reproducible validation code and a Streamlit dashboard.
