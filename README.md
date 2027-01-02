# Riesgo de impago en préstamos

Modelo que señala qué solicitudes de préstamo tienen más riesgo de acabar en impago, para revisarlas antes de concederlas. Es una práctica del módulo de Sistemas de Aprendizaje Automático (Curso de Especialización en IA y Big Data, Digitech Málaga).

Todo el análisis está en [`prestamos.ipynb`](prestamos.ipynb), con las salidas ya ejecutadas.

## Resultados

Evaluación sobre 520 solicitudes de test, 51 de ellas impagos:

| Modelo | Accuracy | Recall | Precisión | Impagos detectados | Falsas alarmas |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Trivial (siempre "paga") | 0,902 | 0,000 | 0,000 | 0 de 51 | 0 |
| Regresión logística | 0,925 | 0,373 | 0,731 | 19 de 51 | 7 |
| **Regresión logística balanceada** | 0,856 | **0,647** | 0,367 | **33 de 51** | 57 |

Elijo la balanceada: dejar escapar un impago cuesta más que revisar una solicitud buena. La accuracy no sirve para decidir, porque el modelo trivial ya llega al 90 % sin detectar ningún impago.

## Decisiones

- **Limpieza:** 2.645 solicitudes, 45 duplicadas eliminadas. La situación laboral venía escrita de 25 formas para 5 categorías. Las edades e ingresos imposibles pasan a nulos.
- **Variables nuevas:** cuota mensual, esfuerzo (parte de los ingresos que se lleva el préstamo), año y mes de la solicitud.
- **Preprocesado dentro del pipeline:** la imputación, el escalado y el one-hot se ajustan solo con los datos de entrenamiento.
- **Fuga de información:** `gestion_recobro` subía el recall a 0,843, pero solo se conoce cuando el cliente ya ha dejado de pagar. Está fuera del modelo.

## Limitaciones

- Con 51 impagos en test, los porcentajes pueden moverse bastante con datos nuevos.
- Se escapan 18 de los 51 impagos: el modelo ayuda al analista, no decide por él.
- La cuota es aproximada, porque no incluye intereses.
- La tasa de impago sube al 11,7 % en 2025, así que habría que reentrenar cada cierto tiempo.

## Cómo ejecutarlo

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook prestamos.ipynb
```

## Autor

Antonio Capel · [GitHub](https://github.com/antonio-capel-dev) · [LinkedIn](https://www.linkedin.com/in/antonio-capel-dev/)
