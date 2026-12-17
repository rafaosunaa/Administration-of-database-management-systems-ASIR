# Programación de bases de datos con MySQL

![MySQL · SQL · ASIR](docs/images/tecnologias.svg)

¿Qué ocurre si una aplicación intenta registrar un movimiento fuera de rango? Esta colección de 50 scripts estudia qué reglas puede imponer el propio servidor, cómo comunicar errores al cliente y cuándo ejecutar una rutina explícita.

## Componentes y decisiones técnicas

| Componente | Responsabilidad y comportamiento |
|:---|:---|
| [Límite por fila](disparador1.sql) | El trigger `comprobacion_saldo` modifica `NEW.cantidad` antes de guardar cada actualización de `ebanca.movimientos`. Los extremos del intervalo son 0 y 100. |
| [Altas y duplicados](procedimiento1.sql) | `insertar` recibe los campos de cliente y devuelve un estado mediante `OUT`. El manejador `CONTINUE` para 1062 deja que la rutina siga ejecutándose. |
| [Lectura comparada](procedimiento1modificado.sql) | Contrasta el tratamiento del estado de salida con la primera versión. En aquella, la asignación final a cero puede ocultar un duplicado. |
| [Práctica por bloques](Examples) | Diecisiete ejemplos numerados complementan las entregas y el examen. Conviene identificar el esquema de cada uno antes de mezclar ejercicios. |

**Material complementario** · [EXAMEN2EVAL](EXAMEN2EVAL)

## Funcionamiento

```mermaid
flowchart TD
    A["UPDATE de movimientos"] --> B{"Cantidad negativa"}
    B -->|Sí| C["Guardar 0"]
    B -->|No| D{"Supera 100"}
    D -->|Sí| E["Guardar 100"]
    D -->|No| F["Conservar valor"]
```

## Preparación y ejecución

En una instancia desechable, abre el script del disparador en un cliente que interprete `DELIMITER`. Separa su definición del `UPDATE` final, que modifica una fila concreta. Usa un registro ficticio y compara el valor solicitado con el almacenado.

### Ensayo reproducible en un servidor temporal

El ensayo utilizó una instancia nueva y estas dos tablas mínimas. Son datos de laboratorio. No ejecutes los scripts sobre una base que contenga información real.

```sql
CREATE DATABASE ebanca;
USE ebanca;
CREATE TABLE movimientos (id_movimiento INT PRIMARY KEY, cantidad INT NULL);
INSERT INTO movimientos VALUES (47, 1);
CREATE TABLE clientes (
  dni INT PRIMARY KEY, nombre CHAR(40), codigo_cliente INT,
  apellido1 VARCHAR(20), direccion VARCHAR(20)
);
```

En el cliente de consola, carga solo las definiciones de `disparador1.sql` y `procedimiento1.sql` hasta su correspondiente `END;$$`. Restablece el delimitador con `DELIMITER ;` después de cada definición. Sustituye el valor del siguiente `UPDATE` para repetir la prueba.

```sql
UPDATE movimientos SET cantidad = -2 WHERE id_movimiento = 47;
SELECT cantidad FROM movimientos WHERE id_movimiento = 47;
CALL insertar(1, 'Prueba', 1, 'Demo', 'Local', @estado);
SELECT @estado, COUNT(*) FROM clientes;
```

| Cantidad solicitada | −2 | 0 | 40 | 100 | 1000 | NULL |
|---|---:|---:|---:|---:|---:|---:|
| Cantidad almacenada | 0 | 0 | 40 | 100 | 100 | NULL |

La columna permite nulos. En ese caso ninguna comparación del disparador activa una rama. Al repetir la misma llamada a `insertar`, el recuento siguió en una fila. El manejador de duplicados asigna 1 a `estado`, pero la instrucción final vuelve a ponerlo a 0. Por eso el cliente recibe la misma respuesta en ambos intentos.

## Qué acepta el motor SQL

![Definiciones creadas en MariaDB · 50 archivos SQL](docs/images/resultados.svg)

Se probaron las definiciones por separado en ocho esquemas de laboratorio con tablas mínimas. Al reutilizar un nombre se retiraba la definición anterior en la instancia desechable. El planificador permaneció desactivado. Los cuatro eventos se registraron sin ejecutar su cuerpo.

| Prueba | Resultado | Lectura |
|:---|:---|:---|
| `suma_numeros(3,4)` | 7 | El cálculo devuelve la suma de ambos argumentos. |
| `restar_decena` con 20 | 10 | El parámetro de entrada y salida conserva el nuevo valor. |
| `test.impar(3)` y `test.impar(4)` | 0 y 1 | La condición identifica los pares pese al nombre. |

El único error de creación apareció en `procedimiento1modificado.sql`. MariaDB interpretó `in_codigo_cliente_in_apellido1` como un identificador sin declarar (1327).

## Verificación y límites

MariaDB 11.4.8 aceptó 64 de 65 definiciones. Se probaron seis entradas del disparador y dos altas. El duplicado devolvió estado 0. Un procedimiento falló con el error 1327.

**Próximo paso.** Contrastar los resultados en MySQL y probar los cuerpos restantes. Revisar la variable sin declarar y el estado después del alta duplicada.

---

Rafael Osuna Ventura · [Licencia](LICENSE)
