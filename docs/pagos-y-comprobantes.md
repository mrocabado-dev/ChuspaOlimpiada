# Pagos y comprobantes — Olimpiadas FNI

Este documento describe el costo de inscripción, el método de pago y la validación de los comprobantes de pago dentro del sistema.

## 1. Costo de inscripción

El costo depende del área y de la unidad de cobro establecida para cada prueba. No debe aplicarse un monto único de Bs 20 a todas las inscripciones.

| Área | Costo | Unidad de cobro |
| --- | ---: | --- |
| Programación | Bs 30 | Por estudiante |
| Redes y Ciberseguridad | Bs 30 | Por estudiante |
| Robótica | Bs 25 | Por equipo |
| Química | Bs 20 por prueba; Bs 40 si participa en ambas pruebas | Por estudiante y por prueba |
| Demás áreas | Bs 20 | Por estudiante y por área |

Para Química, la participación en una sola prueba (teórica o experimental) tiene un costo de Bs 20; la participación en ambas tiene un costo total de Bs 40 por estudiante.

El importe de una inscripción se calcula sumando los costos que correspondan a las áreas y pruebas seleccionadas, respetando la unidad de cobro de cada una. Por ejemplo:

| Selección | Costo |
| --- | ---: |
| Programación | Bs 30 por estudiante |
| Redes y Ciberseguridad | Bs 30 por estudiante |
| Robótica | Bs 25 por equipo |
| Química: una prueba | Bs 20 por estudiante |
| Química: ambas pruebas | Bs 40 por estudiante |
| Una de las demás áreas | Bs 20 por estudiante y por área |

En las inscripciones por delegación, el importe total es la suma de los importes correspondientes a cada estudiante y de los cargos por equipo que correspondan. En Robótica, el costo de Bs 25 se contabiliza por equipo, no por cada integrante. No se debe multiplicar ese importe por el número de estudiantes del equipo.

Antes de confirmar el pago, el sistema debe mostrar el desglose por participante, área, prueba o equipo, de modo que el Tutor o responsable pueda verificar el total.

## 2. Método de pago

El método de pago principal es **QR Simple / banca móvil**:

1. El sistema muestra el resumen de áreas y el importe total a pagar.
2. El Tutor o el participante paga escaneando el QR con la aplicación de banca móvil de su entidad.
3. Conserva el comprobante de pago que emite su entidad.

## 3. Validación de comprobantes de pago

### 3.1 Estados del pago

| Estado | Significado |
| --- | --- |
| Pendiente | El pago fue informado, pero aún no se verificó. |
| Confirmado | El pago fue verificado y la inscripción queda confirmada. |

### 3.2 Proceso de validación

1. Al confirmar la inscripción, el pago queda en estado **pendiente**.
2. El Tutor o el participante registra en el sistema el comprobante de pago, con su referencia de transacción.
3. El sistema valida que:
   - el monto pagado coincida con el importe total calculado según las áreas, pruebas y equipos seleccionados;
   - la referencia de transacción no haya sido usada en otra inscripción;
   - el comprobante corresponda a la inscripción que se está pagando.
4. Si la validación es correcta, el pago pasa a **confirmado** y la inscripción queda confirmada.
5. Si la validación falla, el pago permanece **pendiente** y el sistema informa el motivo para que el usuario corrija el dato o consulte a la organización.

Subir una captura o mostrar el QR no equivale por sí solo a un pago confirmado.

### 3.3 Comprobante de inscripción

Una vez confirmado el pago, el sistema emite un comprobante con los datos de la inscripción, el importe, la fecha, el estado y la referencia de transacción. El Tutor puede consultarlo desde el sistema.
