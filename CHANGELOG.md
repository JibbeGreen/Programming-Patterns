## \[1.0.0] - 2026-09-05

### First Release

* Includes Combinator, Command, EventBus, Mediator, ServiceLocator, SOAP, StateMachine and Vistor patterns.

## \[Unreleased]

* `StateMachine` checks transitions in the order they were added (they were kept in a `HashSet`, which doesn't promise an order).
