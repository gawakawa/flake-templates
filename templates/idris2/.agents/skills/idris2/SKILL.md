---
name: idris2
description: "Write and fix Idris2 code with the compiler in the loop: inspect holes, case-split, search by type, and avoid Haskell habits that break in Idris2. Use whenever editing .idr files, hitting an Idris2 type error, or needing a function you cannot name. Triggers on 'Idris で書く', 'Idris の型エラー', 'write Idris2'."
user-invocable: true
disable-model-invocation: false
allowed-tools: Bash
---

# Idris2

Let the type checker drive: write `?hole`s, ask the compiler, fill them in.

## REPL commands from the shell

`--find-ipkg` picks up `sourcedir = "src"` from the `.ipkg`; without it local imports fail.
Lines and columns are 1-based. Edit commands only print the result; apply it to the file yourself.

```sh
idris2 --find-ipkg src/Main.idr --client ':m'                         # holes and their types
idris2 --find-ipkg src/Main.idr --client ':t rhs'                     # hole context: bound vars and goal
idris2 --find-ipkg src/Main.idr --client ':cs 7 8 xs'                 # case-split xs on line 7
idris2 --find-ipkg src/Main.idr --client ':ps 7 rhs'                  # proof search for a hole
idris2 --find-ipkg src/Main.idr --client ':ml 7 rhs'                  # lift a hole into a lemma
idris2 --find-ipkg src/Main.idr --client ':search List a -> Maybe a'  # type search, imported modules only
idris2 --typecheck hello.ipkg                                         # whole package, silent on success
```

## Differences from Haskell

- `:` annotates types, `::` is cons.
- Declare before use: put the signature above the first use, or wrap in `mutual`.
- Unbound implicits (`n` in `Vect n a`) are erased. To use one at runtime, bind it: `{n : Nat} -> Vect n a -> Nat`. Otherwise: `n is not accessible in this context`.
- Definitions are private by default. `export` exposes only the type; use `public export` when other modules must reduce the definition (type synonyms, type-level functions, constructors).
- Start modules with `%default total`; mark exceptions `covering` or `partial`.
- `prelude` and `base` are always available. `contrib`, `linear`, `network`, `test` need `depends = ...` in the `.ipkg`.
