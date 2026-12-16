## Elisp Best Practices

### No Side Effects on Load

Loading a file must not alter the user's active editing behavior: do not enable modes, run activation hooks, or mutate active buffers. Activation must be explicit (user calls a command or enables a mode). Declarative package registration is acceptable at load time when it is the package boundary: mode associations, backend registrations, action registrations, cleanup hooks, and similar integrations.

### Naming

- **Public symbols**: use a consistent package prefix (e.g., `pkg-`, `my-`) for functions, variables, faces, and other top-level API. No double dash for public API.
- **Private/internal**: use a double-dash prefix (e.g., `pkg--helper`). Private scope belongs to the owning subsystem rather than necessarily to one file: split files in the same subsystem may share private symbols when ownership remains clear and intentionally lazy compile-time boundaries have explicit declarations. Never call them from outside the owning subsystem.
- **External private symbols**: never call another package's double-dash symbols. If the package needs behavior that only exists behind a private helper, add or request a public API in that package and depend on the version that provides it.
- **Lisp case**: use lowercase words separated by hyphens, not `snake_case` or `camelCase`.
- **Predicates**: single-word names end in `p`; multi-word names end in `-p`.
- **Faces**: prefer names without a redundant `-face` suffix for new APIs. Preserve an established public face-naming convention rather than introducing inconsistency or renaming customization symbols solely for style.
- **Unused bindings**: prefix unused lexical variables and arguments with `_`.

### Layout and Syntax

- Let Emacs indentation be the source of truth. Indent with spaces, never hard tabs, and do not manually align code against Emacs's indentation rules.
- Keep trailing closing parentheses together instead of placing each parenthesis on a separate line.
- Separate unrelated top-level forms with a blank line. Closely related definitions may remain grouped.
- Keep lines near 80 characters where feasible, but treat this as a readability target rather than a reason to split clear strings, URLs, or forms unnaturally.
- Use `when` for a single positive branch and `unless` for a single negated branch. Do not add a redundant `progn` where the surrounding form already accepts a body.
- Use `not` for boolean negation and `null` when specifically testing for the empty list.
- Prefer chained comparisons such as `(< lower value upper)` and idioms such as `(1+ value)` / `(1- value)` over reconstructed equivalents.

### Control Flow

- Avoid deep `let` -> `if` -> `let` chains. Favor flat, linear control flow.
- Use `if-let*`, `when-let*` for conditional binding.
- Use `pcase` / `pcase-let` for structured destructuring instead of nested `car`/`cdr`/`nth`.
- Prefer `cl-loop` over `dolist` + manual accumulators for non-trivial iteration. `cl-reduce` is acceptable for simple single-operation folds.
- Do not use `mapcar` when its result is discarded. Use `dolist` for multi-form side effects and `seq-do` when applying one existing function for side effects.
- Prefer idiomatic primitives over reconstructed equivalents. For example, use `vconcat` to build vectors from lists rather than `apply #'vector`, and return predicate values directly instead of wrapping them in `(not (null ...))`.

### Data Shape and Abstraction

- Prefer `let*`, `pcase-let`, alists/plists, small helpers, or table-driven mappings for short-lived context.
- Avoid more than three or four positional parameters. When argument order becomes hard to remember, use `cl-defun` keyword arguments or pass a clearly documented plist/alist instead.
- Reserve `cl-defstruct` or object-style layers for stable data that crosses module or lifecycle boundaries, such as connection, result, request, or protocol state.
- A short, linear `let*` is often clearer than a one-use context object plus accessors.
- Treat helper piles as design debt. If several private functions only rename, strip, forward, or wrap data for one call path, collapse them into direct code or a table-driven mapping. If the helpers are hiding a larger ownership problem, extract the whole workflow with its state and commands instead of creating a vague `utils` module.

### Functions and Registrations

- Use `#'function-name` when passing a function value in executable code so the byte-compiler can validate it. Plain quoting remains appropriate when the symbol is data rather than a function value.
- Use lambdas for genuinely local behavior. Hooks, keymaps, advice, customizable callbacks, and other long-lived registrations should normally reference a named function.
- Do not wrap an existing function in a lambda that only forwards the same arguments. Register the function directly.

### Macros

- Do not write a macro when a function can express the behavior. Use macros only when evaluation control or syntax transformation is part of the contract.
- Design the intended call form before implementing the macro. Keep the macro as a thin syntax layer and move computation or runtime behavior into ordinary functions that can be called and tested directly.
- Use backquote and unquote instead of manually assembling expansions with `list` and `cons`.
- Prevent variable capture with generated symbols such as `make-symbol` or `cl-gensym`, and ensure arguments are not evaluated more times than the macro contract promises.
- Declare an Edebug `debug` specification for every macro. Add an `indent` declaration whenever its body should not be indented like an ordinary function call.

### Error Handling

- **`user-error`** for user-caused problems. Does NOT trigger `debug-on-error`.
- **`error`** for programmer bugs only.
- **`condition-case`** only at explicit boundaries or around genuinely recoverable non-essential operations. Do not catch internal failures just to return a plausible default.
- Do not wrap standard errors without adding semantics. Use `user-error` or `error` directly unless a wrapper adds behavior that the builtin does not provide and the docstring names that behavior.
- Error messages should state what is wrong, not what should be (e.g., "Not connected" not "Must be connected").

### State Management

- **`defvar-local`** for all per-buffer state. Set with `setq-local` in mode bodies.
- **Plain `defvar`** for global/shared state.
- **`defcustom`** for user-configurable values. Always specify `:type` precisely (`natnum`, `string`, `boolean`, `(choice ...)`) and `:group`.
- Major modes must make their state buffer-local.

