# Fundación ArborVida: gestión de reforestación comunitaria

[English](README.md)

Diseño e implementación completos de una base de datos relacional para una fundación ambiental ficticia que gestiona campañas de reforestación en Latinoamérica.

**Estado:** proyecto de curso terminado (Base de Datos I). La organización y todos los datos son ficticios.

## Problema y solución

La fundación llevaba sus datos en hojas de cálculo y papel, con redundancia, inconsistencias y sin análisis histórico ni control de concurrencia. La base normalizada centraliza la información, hace cumplir la integridad referencial, maneja roles y permite reportes sobre la efectividad de las campañas.

## Tecnologías

PostgreSQL 16, pgAdmin 4 y StarUML, desarrollado en Fedora.

## Esquema

11 tablas en cuatro capas de dependencia:

    Capa 1 (independientes):      organization, species, volunteer
    Capa 2 (especialización):     technical_volunteer, general_volunteer
    Capa 3 (FK 1:N):              zone, planting_event
    Capa 4 (N:M y monitoreo):     event_species, participation,
                                   monitoring, volunteer_certification

![Diagrama entidad-relación](diagrams/er_diagram.jpg)

- El voluntario se especializa en técnico y general (total y disjunta).
- `event_species` tiene clave compuesta, así que solo se monitorean especies plantadas.
- Las FK sobre datos históricos usan `ON DELETE RESTRICT`.
- Un trigger impide un monitoreo anterior al evento.
- Las 11 tablas están en 3FN (`docs/06_normalization.md`).

## Estructura

- `docs/`: las fases de diseño, normalización, álgebra y cálculo relacional.
- `diagrams/`: diagrama entidad-relación.
- `sql/`: creación de tablas, datos, consultas de verificación, usuarios y respaldo.

## Instalación

1. `CREATE DATABASE arborvida;`
2. Ejecuta `sql/01_create_tables.sql`.
3. Carga los datos con `sql/02_insert_data.sql`.
4. Ejecuta `sql/03_verification_queries.sql` (sus pruebas de integridad deben fallar con errores de restricción).
5. Crea usuarios y roles con `sql/04_users_permissions.sql`.

## Licencia

[MIT](LICENSE).
