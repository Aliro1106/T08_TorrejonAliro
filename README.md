# T08_TorrejonAliro

Test 08 — Auditoría de un pipeline de datos

1. Descripción

Este proyecto corresponde al desarrollo de la Actividad 1 de la Unidad 4. Su objetivo es auditar y corregir un procedimiento de preparación de datos aplicado a un conjunto de datos sintéticos de vigas, identificando riesgos que podrían afectar la evaluación de un modelo predictivo.

El conjunto de datos contiene 12 vigas, identificadas mediante `beam_id`, con cinco casos de carga por cada una, siendo en total 60 observaciones.

2. Estructura del proyecto

Los archivos se encuentran organizados de la siguiente manera:

- `codigo_corregido_t8.py`: código Python con las correcciones implementadas.
- `datos/`: carpeta que contiene el archivo `datos_vigas_test08.csv`, que contiene los datos utilizados para trabajar en esta actividad.
- `salidas/`: carpeta que contiene el archivo `salida_control.txt`, con los resultados de la ejecución y las comprobaciones realizadas.
- `pdf latex/`: carpeta que contiene el archivo fuente `main.tex`, utilizado para elaborar el informe técnico.

3. Correcciones implementadas

Se identificaron y corrigieron los siguientes riesgos del procedimiento original:

1. **Fuga de información:** se corrigió el orden del escalamiento, ajustando el `StandardScaler` únicamente con los datos de entrenamiento y aplicándolo posteriormente al conjunto de prueba.
2. **División incorrecta de los datos:** se implementó una división agrupada mediante `GroupShuffleSplit`, utilizando `beam_id` para mantener todas las observaciones de una misma viga dentro de un único conjunto.
3. **Ausencia de verificación de exclusividad:** se incorporó una comprobación automática para asegurar que no existan identificadores de vigas compartidos entre entrenamiento y prueba.

4. Resultado de la auditoría

La ejecución del código corregido permitió obtener:

- 9 vigas en entrenamiento, equivalentes a 45 observaciones.
- 3 vigas en prueba, equivalentes a 15 observaciones.
- Exclusividad de grupos: **APROBADA**.
- Escalamiento: ajustado únicamente con entrenamiento.

Estos resultados permiten verificar que la división agrupada y el procedimiento de escalamiento se ejecutaron correctamente.

## 5. Ejecución

Para ejecutar el procedimiento se requiere Python y las bibliotecas `pandas` y `scikit-learn`.

Antes de ejecutar el programa, se debe disponer de los siguientes archivos:

- El archivo `codigo_corregido_t8.py`, ubicado en la carpeta principal del proyecto.
- El archivo `datos_vigas_test08.csv`, ubicado dentro de la carpeta `datos/`.

Ambos archivos son necesarios para la ejecución. El código utiliza el CSV como fuente de datos para realizar la división agrupada, aplicar el escalamiento y ejecutar las comprobaciones de control.

Desde la carpeta principal del proyecto, ejecutar:

```bash
python codigo_corregido_t8.py
```

Los resultados de control se encuentran documentados en la carpeta `salidas/`.

6. Declaración de uso de inteligencia artificial

Se utilizó ChatGPT como herramienta de apoyo para comprender los conceptos de división de datos, escalamiento y fuga de información; identificar los riesgos del procedimiento original; orientar las correcciones del código y redactar el informe técnico.

Asimismo, se recibió asistencia para desarrollar el archivo fuente LaTeX (`main.tex`), incluyendo su estructura, organización y presentación del contenido.

La revisión del procedimiento, la ejecución del código y la responsabilidad sobre el contenido y los resultados de la entrega corresponden al estudiante.
