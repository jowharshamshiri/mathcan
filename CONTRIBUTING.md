# Working on mathcan

| Folder | Holds |
|---|---|
| `rack.toml.wstemplate` | The can's name, toolchain, description and needs. Each commit writes `rack.toml` from it, with the commit's version: change this file, not `rack.toml` |
| `rack.toml` | The can's manifest. `rack lock` writes `MODULE.bazel` and `BUILD.bazel` from it |
| `src/` | The can's source and its tests |
| `specs/`, `proofs/` | What its functions may do beside their results, and the loops' invariants |

You need rack, the project tool of RattleRack, and its toolchain 0.27.376. Before a change is done:

```sh
rack lock && rack test        # every proof, and the tests
```

A change to what a function gives comes with a test that fails without it. Work the expected value out apart from this code.
