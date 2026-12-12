# SymJ

SymJ is a Julia ecosystem for symbolic mathematics, centered on a computer algebra system written in Julia.

- [SymJ.jl](https://github.com/jverzani/SymJ.jl) is the core computer algebra system, with symbolic expressions, simplification, differentiation, equation solving, and more.
- [RischIntegrate.jl](https://github.com/jverzani/RischIntegrate.jl) provides symbolic integration using the Risch algorithm and extensions, working with Julia symbolic types that support TermInterface.
- [GruntzLimit.jl](https://github.com/SymJ-jl/GruntzLimit.jl) computes symbolic limits using the Gruntz algorithm for TermInterface-compatible expressions.
- [SymJOSR.jl](https://github.com/SymJ-jl/SymJOSR.jl) brings OpenSymbolicRules rule sets, including RUBI integration rules, to SymJ.
- [SymJIntegrate.jl](https://github.com/SymJ-jl/SymJIntegrate.jl) provides symbolic integration for SymJ, combining RischIntegrate and SymJOSR.

SymJ.jl and RischIntegrate.jl are currently hosted under jverzani and are planned to move to this organization.
