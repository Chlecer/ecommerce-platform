# Initial Architecture

## Modules
- identity-service
- customer-service
- product-service
- order-service
- payment-service
- notification-service
- audit-service

## Dependencies
- identity → customer
- customer → order
- product → order
- order → payment
- order → notification
- payment → notification
- audit ← all

## Communication
- REST synchronous between modules
- Events only for critical domain facts:
  - OrderCreated
  - PaymentConfirmed
  - CustomerUpdated
