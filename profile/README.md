# Allied Mastercomputer

Open building blocks for terminal AI harnesses, written in Rust.

A terminal harness is an application that lets a person work with a model agent from the command line. It draws a
screen, speaks a session protocol with its agent, and sends model work to one or more providers. We build each of these
layers as a small, application-neutral library, so a harness takes the layers it needs and keeps its own domain to
itself.

## Repositories

| Repository | Layer | What it provides |
|---|---|---|
| [**roselle**](https://github.com/Allied-Mastercomputer/roselle) | Design | Design tokens, terminal pets and a ratatui widget kit: what a harness draws with. |
| [**bethel**](https://github.com/Allied-Mastercomputer/bethel) | Harness | The terminal app runtime, the agent session protocol and the agent screen. Built on roselle. |
| [**zaratul**](https://github.com/Allied-Mastercomputer/zaratul) | Model work | Routes a harness's model requests across Claude Code, DSH and any ACP agent, under a policy the harness sets. |

```text
 application ──► bethel (runtime · session protocol · agent screen) ──► roselle (tokens · pets · kit)
      │
      └────────► zaratul (router · policy · drivers) ──► Claude Code · DSH · ACP agents
```

The repositories are independent. roselle and zaratul depend on no other repository here, bethel depends on roselle,
and each one is consumed by git tag.

## Principles

- **Application-neutral.** No library here names an application, and a check in each gate enforces it. An application
  supplies its own themes, pets, roles and configuration.
- **Explicit over implicit.** Routing is configuration, policy is enforced or the request is refused, and nothing runs
  looser than it was asked to.
- **Small, typed ports.** Each boundary is a small trait or a serde type with a scripted fake, so every layer is tested
  without a terminal, a network or a real model.
- **One gate.** `nix flake check` in each repository runs rustfmt, pedantic clippy with `-D warnings`, tests and
  snapshots, ast-grep rules, taplo and cargo-deny. `unsafe` code is denied.

## Working with us

Each repository has its own README with its crates, how to depend on it and how to run its gate. Issues and pull
requests are welcome; run `nix flake check` before you open one.

## License

Everything public here is licensed under MIT OR Apache-2.0, at your option.
