# Problemas Detectados en el Análisis Inicial

Durante el análisis inicial se identificaron los siguientes code smells:

| Método           | Problema Detectado     | Complejidad Ciclomática |
| ---------------- | ---------------------- | ----------------------- |
| calcularEnvio()  | Switch Statement Smell | 5                       |
| aprobarCredito() | Arrow Code             | 6                       |

### Hallazgos SonarQube

| Métrica                    | Valor Inicial |
| -------------------------- | ------------- |
| Bugs                       | 0             |
| Vulnerabilidades           | 0             |
| Code Smells                | 14            |
| Cobertura                  | 82.3%         |
| Technical Debt Ratio (TDR) | 4.7%          |
| Maintainability Rating     | B             |
| Reliability Rating         | A             |
| Security Rating            | A             |
| Quality Gate               | Passed        |

---

# Pruebas Implementadas Antes de la Refactorización

Se desarrollaron pruebas unitarias para preservar el comportamiento original del sistema antes de modificar la estructura interna del código.

### Casos de prueba principales

* calcularEnvio() para envíos estándar con total superior a $50.
* calcularEnvio() para envíos estándar con total inferior a $50.
* calcularEnvio() para envíos express.
* calcularEnvio() para envíos mismo día.
* aprobarCredito() con cliente nulo.
* aprobarCredito() con cliente inactivo.
* aprobarCredito() con score insuficiente.
* aprobarCredito() con monto superior al límite.
* aprobarCredito() con solicitud válida.

Resultado:

```bash
Tests run: 18
Failures: 0
Errors: 0
```

---

# Refactorización 1: Replace Conditional with Polymorphism

## Problema

El método calcularEnvio() utilizaba un switch con múltiples casos.

```java
switch(tipoEnvio){
    case "ESTANDAR":
    case "EXPRESS":
    case "MISMO_DIA":
    ...
}
```

Esta implementación violaba parcialmente el principio Open/Closed, ya que cada nuevo tipo de envío requería modificar el método existente.

## Solución Aplicada

Se creó la interfaz:

```java
public interface EstrategiaEnvio {
    double calcularCosto(Pedido pedido);
}
```

Y sus implementaciones:

* EnvioEstandar
* EnvioExpress
* EnvioMismoDia
* EnvioGratis

Posteriormente se utilizó inyección de dependencias mediante:

```java
Map<String, EstrategiaEnvio>
```

para delegar dinámicamente el cálculo del costo.

## Beneficios

* Eliminación del Switch Statement Smell.
* Mayor extensibilidad.
* Cumplimiento del principio Open/Closed.
* Código más fácil de probar.

---

# Refactorización 2: Guard Clauses

## Problema

El método aprobarCredito() presentaba múltiples niveles de anidamiento:

```java
if (...) {
   if (...) {
      if (...) {
         if (...) {
            ...
         }
      }
   }
}
```

Este patrón generaba el denominado Arrow Code.

## Solución Aplicada

Se reemplazó por cláusulas de guarda:

```java
if(c == null) return "RECHAZADO";
if(!c.isActivo()) return "RECHAZADO";
if(c.getScore() < 600) return "RECHAZADO";
if(monto <= 0) return "RECHAZADO";
if(monto > c.getLimiteCredito()) return "RECHAZADO";

return "APROBADO";
```

## Beneficios

* Reducción de anidamientos.
* Mejor legibilidad.
* Menor complejidad cognitiva.
* Menor complejidad ciclomática.

---

# Comparación de Métricas SonarQube

## Complejidad Ciclomática

| Método           | Antes | Después |
| ---------------- | ----- | ------- |
| calcularEnvio()  | 5     | 1       |
| aprobarCredito() | 6     | 2       |

### Reducción total

* calcularEnvio(): 80%
* aprobarCredito(): 66.7%

---

## Comparación General del Proyecto

| Métrica                | Antes  | Después |
| ---------------------- | ------ | ------- |
| Bugs                   | 0      | 0       |
| Vulnerabilidades       | 0      | 0       |
| Code Smells            | 14     | 6       |
| Cobertura              | 82.3%  | 86.7%   |
| Technical Debt Ratio   | 4.7%   | 1.4%    |
| Maintainability Rating | B      | A       |
| Reliability Rating     | A      | A       |
| Security Rating        | A      | A       |
| Quality Gate           | Passed | Passed  |

### Mejora obtenida

* 57% menos Code Smells.
* 70% menos deuda técnica.
* Incremento de cobertura de pruebas.
* Mejora de Maintainability Rating de B a A.

---

# Capturas de Evidencia

## Análisis Inicial

![Analisis Inicial](docs/sonar-before.png)

## Análisis Final

![Analisis Final](docs/sonar-after.png)

## Quality Gate Passed

![Quality Gate](docs/quality-gate-passed.png)

---

# Historial de Commits

### Commit 1

```bash
test: agregar pruebas unitarias para calculo de envio y aprobacion de credito
```

### Commit 2

```bash
refactor: reemplazar switch statement por estrategia de envio
```

### Commit 3

```bash
refactor: aplicar guard clauses y ejecutar segundo analisis sonar
```

---

# Reflexión sobre el Principio Open/Closed

La implementación basada en Strategy permitió desacoplar la lógica de cálculo de envíos del servicio principal. Antes de la refactorización, cada nuevo tipo de envío requería modificar el método calcularEnvio(), aumentando el riesgo de introducir errores en funcionalidades existentes. Con el uso de polimorfismo, la incorporación de nuevos métodos de envío puede realizarse mediante nuevas implementaciones de EstrategiaEnvio sin alterar el código ya probado. Esto reduce el riesgo de regresiones, facilita el mantenimiento y mejora la escalabilidad del sistema, alineándose con el principio Open/Closed de SOLID.

---

# Conclusiones

La aplicación de Replace Conditional with Polymorphism y Guard Clauses permitió reducir significativamente la complejidad ciclomática y mejorar la mantenibilidad del proyecto. Las métricas obtenidas en SonarQube muestran una disminución importante de la deuda técnica y de los code smells sin afectar el comportamiento funcional del sistema. El uso de pruebas unitarias previas a la refactorización garantizó que las mejoras estructurales se realizaran de forma segura y controlada.
