Módulo 1 – Intérprete de Pedidos
Objetivo
El primer módulo de Gestor Porcino será el Intérprete de Pedidos.
Su única responsabilidad será transformar una nota escrita en Google Keep en información estructurada que el resto del sistema pueda utilizar.
No realizará cálculos, no actualizará Excel, no generará compras ni facturas. Su función será únicamente comprender la información ingresada por el usuario.
Responsabilidades
•	Leer una nota de Google Keep escrita con el formato habitual del negocio.
•	Identificar automáticamente las distintas secciones de la nota (Capones, Cortes, entregas por día, etc.).
•	Detectar clientes.
•	Identificar productos.
•	Interpretar cantidades y pesos.
•	Reconocer pedidos incompletos o pendientes.
•	Convertir toda la información en un modelo de datos uniforme.
Qué NO hace este módulo
Este módulo no debe:
•	Calcular compras.
•	Aplicar listas de precios.
•	Completar planillas de Excel.
•	Calcular rentabilidad.
•	Gestionar cobranzas.
•	Tomar decisiones comerciales.
Todas esas responsabilidades pertenecerán a módulos posteriores.
Resultado esperado
Como salida, el módulo deberá generar una representación estructurada de cada pedido, independiente del formato original de la nota.
Por ejemplo:
•	Cliente.
•	Productos solicitados.
•	Cantidades.
•	Pesos.
•	Observaciones.
•	Estado del pedido.
Ese modelo será la base sobre la cual trabajarán el resto de los componentes de Gestor Porcino.
Importancia dentro del proyecto
El Intérprete de Pedidos constituye el núcleo del sistema.
Si el sistema logra comprender correctamente las notas de Google Keep, toda la información posterior podrá procesarse automáticamente: compras, distribución, carga en Excel, controles, estadísticas y asistencia inteligente.
Por este motivo, el objetivo inicial será lograr que el intérprete procese correctamente la gran mayoría de los pedidos reales antes de avanzar con los demás módulos del proyecto.

