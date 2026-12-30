# Estados de inscripción de los participantes

## 1. Objetivo

El objetivo de este documento es describir los estados que puede tener la inscripción de un participante en las Olimpiadas Científicas de la FNI y explicar las situaciones en las que puede cambiar de un estado a otro.

Este documento sirve como propuesta de documentación para facilitar el seguimiento de las inscripciones.

## 2. Estados de inscripción

Se proponen los siguientes estados:

### 2.1. Pendiente

Indica que la inscripción fue registrada, pero todavía no ha sido revisada o validada completamente.

Puede encontrarse en este estado cuando:

- El participante acaba de ser registrado.
- La información proporcionada está pendiente de revisión.
- Se necesita verificar el cumplimiento de los requisitos de inscripción.

### 2.2. Confirmada

Indica que la inscripción fue revisada y cumple con los requisitos establecidos para participar.

Se propone utilizar este estado cuando:

- Los datos del participante son correctos.
- Se verificó que cumple con los requisitos correspondientes.
- Se completaron las verificaciones y aprobaciones que correspondan según las reglas oficiales.

### 2.3. Rechazada

Indica que la inscripción no fue aceptada después de su revisión.

Entre las posibles causas se encuentran:

- Información incompleta o incorrecta.
- Incumplimiento de los requisitos de inscripción.
- Registro duplicado.
- Incumplimiento de las condiciones establecidas en la convocatoria.

Cuando una inscripción sea rechazada, se recomienda registrar el motivo para que pueda ser consultado por el responsable correspondiente.

## 3. Transiciones entre estados

Se propone el siguiente comportamiento:

| Estado inicial | Estado siguiente | Situación |
|---|---|---|
| Pendiente | Confirmada | Cuando la inscripción cumple los requisitos y supera la revisión. |
| Pendiente | Rechazada | Cuando se identifican incumplimientos que impiden aceptar la inscripción. |
| Rechazada | Pendiente | Si se permite corregir la información y solicitar una nueva revisión. |

Las transiciones descritas son una propuesta de funcionamiento y requieren aprobación de los responsables de las Olimpiadas.

## 4. Proceso de confirmación de una inscripción

Como ejemplo, se considera el siguiente procedimiento:

1. El tutor registra al participante en el sistema.
2. La inscripción queda inicialmente en estado *Pendiente*.
3. El responsable revisa los datos y verifica los requisitos correspondientes.
4. Si la información es correcta y se cumplen las condiciones establecidas, la inscripción pasa a estado *Confirmada*.
5. Si se detecta algún incumplimiento, la inscripción puede pasar a estado *Rechazada*, indicando el motivo.

## 5. Reglas existentes y comportamientos propuestos

Es importante diferenciar las reglas de inscripción descritas en la documentación del proyecto de los comportamientos que todavía necesitan aprobación.

### Reglas existentes documentadas

La documentación del proyecto contempla verificaciones relacionadas con:

- Datos de identidad y grado del participante.
- Requisitos y formatos de los campos obligatorios.
- Duplicidad de inscripciones por área.
- Límite de áreas de competencia permitido.
- Correspondencia entre grado y categoría.
- Conflictos de horario.
- Fechas y plazos de inscripción.

Estas verificaciones deben aplicarse de acuerdo con la convocatoria y las reglas oficiales vigentes.

### Comportamientos propuestos pendientes de aprobación

Se propone:

- Asignar el estado Pendiente al registrar una inscripción.
- Cambiar a Confirmada cuando se complete satisfactoriamente la revisión.
- Cambiar a Rechazada cuando se determine que no cumple los requisitos.
- Registrar el motivo de rechazo.
- Permitir una nueva revisión después de corregir los datos, si los responsables lo autorizan.

La definición de los responsables que pueden cambiar los estados, los requisitos exactos para confirmar y la posibilidad de recuperar una inscripción rechazada deben ser validadas por los responsables del proyecto.

## 6. Consideraciones finales

Los estados Pendiente, Confirmada y Rechazada permiten organizar el seguimiento de las inscripciones de los participantes.

La aplicación definitiva de estas transiciones dependerá de la aprobación de las reglas por parte de los responsables de las Olimpiadas Científicas de la FNI.
