# param-center

A small, embeddable **parameter center** for C++17 applications: one in-process place for modules to declare, read, and update parameters, with change notifications and defaults.

> **Early development.** Requirements, API shape, and edge-case behavior are intentionally not fixed yet and will be shaped through Issues and design discussions. The notes below are a starting point, not a final specification.

## Idea

Applications often accumulate scattered configuration getters and module-specific settings. `param-center` aims to provide a small, reusable library that gives parameters a single home:

- register parameters with defaults and optional validation;
- read and update typed values safely;
- reset values to their defaults;
- observe meaningful value changes;
- inspect a snapshot of current parameters for diagnostics.

## Initial direction

- C++17, header-only, no third-party dependencies.
- CMake-based build and self-contained unit tests.
- No file I/O, network access, CLI, GUI, or thread-safety requirements in the first iteration.
- Concrete parameter types, interfaces, validation rules, notification semantics, and edge cases will be decided during requirements analysis.

## Contributing

Use Issues to propose use cases, requirements, or design questions. Please include a small usage example when suggesting an API.

## License

[MIT](LICENSE)
