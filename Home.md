La capa modelo la cual interactua con la base de datos consta de las siguientes funciones para la administración de la base de datos

La función query realiza la consulta del parámetro $query a la base de datos:

**function query($query)**


La función execute se encarga de ejecutar una sentencia preparada, por ejemplo la de la anterior función:

**function execute()**


La función bind se encarga de vincular un valor a un parámetro especifico:

**function bind()**


La función resultSet devuelve un array conteniendo todas las filas de resultados:

**function resultSet()**


La función single?:

**function single()**


La función rowCount devuelve el número de filas afectadas por la última sentencia:

**function rowCount()**


La función lastInsertId da el ID de la última fila/registro que se haya insertado:

**function lastInsertId()**


La función beginTransaction inicia una transacción:

**function beginTransaction()**


La función endTransaction finaliza la transacción actual con un COMMIT:

**function endTransaction() **


La función cancelTransaction cancela la transacción actual con un ROLLBACK:

**function cancelTransaction()**


La función debugDumpParams otorga/vuelca la información contenida de una secuencia, útil para depuración:

**function debugDumpParams()**