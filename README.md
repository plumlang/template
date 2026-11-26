# my-app

A [Plumlang](https://plum.elixpo.com) project, started from
[plumlang/template](https://github.com/plumlang/template).

## Start

1. Click **Use this template** → **Create a new repository**.
2. Rename the project: change `name` in `plum.toml`, and rename
   `src/my_app.plum` and `src/my_app_test.plum` (and the `seed ./my_app`
   lines) to match. Or start from the command line instead: `plum new NAME`
   makes the same project with your name.
3. Install Plumlang if you haven't: see [plum.elixpo.com/docs/install](https://plum.elixpo.com/docs/install/).

## Commands

```sh
plum run .           # run src/main.plum
plum test            # run the tests: test_ functions in *_test.plum files
plum fmt .           # format every .plum file
plum check .         # report every error without running
plum add NAME        # add a package from Orchard
```

Every push and pull request runs `plum check`, `plum fmt --check` and
`plum test` on Linux, macOS and Windows (`.github/workflows/ci.yml`, with
[setup-plum](https://github.com/plumlang/setup-plum)).

## Layout

| File | What |
|---|---|
| `plum.toml` | The package: name, version, entry and library files |
| `src/main.plum` | The program, what `plum run .` runs |
| `src/my_app.plum` | The library, what `seed my_app` gives projects that depend on this one |
| `src/my_app_test.plum` | Its tests |

Learn the language: [the tour](https://plum.elixpo.com/docs/tour/) ·
[the reference](https://github.com/plumlang/plumlang/blob/main/docs/reference.md) ·
[the playground](https://plum.elixpo.com/playground/).

The files in this template are under the 0BSD licence (LICENSE): use them
however you like, no attribution needed.
