# Aula Prática de TDD (Test-Driven Development)

Implementación paso a paso del ejemplo clásico de **Money** del libro *Test-Driven Development: By Example* de Kent Beck (Capítulos 1 al 11), siguiendo la guía práctica del libro *Engenharia de Software Moderna* (Prof. Marco Tulio Valente).

## Objetivo

Reproducir un flujo real de desarrollo guiado por pruebas (**TDD**) aplicando el ciclo **Rojo → Verde → Refactor** de manera incremental:

1. **Rojo:** escribir una prueba que falle para la nueva funcionalidad.
2. **Verde:** implementar el código mínimo necesario para hacer pasar la prueba.
3. **Refactor:** eliminar duplicación y mejorar el diseño manteniendo todas las pruebas en verde.

## Tecnologías

- **Java 17**
- **Maven**
- **JUnit 5 (Jupiter)**

## Estructura del proyecto

```text
.
├── pom.xml
└── src
    ├── main
    │   └── java
    │       └── Money.java
    └── test
        └── java
            └── MoneyTest.java
```

## Evolución del diseño (Historial TDD)

El historial de commits refleja fielmente la evolución progresiva del código y las pruebas:

1. **Hito 1:** Configuración inicial del proyecto Maven, clase `Dollar` inicial y primera prueba `testMultiplication()`.
2. **Hito 2:** Implementación real e inmutable de `Dollar`, método `equals()`, incorporación de `Franc` y extracción de la superclase `Money`.
3. **Hito 3:** Comparación de clases en `equals()`, conversión de `Money` en clase abstracta e introducción de los métodos fábrica `Money.dollar()` y `Money.franc()`.
4. **Hito 4:** Incorporación de `currency()` y refactorización progresiva moviendo el atributo `currency` y el constructor hacia `Money`.
5. **Hito 5:** Unificación de `times()` y comparación por `currency()` en `Money` concreta, eliminando las subclases redundantes `Dollar` y `Franc`.

## Cómo ejecutar las pruebas

Requisitos: JDK 17+ y Apache Maven instalados.

```bash
mvn clean test
```
