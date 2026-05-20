# Validación de Datos y Confirmación de Registro (Ejercicio 13)

Este proyecto implementa un formulario de captura de direcciones que utiliza lógica de control para asegurar la integridad de los datos y proporciona retroalimentación inmediata mediante diálogos de confirmación.

## 🚀 Funcionalidades
* **Captura de Texto Estructurada:** Utiliza un `TextField` con `setPromptText` para indicar el formato esperado de la dirección (ej. "C/Algo nº1").
* **Validación de Campo Obligatorio:** Implementa una estructura condicional que impide el procesamiento si el campo está vacío, disparando una `Alert` de tipo error.
* **Sistema de Doble Confirmación:** * **Modal:** Una ventana emergente (`INFORMATION`) notifica el éxito de la operación.
    * **En Pantalla:** Una etiqueta (`Label`) se actualiza dinámicamente para mostrar la dirección registrada permanentemente.
* **Layout Adaptativo:** Emplea un `GridPane` para alinear etiquetas y campos, encapsulado en un `BorderPane` para posicionar el botón de acción en la esquina inferior derecha.

## 🛠️ Estructura técnica
El código demuestra el manejo de la jerarquía de nodos y flujos de eventos:
* **Uso de `Alert`**: Separa visualmente la lógica de error de la de éxito, utilizando diferentes tipos de alertas para mejorar la comprensión del usuario.
* **Actualización de UI post-evento**: El método `setText()` se utiliza tanto para reflejar los datos correctos como para "limpiar" etiquetas de resultados previos en caso de error.
* **Posicionamiento Geográfico**: El uso de `BorderPane.setAlignment(btnGuardar, Pos.BOTTOM_RIGHT)` asegura que la acción principal (Guardar) esté siempre en la zona de mayor visibilidad para el usuario.
* **Escena Dinámica**: Se define una ventana de 300x200 píxeles que organiza los elementos de forma que el contenido "fluye" desde la esquina superior izquierda (entrada) hacia la inferior derecha (acción).