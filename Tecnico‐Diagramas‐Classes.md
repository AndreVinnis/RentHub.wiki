# Diagrama de classes

**Última atualização:** 14/04/2026  
**Responsável:** André Vinícius

---

## Observação sobre o modelo

Em microserviços, cada serviço possui seu próprio modelo de domínio isolado. Referências entre serviços são feitas exclusivamente por `UUID` — nunca por objetos compartilhados. Os diagramas abaixo refletem esse isolamento.

---

## User service

```mermaid
classDiagram
  class User {
    +UUID id
    +String name
    +String email
    +String passwordHash
    +CPF cpf
    +String phone
    +UserRole role
    +UserStatus status
    +LocalDateTime createdAt
    +LocalDateTime updatedAt
  }
  class CPF {
    +String value
    +validate() boolean
    +format() String
  }
  class UserRole {
    <<enumeration>>
    LOCADOR
    LOCATARIO
    ADMIN
  }
  class UserStatus {
    <<enumeration>>
    PENDING_VERIFICATION
    ACTIVE
    SUSPENDED
  }
  User --> CPF : possui
  User --> UserRole : tem
  User --> UserStatus : tem
```

---

## Item service

```mermaid
classDiagram
  class Item {
    +UUID id
    +UUID ownerId
    +String title
    +String description
    +ItemCategory category
    +BigDecimal dailyRate
    +ItemStatus status
    +LocalDateTime createdAt
    +LocalDateTime updatedAt
  }
  class ItemAvailability {
    +UUID id
    +UUID itemId
    +LocalDate startDate
    +LocalDate endDate
    +AvailabilityReason reason
  }
  class ItemPhoto {
    +UUID id
    +UUID itemId
    +String url
    +Integer order
  }
  class ItemCategory {
    <<enumeration>>
    IMOVEL
    VEICULO
    EQUIPAMENTO
  }
  class ItemStatus {
    <<enumeration>>
    AVAILABLE
    PAUSED
    RENTED
    REMOVED
  }
  class AvailabilityReason {
    <<enumeration>>
    RENTED
    BLOCKED_BY_OWNER
  }
  Item "1" --> "0..*" ItemAvailability : tem
  Item "1" --> "0..*" ItemPhoto : tem
  Item --> ItemCategory : tem
  Item --> ItemStatus : tem
  ItemAvailability --> AvailabilityReason : tem
```

---

## Rental service

```mermaid
classDiagram
  class Rental {
    +UUID id
    +UUID itemId
    +UUID locadorId
    +UUID locatarioId
    +LocalDate startDate
    +LocalDate endDate
    +BigDecimal totalAmount
    +RentalStatus status
    +LocalDateTime createdAt
    +LocalDateTime updatedAt
    +calculateTotal() BigDecimal
    +approve() void
    +reject() void
    +complete() void
    +cancel() void
  }
  class RentalStatus {
    <<enumeration>>
    REQUESTED
    APPROVED
    REJECTED
    IN_PROGRESS
    COMPLETED
    CANCELLED
  }
  Rental --> RentalStatus : tem
```

---

## Contract service

```mermaid
classDiagram
  class Contract {
    +UUID id
    +UUID rentalId
    +UUID locadorId
    +UUID locatarioId
    +String content
    +String pdfUrl
    +ContractStatus status
    +LocalDateTime locatarioSignedAt
    +LocalDateTime locadorSignedAt
    +LocalDateTime createdAt
    +signByLocatario() void
    +signByLocador() void
    +isFullySigned() boolean
  }
  class ContractStatus {
    <<enumeration>>
    GENERATED
    SIGNED_BY_LOCATARIO
    SIGNED_BY_LOCADOR
    FULLY_SIGNED
  }
  Contract --> ContractStatus : tem
```

---

## Payment service

```mermaid
classDiagram
  class Payment {
    +UUID id
    +UUID rentalId
    +UUID locatarioId
    +UUID locadorId
    +BigDecimal amount
    +PaymentStatus status
    +LocalDateTime paidAt
    +LocalDateTime releasedAt
    +LocalDateTime createdAt
    +release() void
    +refund() void
    +cancel() void
  }
  class PaymentEvent {
    +UUID id
    +UUID paymentId
    +PaymentStatus fromStatus
    +PaymentStatus toStatus
    +String reason
    +LocalDateTime occurredAt
  }
  class PaymentStatus {
    <<enumeration>>
    PENDING
    IN_ESCROW
    RELEASED
    REFUNDED
    CANCELLED
  }
  Payment "1" --> "0..*" PaymentEvent : registra
  Payment --> PaymentStatus : tem
  PaymentEvent --> PaymentStatus : fromStatus
  PaymentEvent --> PaymentStatus : toStatus
```

---

## Review service

```mermaid
classDiagram
  class Review {
    +UUID id
    +UUID rentalId
    +UUID reviewerId
    +UUID reviewedId
    +Integer rating
    +String comment
    +ReviewType type
    +LocalDateTime createdAt
    +validate() void
  }
  class ReviewType {
    <<enumeration>>
    LOCADOR_AVALIA_LOCATARIO
    LOCATARIO_AVALIA_LOCADOR
  }
  Review --> ReviewType : tem
```

---

## Histórico de revisões

| Data | Alteração | Autor |
|------|-----------|-------|
| 14/04/2026 | Versão inicial com todos os serviços | André Vinícius |
