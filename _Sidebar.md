# 📌 Modelo de Dominio – Sistema de Reservas

Este modelo representa las entidades principales del sistema y sus relaciones.

```mermaid
classDiagram
    class User {
        +Long id
        +String email
        +String password
    }

    class Room {
        +Long id
        +String name
        +Integer capacity
        +Boolean available
    }

    class Reservation {
        +Long id
        +LocalDate date
        +LocalTime startTime
        +LocalTime endTime
    }

    %% Relaciones
    User "1" --> "0..*" Reservation : realiza >
    Room "1" --> "0..*" Reservation : es reservada en >
