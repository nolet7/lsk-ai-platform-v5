# sandbox

- **Plane:** C. Agents, safety, and knowledge
- **Architecture box:** Sandbox (no egress, time cap, runs generated code)
- **JD sources:** JD 1 and JD 2 (isolation boundaries for agents with real tool access)

## Purpose

Run any code an agent generates, in an isolated environment that cannot reach the network, cannot run forever, and cannot touch host resources.

## Create here

- Isolated execution: container or microVM with a read-only base image and a scratch volume.
- Network policy: deny all egress by default. Allow only explicit internal endpoints if a use case needs them.
- Limits: CPU, memory, wall-clock time, and output size.
- Result contract: stdout, stderr, exit code, and produced files, returned to the agent runtime.

## Steps

1. Enforce no egress first, and test it with a request to an external host that must fail.
2. Add the time cap and kill path.
3. Log every execution with its code hash, not the code itself where it contains data.

## Done when

Generated code that tries to reach the internet, loops forever, or writes outside scratch fails with a clear, logged error.
