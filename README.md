# T08_TorrejonAliro - README

1. Descripción del proyecto

Este proyecto contiene el código original, el código corregido y el conjunto de datos utilizados para realizar la auditoría de un procedimiento de preparación de datos de vigas.

El objetivo es corregir y verificar tres aspectos principales:

- Evitar la fuga de información durante el escalamiento de las variables.
- Realizar la división de los datos agrupando las observaciones por identificador de viga (`beam_id`).
- Comprobar que no existan vigas compartidas entre los conjuntos de entrenamiento y prueba.

2. Archivos incluidos

- `pipeline_para_auditar.py`: código original proporcionado para la auditoría.
- `codigo_corregido_t8.py`: archivo que contiene el código corregido que debe reproducirse en Google Colab.
- `datos_vigas_test08.csv`: conjunto de datos utilizado en el procedimiento.

3. Requisitos

Para reproducir el procedimiento se necesita:

- Una cuenta de Google para acceder a Google Colab.
- Conexión a internet.
- Las bibliotecas `pandas` y `scikit-learn`.

Estas bibliotecas normalmente ya están disponibles en Google Colab.

4. Ejecución en Google Colab

### Paso 1. Abrir Google Colab

Ingresar a https://colab.research.google.com/ y crear un notebook nuevo.

### Paso 2. Subir los archivos

En el panel izquierdo de Colab, seleccionar el apartado **Archivos** y utilizar la opción de subir archivos.

Subir los siguientes archivos al directorio principal de la sesión:

- `pipeline_para_auditar.py`
- `datos_vigas_test08.csv`

El archivo `codigo_corregido_t8.py` se conserva como fuente del código que se debe reproducir en el notebook.

### Paso 3. Incorporar el código corregido

Abrir `codigo_corregido_t8.py` con un editor de texto, copiar su contenido y pegarlo en una celda de código del notebook de Colab.

El código utiliza `!cat pipeline_para_auditar.py` para mostrar el contenido del procedimiento original antes de ejecutar las correcciones.

### Paso 4. Ejecutar el procedimiento

Ejecutar la celda que contiene el código corregido.

El programa cargará el conjunto de datos, comprobará su estructura, realizará la división agrupada por identificador de viga y aplicará el escalamiento utilizando exclusivamente los datos de entrenamiento.

### Paso 5. Revisar los resultados

Si el procedimiento se ejecuta correctamente, se mostrarán los resultados de la división y las comprobaciones de auditoría.

5. Resultados esperados

Con la configuración utilizada (`test_size=0.20` y `random_state=7`), se espera obtener:

- 9 vigas en el conjunto de entrenamiento.
- 3 vigas en el conjunto de prueba.
- 45 observaciones de entrenamiento.
- 15 observaciones de prueba.
- Exclusividad de grupos aprobada.
- Escalamiento ajustado exclusivamente con los datos de entrenamiento.

La comprobación de exclusividad permite verificar que las observaciones de una misma viga no se distribuyan simultáneamente entre entrenamiento y prueba.

6. Consideraciones

La división se realiza mediante `GroupShuffleSplit`, utilizando `beam_id` como identificador de grupo. El escalador `StandardScaler` se ajusta únicamente con los datos de entrenamiento y posteriormente se aplica al conjunto de prueba mediante `transform`.

El procedimiento corresponde a una auditoría de preparación y división de datos. No incluye el entrenamiento de una red neuronal ni la evaluación de un modelo predictivo.

7. Declaración de uso de inteligencia artificial

Se utilizó ChatGPT como herramienta de apoyo para comprender los conceptos de división de datos, escalamiento y fuga de información; identificar los riesgos del procedimiento original; orientar las correcciones del código y redactar el informe técnico. Asimismo, se recibió asistencia para desarrollar el archivo fuente LaTeX (`main.tex`), incluyendo su estructura, organización y presentación del contenido. La revisión del procedimiento, la ejecución del código y la responsabilidad sobre el contenido y los resultados de la entrega corresponden al estudiante.
