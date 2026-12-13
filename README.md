# gh-ci-action

Composite actions for OCaml CI: a cached opam switch and a cached dune build
cache. Works on Linux, macOS and Windows.

## Performance

With a warm cache, the setup step takes under a minute on every OS, 8 to 15
times faster than a cold run. Times of the setup step with OCaml 5.4.0 in
[html_of_jsx run 39250813287](https://github.com/davesnx/html_of_jsx/actions/runs/39250813287)
(2026-10-19), cold (attempt 1) and warm (attempt 2):

| OS | Cold | Warm |
| --- | --- | --- |
| `ubuntu-latest` | 5m 36s | 40s |
| `macos-latest` | 10m 20s | 40s |
| `windows-latest` | 8m 59s | 59s |

## Usage

```yaml
steps:
  - uses: actions/checkout@v4

  - uses: ml-in-barcelona/gh-ci-action@v1
    with:
      ocaml-compiler: ${{ matrix.ocaml-compiler }}
      pins: |
        my-lib https://github.com/me/my-lib.git#<sha>
      with-doc: true
      with-dev-setup: true
      extra-packages: dune-release odoc-driver

  - uses: ml-in-barcelona/gh-ci-action/dune-cache/load@v1

  - run: make test

  - uses: ml-in-barcelona/gh-ci-action/dune-cache/save@v1
```

## Root action

Gives you an opam switch with the dependencies of the `*.opam` files in the
repository root.

- Exact cache hit: restores the switch and installs the system packages its
  opam packages need.
- Otherwise: restores an older switch and runs `opam update`, or runs
  `ocaml/setup-ocaml` when nothing matches. Then it pins, runs
  `opam install . --deps-only`, runs `opam clean` and saves the switch at once.
  By default it saves only on the default branch, and never under
  `pull_request_target`: pull requests read the default branch's caches, and
  their own saves would push those out.

| Input | Default | Meaning |
| --- | --- | --- |
| `ocaml-compiler` | required | Compiler version, or opam packages such as `ocaml-variants.5.4.0+ox,oxcaml-compiler.5.4.0-ox9`. |
| `opam-repositories` | `default: https://opam.ocaml.org` | `name: url` lines passed to `ocaml/setup-ocaml`, first one first. Another list gets its own cache prefix. |
| `install-deps` | `true` | `false` skips `opam install . --deps-only`; only `extra-packages` are installed. |
| `pins` | empty | One `<name>[.<version>] <url>` per line. |
| `with-test` | `true` | Adds `--with-test`. |
| `with-doc` | `false` | Adds `--with-doc`. |
| `with-dev-setup` | `false` | Adds `--with-dev-setup`. |
| `extra-packages` | empty | Space-separated packages, such as tools, installed after the dependencies. The `with-*` inputs do not apply to them. |
| `depext-bypass` | empty | Space-separated system packages that opam treats as installed, such as `npm` when `actions/setup-node` provides it. |
| `save` | `default-branch` | `default-branch` saves the switch only on the default branch, and never under `pull_request_target`; `always` saves it on every ref. |

Output: `cache-hit` (`true` when this call restored the exact key, else `false`).

One job uses one compiler. A second call with the same compiler and
`opam-repositories` reuses the switch. A second call with the same compiler and
other `opam-repositories` fails. A second call with another compiler restores
its cache over the first switch.

A pin URL with a branch or tag, or with no `#ref`, can get new commits. The
cache key includes the commit that ref points to now (`git ls-remote`), so a
new commit rebuilds the switch. When `git ls-remote` fails, the key holds the
ref name instead, and the step prints a warning. On Windows, the install runs
up to 3 times.

### OxCaml

OxCaml comes from its own opam repository, and some dependencies of a project
may not build there. Install only what the job needs:

```yaml
- uses: ml-in-barcelona/gh-ci-action@v1
  with:
    ocaml-compiler: ocaml-variants.5.4.0+ox,oxcaml-compiler.5.4.0-ox9
    opam-repositories: |
      ox: git+https://github.com/oxcaml/opam-repository.git
      default: https://opam.ocaml.org
    install-deps: false
    extra-packages: dune alcotest
```

## dune-cache

`dune-cache/load` restores the dune cache.

`dune-cache/save` saves the cache. Composite actions cannot run a step at job
end, so add this step yourself. Keep the default `if` (success only): after a
failed test, the cache holds its wrong output, and dune replays it in the next
run without running the test again. When the build added more than 1 MB to the
cache, it trims the cache to `max-size` (default `2GB`) and saves it. It does
nothing when `dune-cache/load` did not run. Like the root action, it saves only
on the default branch unless `save: always` is set.

## Cram tests

If cram tests run dune, turn off the dune cache inside them. Add
`(env (_ (env-vars (DUNE_CACHE disabled))))` to the root `dune` file.
