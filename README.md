# TypeScript Design Pattern and SOLID principles

- [TypeScript Design Pattern and SOLID principles](#typescript-design-pattern-and-solid-principles)
  - [Sections](#sections)
    - [Section 1 - Introduction](#section-1---introduction)
      - [What are Design Patterns?](#what-are-design-patterns)
      - [Why do we use it?](#why-do-we-use-it)
      - [Caution and Considerations](#caution-and-considerations)
      - [Main Categories](#main-categories)
  - [References](#references)

---

## Sections

### Section 1 - Introduction

#### What are Design Patterns?

- Design Patterns (DP) are reusable solutions to common problems that arise in software design, particularly in the context of object-oriented programming (OOP)
- It is a template or structure for solving certain types of problems.

#### Why do we use it?

- Reusability: tried-and-tested solutions to common problems, so it will reduce the time and effort needed to solve them.
- Improved communication: It provides a shared vocabulary and understanding among developers
- Best practices: They encapsulate the best practices of experienced software developers
- Maintainability: Implementing DP often results in more maintainable code, making it easy to update, debug, and extend in the future

#### Caution and Considerations

- It is not always the best fit for a specific problem or context.
- Contextual differences: Each design pattern is created to address specific problems under certain conditions. A pattern that works well in one context might not be suitable for another.
- Over-engineering: Apply a design pattern even when a simpler solution would make the code more complex and harder to maintain.
- Performance implications: It can introduce additional layers of abstraction or indirection.
- Evolving requirements: Design pattern that initially seemed like a good fit may no longer be appropriate if projects grow and requirements change

#### Main Categories

- Creational Design Patterns
  - Focused on the process of object creation.
  - Provide a way to create objects while hiding the creation logic, rather than instantiating objects directly using the new operator.
  - Allows for more flexibility when deciding which objects need to be created for a given use case.
- Structural Design Patterns
  - Focused on the composition of classes and objects.
  - It helps in forming large structures using classes and objects, while also ensuring that the structures are scalable, efficient, and maintainable.
- Behavioral Design Patterns
  - Focused on how objects interact and communicate with each other, as well as how the flow of control is organized within a system.
  - It defines the protocols for communication between objects and helps in distributing responsibility to ensure that the system is efficient, maintainable, and scalable

---

## References

- [Refactoring.Guru](https://refactoring.guru/)
