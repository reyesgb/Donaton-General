# Donaton - Plataforma de Gestión de Ayuda Humanitaria

## Descripción
Donaton es una plataforma desarrollada con arquitectura de microservicios para gestionar ayuda humanitaria en situaciones de emergencia.

El sistema permite:

- Registrar usuarios
- Iniciar sesion
- Registrar donaciones
- Generar reportes de necesidades en terreno
- Coordinar envíos logísticos
- Visualizar información desde una interfaz web moderna

---

# Arquitectura del Proyecto

El sistema está dividido en 3 microservicios:

##Microservicio  Usuarios
Puerto: 8083

- Registrar Usuario
- Login Usuario

## Microservicio Donaciones
Puerto: 8080

Funciones:
- Registrar donaciones
- Listar donaciones
- Consultar necesidades desde otro microservicio

Patrones utilizados:
- Factory Pattern
- Circuit Breaker

---

## Microservicio Necesidades
Puerto: 8081

Funciones:
- Registrar reportes de terreno
- Listar necesidades humanitarias

---

## Microservicio Logística
Puerto: 8082

Funciones:
- Gestionar despachos
- Coordinar transporte de ayuda
- Relacionar necesidades con envíos

---

# Tecnologías Utilizadas

## Backend
- Java
- Spring Boot
- Spring Data JPA
- H2 Database
- Resilience4J
- Maven

## Frontend
- React
- Axios
- TailwindCSS
- React Router

---

# Base de Datos

Cada microservicio utiliza:
- Base de datos H2 independiente
- Persistencia mediante Spring Data JPA

---

# Patrones de Diseño Implementados

## Factory Pattern
Ubicación:
Microservicio Donaciones

Se utiliza para procesar distintos tipos de donaciones.

Clases:
- DonacionFactory
- DonacionTipo
- DonacionAlimento
- DonacionDinero

---

## Circuit Breaker
Ubicación:
Microservicio Donaciones

Se utiliza para evitar fallos cuando el microservicio de necesidades no responde.

Implementado con:
- Resilience4J

---

# Cómo Ejecutar el Proyecto

## 1. Clonar repositorio

```bash
git clone URL_DEL_REPOSITORIO
```

---

## 2. Ejecutar microservicios

Ejecutar cada proyecto Spring Boot:

- MicroservicioDonacionesApplication
- MicroservicioNecesidadesApplication
- MicroservicioLogisticaApplication
- MicroservicioUsuarioApplication

---

## 3. Ejecutar frontend

```bash
npm install
npm run dev
```
"Recordar ingresar a la carpeta main de frontend que esta dentro del mismo frontend"
---

# Puertos del Sistema

| Servicio | Puerto |
|---|---|
| Frontend React | 5173 |
| Donaciones | 8080 |
| Necesidades | 8081 |
| Logística | 8082 |
| Usuario   | 8083 |

---

# Funcionalidades Principales

- Registro de donaciones
- Registro de necesidades
- Gestión logística
- Comunicación entre microservicios
- Persistencia de datos
- Arquitectura desacoplada
- Interfaz web moderna

