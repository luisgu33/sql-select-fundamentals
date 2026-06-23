# sql-select-fundamentals

¿Por qué es mala práctica usar SELECT * en producción? Mencioná al menos dos razones concretas (rendimiento, mantenibilidad, seguridad)

R:

Usar SELECT * en producción se considera una mala práctica por varias razones:

Rendimiento: al utilizar SELECT *, la base de datos devuelve todas las columnas de la tabla, incluso aquellas que no son necesarias. Esto aumenta el consumo de memoria, el tráfico de red y el tiempo de ejecución de la consulta.

Mantenibilidad: si en el futuro se agregan, eliminan o modifican columnas en la tabla, las consultas que usan SELECT * pueden verse afectadas inesperadamente. Es más seguro y claro especificar únicamente las columnas que se necesitan.

Seguridad: SELECT * puede exponer información sensible que no debería mostrarse, como contraseñas, datos personales o información confidencial almacenada en columnas que el desarrollador no tenía previsto utilizar.

Por estas razones, en entornos de producción se recomienda indicar explícitamente las columnas requeridas en cada consulta.

¿Por qué son importantes los alias para un stakeholder no técnico? Explicá con un ejemplo concreto cómo un alias transforma total_amount en algo que cualquier persona del área de finanzas puede interpretar directamente.

R:

Los alias son importantes para los stakeholders no técnicos porque permiten presentar la información con nombres claros y fáciles de interpretar, sin necesidad de conocer la estructura interna de la base de datos.

Por ejemplo, una columna llamada total_amount puede ser comprensible para un desarrollador, pero una persona del área de finanzas podría no saber exactamente qué representa. Utilizando un alias, podemos mostrarla de forma más descriptiva:

SELECT total_amount AS "Monto Total"
FROM ventas;

De esta manera, en el resultado de la consulta aparecerá el encabezado Monto Total en lugar de total_amount, lo que facilita la comprensión de los datos y reduce posibles confusiones. Los alias ayudan a que los reportes sean más claros, legibles y accesibles para usuarios de negocio que no tienen conocimientos técnicos de SQL
