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

## Checking

While editing, check only the file you change: `idris2 --find-ipkg --check src/Foo.idr`. Type-check and build the whole package once, at the end.

## Differences from Haskell

- `:` annotates types, `::` is cons.
- Declare before use: put the signature above the first use, or wrap in `mutual`.
- Unbound implicits (`n` in `Vect n a`) are erased. To use one at runtime, bind it: `{n : Nat} -> Vect n a -> Nat`. Otherwise: `n is not accessible in this context`.
- A lowercase name in a type that is not bound there becomes a new implicit argument, even if a definition with that name exists. Qualify it with its module:

  ```idris
  edgeCount : Nat
  edgeCount = 12

  Flips : Type
  Flips = Vect edgeCount Bool                -- wrong: a new implicit {edgeCount : Nat}, any length
  Flips = Vect Configuration.edgeCount Bool  -- right: the definition above, length 12
  ```

- Definitions are private by default. Leave a definition private if no other module uses it, `export` it if other modules need only its type, and `public export` it if they must reduce it or use its constructors or fields in type checking (type synonyms, type-level functions, proofs by `Refl`).
- Start every module, tests included, with `%default total`. Mark only the definitions that are not total, such as `main`, with `partial`; never make a whole module `covering`.
- `prelude` and `base` are always available. `contrib`, `linear`, `network`, `test` need `depends = ...` in the `.ipkg`.

## Writing

- Before writing a lemma, a conversion, or an interface, search `prelude`, `base`, `contrib` and every dependency (`:search`, `:browse Data.Vect`). State algebraic laws as instances of existing records, for example `Monoid` from idris2-algebra, and take the laws from the instance.
- Name predicates and decision procedures with a stative verb in the positive: `isElem`, `hasRow`, `isAligned`; not `checkElem` or `isNotFlipped`.
- Put the arguments that stay fixed first and the one that varies last, so that partial application reads naturally: `isAligned positions turns i`, used as `all (isAligned positions turns)`.
- Give a long type a `--` comment on the right of every assumption and of the conclusion, so that the comments read top to bottom as one statement. If the comments still do not make it readable, the type has too many arguments; change the type.

  ```idris
  ||| If every term but one is 0, the sum is that term
  sumIsSingleTerm :
    (terms : Vect k (Fin (S m))) -> (i : Fin k) ->
    ((other : Fin k) ->           -- for every index other,
      Not (other = i) ->          -- if other is not i,
      index other terms = 0) ->   -- the term at other is 0;
    addAll terms = index i terms  -- then the sum is the term at i
  ```