### Mode Definitions

- Read-only UI buffers derive from `special-mode`.
- Editing buffers derive from the right parent (`sql-mode`, `comint-mode`, etc.).
- Register buffer-local hooks in the mode body with LOCAL=`t`.

### Rendering

- Use text properties for data-bearing annotations; overlays only for ephemeral visuals.
- Build render buffers from cached data, not by reparsing displayed text.
- Rendering should be deterministic from structured buffer-local state. Do not derive behavior from visible strings when text properties or cached data can carry the state.

### Emacs Infrastructure

- Prefer stock Emacs primitives and protocols over custom frameworks: `completing-read`, `special-mode`, standard hooks, text properties, and `text-property-search-forward` are usually better starting points than bespoke dispatch, UI, or parsing layers.
- Keep target resolution, action definition, and action presentation separate. Presentation integrations such as menus, prefix command UIs, or external action packages should not become independent business-logic systems.

### Transient Menus

- Use public Transient APIs. Declare and test the lowest version the package needs.
- Keep descriptions and availability predicates cheap. Read existing state so redraws do not trigger database queries, network requests, or subprocesses.
- Pass the selected target through `:scope`. Prefer native infixes for user options and read them with `transient-args` and `transient-arg-value`.
- Use `:transient t` for repeatable controls. Let one-shot actions exit by default.
- Show the current value for settings. Label actions with what pressing the key will do, such as `Like` or `Unlike`.
- Preserve `C-g` for cancellation and nested return. Respect existing entry points and bindings. Bind `q` explicitly if it should close the menu.

### Autoloads

- Add `;;;###autoload` to user-facing commands (entry points users call via `M-x`) and user-facing minor modes.
- Do NOT autoload internal helpers, variables, or private modes.
- Internal modes, mode maps, and hooks that are not part of the user-facing API should use a double-dash prefix (`pkg--foo-mode`, `pkg--foo-mode-map`, `pkg--foo-mode-hook`).

### Completion

- Use standard `completing-read` for interactive selection unless the package has a specific reason to provide a custom reader.
- Completion-at-point functions should stay close to the Emacs protocol: compute bounds and candidates directly, return the standard completion list, and avoid a separate completion context model unless multiple real call paths share it.
- CAPFs should return quickly, use `:exclusive 'no` when they should compose with other completion sources, and avoid synchronous work that can re-enter or block the UI unless the backend explicitly supports it.
- Add CAPFs buffer-locally with `add-hook` and LOCAL=`t`.

### Dependencies

- Load library dependencies with `require`, not `load` or `load-library`, so loading is feature-based and idempotent.
- `cl-lib` functions require `(require 'cl-lib)` — do not rely on transitive loading.
- Avoid `eval-when-compile` for runtime-needed dependencies.
- Add explicit `declare-function` or `defvar` forms when an intentionally lazy or cyclic module boundary leaves the owning module unloaded during byte-compilation. A mandatory top-level `require` already supplies the owner's contracts; do not repeat them as declarations.
- Do not use declarations as boundary patches. A new `declare-function` to a higher-level module, or to an external private symbol, is a design smell; move the interface to the owner module or expose a real public API instead.
- Treat optional dependencies as optional: load them only at the point of use, document them separately from required dependencies, and produce a clear boundary error or warning when a package is missing or too old for the required public API. Do not silently downgrade behavior or call private APIs instead.
- Compatibility shims should stay under the package's private prefix. If the
  upstream function exists, prefer a prefixed `defalias` over an unprefixed
  replacement that can confuse package tooling.
- Avoid `with-eval-after-load` in package code unless it is registering an
  optional integration at a clear package boundary.

### Quality Checks

- Every file enables lexical binding in its file header.
- Every file ends with `(provide 'pkg)` / `;;; pkg.el ends here`.
- Byte-compile every distributable `*.el` file with zero warnings.
- Run `checkdoc` with zero warnings.
- Run `package-lint` with zero warnings for distributable package files.
- Treat byte-compilation, `checkdoc`, and `package-lint` as mandatory pre-commit quality gates for MELPA/ELPA-style packages.
- All public `defun`, `defmacro`, `defcustom`, and `defvar` forms must have docstrings.
- Docstring first line must be a complete sentence ending with a period.
- Function and macro docstrings should begin with a concise imperative summary where practical.
- Argument names in docstrings should be UPPERCASED and described in the order they are used.
- Do not indent docstring continuation lines merely to align them with the opening quote; that indentation is visible in help output.
- For split packages, run checkdoc across all distributable `*.el` files, not
  only the main package entry file.

### MELPA / Package Conventions

- First line: `;;; file.el --- Short description -*- lexical-binding: t; -*-`
  - Description must NOT contain "for Emacs" or the package name — both are redundant.
  - Keep the description under 60 characters.
- Required headers for the main package file: `;; Author:`, `;; URL:`, `;; Version:`, `;; Package-Requires:` (list all direct required dependencies with minimum versions, including the declared Emacs baseline).
- In a split package, package metadata belongs in the main package file only.
  Implementation files must not carry `;; Package-Requires:` headers.
- Split implementation files still need formal license metadata, preferably
  `;; SPDX-License-Identifier:`.
- Keep required MELPA checklist attribution, such as `;; Assisted-by: ...`, in
  the main package file when tooling materially assisted the package.
- When using `package-lint` on split implementation files, configure the main
  file (for example, `package-lint-main-file`) instead of duplicating package
  metadata across files.
- Last line: `;;; file.el ends here`
- Before using a newer Emacs API, verify when the symbol was introduced (`M-x find-function`). Guard or avoid symbols above the project's declared baseline.
