# luajit-src 210.7.4+c6ffc14 local patch

Upstream: https://github.com/mlua-rs/luajit-src-rs, crates.io luajit-src
210.7.4+c6ffc14 (LuaJIT 2.1, commit c6ffc14), MIT licenses retained
(`LICENSE`, `luajit2/COPYRIGHT`). Branch `ferrum/luajit-src-210.7.4` starts
at upstream commit ddc97c1, the one the crate was published from; its
`luajit2` submodule points to the same branch of the LuaJIT fork
(https://github.com/ferrum-org/LuaJIT), which starts at c6ffc14 and holds
the hunks in `luajit2/`. ferrum applies it workspace-wide through its root
`[patch.crates-io]`; its only user is mlua (`xray-lua`), which runs Go's
`routing.script`, `dns.script` and noise `script` (gopher-lua there).
Diff against upstream: `git diff ddc97c1 -- src` here and
`git -C luajit2 diff c6ffc14`.

The hunks make LuaJIT show what gopher-lua 1.1.2 shows a script; each is
marked `XRAY:` in the source.

`src/lib.rs` also reruns the build script when `luajit2` changes (mlua-sys
watches only its own build directory).

## 1. Numbers print like gopher-lua

`lj_strfmt_num.c` (`lj_strfmt_wgonum`): every number-to-string conversion
(`tostring`, `..`, `table.concat`, `string.format`'s `%s`, `lua_tolstring`)
went through `%.14g` (`0.1 + 0.2` printed `0.3`). gopher-lua prints
`LNumber.String`: an integral value in the int64 range as an integer, else
Go's `fmt.Sprint(float64)`: the shortest digits that read back (`0.30000000000000004`),
`e` form below 1e-4 and from 1e6 on (`1.2345675e+06`, `1e-05`), `NaN`,
`+Inf`, `-Inf`. The shortest digits are the 15 rounded ones without
trailing zeros if they read back, else 16 (or, at a power of 2, the
16-digit neighbor above), else 17; subnormals try 1 to 17. A non-integral
number takes about 190 ns (16-17 digits up to 400 ns) instead of 100 ns;
integers are unchanged. Test:
`script_values_match_go` (crates/server/tests/e2e/lua_script_go_parity.rs)
against the Go binary, 200 generated values among them.

## 2. Runtime errors read like gopher-lua's

What a script's `pcall`/`xpcall` catches (tracebacks only reach the log):

- `lj_errmsg.h`, `lj_err.c`, `lj_meta.c`: gopher-lua's texts, without
  LuaJIT's variable names: `attempt to index a non-table object(nil) with
  key 'k'` (`lj_err_index`), `attempt to call a non-function object`,
  `cannot perform add operation between number and nil` (numeric strings
  count as numbers) and `... concat operation ...` (`lj_err_arith`),
  `__unm undefined`, `__len undefined` (`lj_err_undef`), `attempt to
  compare table with table` for equal types too, `for statement init /
  step / limit must be a number` (checked in that order; strings are not
  coerced), `bad argument #1 to rep (string expected, got nil)`: no
  quotes, `nil` for a missing argument, `self` counted like any argument.
  A function is named as the script called it (see §3); the sandbox's own
  Lua helpers (`PROTO_NOTAIL`) are transparent; a function called from C
  is `(anonymous)`.
- `lj_debug.c` (`lj_debug_addloc`): gopher-lua `where`: the position of
  the nearest caller that is a script (an `@` chunk, path in full, not
  shortened to 60 bytes); C functions and the sandbox's own Lua helpers
  are skipped, so `pcall(error, "x")` and an argument error of a function
  called from `pcall` carry the script's line too.
- `lib_base.c` (`error`): gopher-lua's level counts `error` itself
  (`error(m, 2)` names the function that called `error`), only strings get
  a position, a level past the stack gives `" " .. m`, and `error()` needs
  a value. `lj_err.c` (`luaL_where`) gives that `" "`.
- `lib_package.c`: `module x not found:` and the loaders' messages, then
  `, ` (gopher-lua `loModule`).

The sandbox (crates/app/lua) adds xpcall's handler error as its result
(not `error in error handling`) and gopher-lua's argument checks of
`pcall`, `xpcall`, `string.format` and `math.mod`. Tests:
`runtime_errors_read_like_gopher_lua` (crates/app/lua) and
`script_values_match_go` (crates/server/tests/e2e/lua_script_go_parity.rs).

- `lj_err.c` (`lj_err_stkov`): a stack overflow names the overflowing
  call's line (the call leaves a dummy frame; its caller is the script).

## 3. Only script functions are tail-called; no JIT

gopher-lua reuses the frame of a tail call to a Lua function only: a Go
function called by `return f(...)` runs above its caller, so errors name
`f` as the caller wrote it and give the caller's line.

- `lj_parse.c` (`parse_return`): `return f(...)` compiles to `CALLT`,
  then the plain `CALL` and `RETM` (also copied by `fs_fixup_ret`).
- `vm_x64.dasc`, `vm_arm64.dasc`, `vm_arm.dasc` (`BC_CALLT`): a C
  function, or a Lua function of a `=` chunk (`PROTO_NOTAIL`, set by
  `fs_finish`: the sandbox's helpers), is not tail-called: the VM goes on
  to the plain call. Other architectures (x86, MIPS, PPC: no Xray
  targets) keep LuaJIT's tail call (same results, the name is lost).
- `lj_debug.c` (`lj_debug_slotname`): the name search steps over `CALLT`.
- `lj_arch.h`: `LUAJIT_DISABLE_JIT`. Xray never ran the JIT (traces skip
  the deadline hook), the recorder does not know the new `CALLT`, and
  `PROTO_NOTAIL` reuses the JIT's `PROTO_NOJIT` bit. `src/msvcbuild.bat`
  drops DynASM's `-D JIT` to match (the Makefile derives it from `lj_arch.h`).

Cost: a tail call takes about 0.5 ns more (16 ns to C, 10 ns to Lua).
Tests: `argument_errors_name_the_call_like_gopher_lua` (crates/app/lua),
`script_values_match_go` (e2e); the crate's tests also pass on aarch64
under qemu.

## 4. Strings become numbers like gopher-lua's

`lj_strscan.c` (`lj_strscan_num`, `lj_strscan_number`): arithmetic on
strings, library number arguments and `lua_tonumber` use gopher-lua's
`parseNumber`: the string trimmed of " \t\n", then Go's
`strconv.ParseInt(s, 0, 64)` (`"010"` is 8, `"0b11"` 3, `"1_000"` 1000),
else `strconv.ParseFloat(s, 64)` (Go's syntax: hex floats need `p`,
`inf`/`nan` words, no out-of-range values). The value of a float comes
from LuaJIT's correctly rounded scanner. Source literals keep LuaJIT's
lexer. Tests: `strings_become_numbers_like_gopher_lua` (crates/app/lua),
and 66 strings compared with the Go sandbox.

## 5. Operators and base iterators like gopher-lua's

- `lj_vmmath.c` (`lj_vm_gopow`, `lj_vm_gomod`), `vm_x64.dasc`,
  `vm_arm64.dasc`, `vm_arm.dasc` (`BC_POW`, `BC_MOD*` via `->vm_mod`),
  `lj_vm_foldarith`: `^` is Go's
  `math.Pow` (with Go's amd64 `Exp` and `Log`; the FMA path when Xray
  sets `luaJIT_xray_set_fma`, as Go does on CPUs with AVX and FMA), `%`
  is gopher-lua `luaModulo` (the exact remainder with the divisor's sign:
  `5 % math.huge` is 5, not NaN). `src/lib.rs` builds with
  `-ffp-contract=off` so C rounds like Go on amd64.
- `lj_tab.c` (`lj_tab_next`): `next` with an unknown key ends the
  traversal (gopher-lua returns nil).
- `lib_base.c` (`ffh_pairs`): `pairs()` and `ipairs()` without an
  argument want a table, like gopher-lua's `CheckTable`.
- `lj_err.c`: a generic `for`'s iterator is `(anonymous)` in an argument
  error.

The library functions themselves (string, table, math, os, and `assert`,
`error`, `select`, `tonumber`, `unpack`) are gopher-lua's, ported in
`crates/app/lua/src/golib`; the sandbox installs them. Tests:
`library_functions_follow_gopher_lua` (crates/app/lua) and
`script_values_match_go` (e2e); generated corpora (patterns, math on 428
values, tables, `os.date`/`os.time` in four time zones) print the same as
the Go sandbox, also on aarch64 under qemu.

## 6. Source reads like gopher-lua's

`lj_lex.c`, `lj_parse.c` (`expr_simple`): gopher-lua's lexer. LuaJIT's
(and this fork's) extensions are syntax errors: hex floats, `LL`/`ULL`/`i`
literals, `0b`, bit and logic operators (`&`, `|`, `~`, `<<`, `>>`, `!`,
`!=`, `&&`, `||`, `?.`, `??`, `->`), non-ASCII identifiers, `\v`/`\f`
whitespace, a UTF-8 BOM or `#!` line. `\x`, `\u` and `\z` are no
escapes (the letter stands for itself, like any unknown escape), `\ddd`
keeps its low byte, a leading 0 before a digit is dropped ("0010" is
octal "010", 8), and a number literal gopher-lua cannot read is NaN
(computed as 0/0: no NaN constant exists). Test:
`source_reads_like_gopher_lua` (crates/app/lua); the e2e
`script_configs_start_or_fail_like_go` checks that such scripts start or
fail like Go's.

## 7. Library functions like gopher-lua's, kept as LuaJIT fast functions

Xray's sandbox replaced LuaJIT's library with ports of gopher-lua's; where
LuaJIT's own function is faster, it now follows gopher-lua instead:

- `lj_lib.c`: gopher-lua's `CheckInt`/`OptInt` (a number only, Go's
  `int()` of it), `OptString` (no number), `RaiseError` (the message at
  the script's position) and the registry limit.
- `lib_string.c`: `string.byte`, `char`, `sub` and `rep` are gopher-lua's
  (`string.byte(s)` returns every byte, `char` keeps each number's low
  byte, `rep` takes no separator). The VMs' `string.byte` fast path only
  takes a string of at most one byte, x64's `string.sub` leaves positions
  past int32 to the C code.
- `lib_string.c`: `string.find`, `match`, `gmatch` and `gsub` are
  gopher-lua's, with its pattern matcher (`pm/pm.go`: a pattern compiles
  to instructions a backtracking machine runs, with its errors, quirks and
  recursion limit). Compiled patterns are kept per thread (32); a pattern
  without special characters is searched as text; the machine skips
  starts outside a pattern's first class and runs a greedy `c*`/`c+` as
  one loop (one frame for all its backtracking points, counted as many).
  `string.gmatch`'s state is a userdata of a new type (`UDTYPE_GOMATCH`,
  `lj_obj.h`) that keeps its subject alive (`lj_gc.c`).
- `lib_base.c`: `assert`, `select`, `tonumber` (Go's `ParseInt` in any
  base and `ParseFloat`: `lj_strscan_goint`, `lj_strscan_gofloat` in
  `lj_strscan.c`), `unpack` and `error` are gopher-lua's.
- `lib_table.c`: `table.insert`, `remove`, `concat` and `sort` (Go's
  `sort.Sort`, pattern-defeating quicksort, so a comparator sees the
  calls Go makes and equal elements end up where Go puts them).
- `lib_math.c`, `lj_vmmath.c`, VMs (`math_extern`, `math_log`): the math
  fast functions call Go's algorithms: `exp` and `log` in C (Go's amd64
  assembly, the FMA path inline), `log10`, the trigonometric and
  hyperbolic functions through functions Xray sets
  (`luaJIT_xray_set_gomath`); `math.log` takes no base, `math.deg`/`rad`
  compute `x * 180 / pi` and `x * pi / 180`, `math.random` is gopher-lua's
  (Go's `Intn`, its panic for an empty range). `math.max`/`min` keep the
  earlier value on a tie or a NaN (x64 swaps the SSE operands, arm64 and
  ARM pick `mi`/`gt`), and reject no arguments.
- VMs (`ins_arithpost` on x64, `ins_arithdn`/`ins_arithfp` on arm64,
  `ins_arithpost_fpu` on ARM): an arithmetic result of -0 is stored as 0,
  as gopher-lua's allocator (`LNumber2I`) does for every `+ - * / % ^` of
  two numbers; `lj_meta.c` (`lj_meta_arith`) does the same for the
  int/double mixes arm64 and ARM hand it. `%` of two int32 integers runs
  an integer remainder in the VMs (x64 `idiv` with the sign fix, arm64
  and ARM `->vm_modi`), exact like Go's `Mod`; `lj_vm_gomod` uses C's `%`
  for integers below 2^53. `lj_vm_gopow` multiplies directly for an
  integer exponent when every product stays normal and finite (then it
  rounds like Go's loop over the mantissa), after Go's own special cases. `math.frexp` is Go's (`lj_vm_gofrexp`: C leaves the
  exponent of an infinity or NaN open, musl keeps garbage there).
- `lib_base.c` (`pcall`): no argument raises gopher-lua's text.
- `lib_os.c`: `luaJIT_xray_time`, C's `time(NULL)` for Xray's `os.time`.
- `lj_buf.c`: `string.lower`/`upper` map a non-ASCII string with Go's
  `strings.ToLower`/`ToUpper` through a function Xray sets
  (`luaJIT_xray_set_mapcase`); ASCII is mapped 8 bytes at a time.

## 8. A C function's result count on x64

`vm_x64.dasc` (`BC_FUNCC`): the result count a C function returns in
`eax` is zero-extended before it indexes the stack. The x86-64 ABI leaves
the upper half of `rax` undefined for an `int`; C compilers happen to
clear it, Rust code (Xray's library functions, mlua's callbacks) may not,
and a call whose results feed a variable count (`f(g())`, `{g()}`) then
read them from a wild offset.

## 9. Errors do not unwind Rust frames

`src/lib.rs` builds every target but Windows with `LUAJIT_NO_UNWIND`, as
LuaJIT itself does on iOS: the VM saves all callee-saved registers and an
error or a yield jumps straight to the catching frame. By default it goes
through the system's DWARF unwinder, which runs the landing pads of the Rust
frames between: with `panic = "abort"` each `extern "C-unwind"` function has
one that aborts the process ("panic in a function that cannot unwind"), so a
script's error raised by mlua, by Xray's library functions or by its
instruction hook killed the server, `pcall` or not. The jump runs no
destructors: those frames hold nothing to drop when they raise, as mlua
already needs for PUC Lua's `longjmp`. Windows keeps SEH (LuaJIT has no other
mode there), which passes such frames. Test:
`crates/app/lua/tests/release_errors.py` on the release binaries.

## 10. Recursion through C functions is a Lua error

`lj_api.c` (`lua_call`), `lj_def.h` (`LJ_MAX_CCALLS`): a callback of
`string.gsub` or `table.sort` runs on the native stack, 8.4 KB a level for
`string.gsub` with glibc, so a script recursing through one overflowed a 2 MiB
thread long before the Lua stack and killed the process. The 101st nested C
frame raises `stack overflow`, which `pcall` catches; gopher-lua's 256-call
limit stops the same recursion at about 127 levels. The depth is counted on
the C frame chain, so an error needs no bookkeeping. Test:
`recursion_through_c_functions_is_a_stack_overflow_error` (crates/app/lua).

## MSVC

`lj_strscan.c` (`lj_strscan_gofloat`): `HUGE_VAL` for infinity, as MSVC
rejects the constant `1.0/0.0` (C2124).
