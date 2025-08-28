# BDD Jelly Belly

A Flutter project crafted to showcase disciplined development processes through **Behavior-Driven Development (BDD)** and **Test-Driven Development (TDD)**.

---

## Project Mission

**BDD Jelly Belly** isn't meant to be a fully featured app—it's a structured demonstration of:

- Writing user behavior scenarios first (BDD)
- Following the Red-Green-Refactor cycle (TDD)
- Ensuring clean, modular, and testable code in Flutter

---

## Learning Focus

- **BDD**: Defining app behavior via user-centric scenarios in Gherkin (e.g., using `feature` files).
- **TDD**: Writing failing tests first, implementing functional code, then refactoring safely.
- **Mocking & Isolation**: Using tools like `mocktail` or `Mockito` to simulate dependencies.
- **Clean Architecture**: Organizing code layers clearly (features → presentation → services), each driven by tests.

---

## Typical Workflow

```gherkin
Feature: Browse Jelly Beans

  Scenario: View list of jelly beans
    Given the app is loaded
    When the user views the jelly bean list
    Then they should see a list of jelly bean flavors
```
