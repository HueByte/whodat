# mod

> **File:** `src/cli/src/commands/mod.rs`  
> **Kind:** file


This module declares and exposes the CLI command submodules under the `commands` namespace, effectively grouping the implementations for `alias`, `delete`, `login`, `lookup`, `me`, `register`, `set`, `update`, and `visibility`. It does not implement behavior itself; it serves as an organizational boundary that wires these submodules into the public API so other code can reference `commands::login`, `commands::register`, etc.

## Remarks
By keeping each command in its own module, this file acts as a light façade that allows independent evolution of each command while presenting a stable, cohesive surface to the rest of the application. The real logic lives in the respective submodules, and this file simply wires them into the `commands` namespace so other code can reference `commands::login`, `commands::register`, etc. This layout supports scalable CLI growth, as new commands can be added by introducing new submodules without altering the surrounding wiring.