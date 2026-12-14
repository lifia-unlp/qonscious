# Understanding `run_conditionally`

The [workflow diagram](../index.md#how-to-use-qonscious) shows how the backend adapter, merit checks, and actions fit together.

Each `MeritComplianceCheck` evaluates its figure of merit through the backend adapter and applies a decision function to the measurement. Qonscious evaluates every check and passes the collected measurements to the selected action along with the adapter. Use `QonsciousCircuit` to run a circuit or `QonsciousCallable` to run a callback.

For the function signature and return type, see [Conditionally running circuits](../reference/index.md#conditionally-running-circuits).
