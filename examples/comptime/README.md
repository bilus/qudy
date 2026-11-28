# Opportunistic comptime for Go

Write the code that solves your problem. `go-comptime` builds the code
generator for you.

> **Status: experimental.** The [specification](spec/README.md) and an
> analyzer exist. The driver, `go-comptime`, does not exist yet, so each
> example here shows what it must produce.

## The choice it removes

A Go library can often do its work in two ways: at run time, or ahead of time
in generated code. Templating in a web server is a familiar case.

- **Interpret.** The server parses each template, then walks the result on
  every request. `html/template` works this way. You write one program, and
  the server pays for the walk each time it renders a page.
- **Generate.** A code generator turns each template into a Go function.
  [templ](https://github.com/a-h/templ) works this way. The server does less
  on each request, but you have to write the generator and keep it in
  agreement with what the templates mean.

With `go-comptime` you write only the interpreter, and you tag what is known
at build time:

```go
//qudy:comptime
var userList = tmpl.Parse(userListSrc)

// UserList writes the list of users.
func UserList(w io.Writer, title string, users []User, showEmail bool) error {
	return tmpl.Render(w, userList, title, users, showEmail)
}
```

`go-comptime` then writes the generator and runs it, so the optimization
costs you one directive.

## One source, two builds

| Command | What you get |
| --- | --- |
| `go build` | The run-time version. The server parses the template at startup and interprets it on each request. |
| `go-comptime build` | The comptime version. The build parses the template, and a mistake in the template stops the build. |

`//qudy:comptime` is a comment, so the `go` command ignores it and your source
stays ordinary Go. That is what "opportunistic" means: the tool is optional,
and a program that builds both ways behaves the same both ways. The two builds
differ only in when the work happens.

## What you end up with

You wrote the run-time version. `go-comptime` adds the rest under `.comptime`
and changes none of your files:

    users.go                 your source, the run-time version
    .comptime/
        users_qudy.go        the qudy template: it shows which code runs at build time
        users_gen.go         the generator: a Go program that qudy compiles from the template
        users.go             the comptime file: your source with the results in place

So you have the code generator that you did not write. You can read it, run it
with the `go` command, and compare its output with the comptime file.
[qudy](../../README.md) is the template language of this repository.

## How far the templ example goes

[spec/challenges/templ.md](spec/challenges/templ.md) works the example through
in two steps. Only the first is specified today.

**Step 1: parse at build time.** `go-comptime` evaluates
`tmpl.Parse(userListSrc)` and writes its value into the comptime file as a
literal. In the write-up, `Parse` costs 6.6 µs and 44 allocations at startup.
That cost moves to the build, and rendering stays as it was.

**Step 2: compile the interpreter away.** To *specialize* a function is to
write a copy of it for arguments that are already known. `Render` receives a
template that is known at build time. Specialized on that template, `Render`
has no dispatch left: it is the function a code generator would have written.

| Rendering two users | Time | Allocations |
| --- | --- | --- |
| the interpreter | 2.55 µs | 16 |
| `Render` specialized on the template | 0.30 µs | 2 |
| templ v0.3.1118, for comparison | 1.2 µs | 16 |

The specialized function behind these numbers was written by hand, as the
output that `go-comptime` must produce. No requirement covers specialization
yet.

The idea is old. *Partial evaluation* is the study of programs that specialize
other programs. In 1971 Yoshihiko Futamura observed that an interpreter
specialized on one program is that program, compiled.

## Why a Go developer might want it

- **One program to maintain.** The interpreter says what a template means. The
  generator cannot drift away from it, because `go-comptime` derives the
  generator from it.
- **No new language.** Build-time code is the Go you already wrote, and the
  `go` command compiles and runs it. Remove `.comptime`, and the program still
  builds.
- **Nothing is hidden.** The generator and its output are Go files that you
  can read and review.
- **Your tools keep working.** `go-comptime` wraps `go build`, `install`,
  `run`, `test` and `vet`. Compile errors, `go vet` and tracebacks give
  positions in your source file.
- **It says when it cannot help.** When the analyzer cannot derive that tagged
  code is comptime, `go-comptime` warns and gives the position of the
  construct that stands in the way. With `-strict`, the warning is an error.

## More cases

[spec/challenges](spec/challenges/README.md) works through others: reading
database rows into structs, checking struct fields against `validate` tags, a
base64 encoding from a literal alphabet, and a variadic `...any` function.
They are design studies, and none is a requirement.

## Limits of the first version

- `go-comptime` evaluates only the initialization expressions of tagged
  package-level variables.
- The value must be self-contained: a boolean, a number, a string, or an array
  or struct of those. A pointer, slice or map cannot leave build time.
- [spec/limitations.md](spec/limitations.md) lists the cases that the
  requirements do not reach.

## The analyzer

The analyzer is the part that exists today. It is experimental and
conservative. It lists the exported symbols of Go packages that a build-time
program can evaluate ahead of time.

    go run ./examples/comptime/cmd/comptime strings      # the comptime symbols
    go run ./examples/comptime/cmd/comptime -stats std   # counts and reasons
    go run ./examples/comptime/cmd/comptime -json ./...  # every symbol, with its reason

A symbol is listed only when the analyzer infers that it is comptime. A
construct that no comptime rule names leaves the symbol run-time, and the
output says which construct and where. A verdict can carry a condition, such
as `int-size`: it holds when host and target agree on the size of `int`.

## Layout

- `comptime.go`, `analyzer.go`: loading, the order of packages, recursion, and
  the verdict each package hands to its importers (a `go/analysis` fact).
- `rules.go`: the interface between that plumbing and the rules.
- `first.go`, `first_body.go`: `FirstRules`, the provisional first rule set.
- `verdict.go`, `output.go`: verdicts, reasons, conditions, text and JSON.
- `gen/`: a generator of test programs with labelled functions; see its README.
- `spec/`: the requirements, the comptime rules and the vocabulary; see its
  README. It also holds a proposal and the challenges, which are not approved.

## Tests

    go test -short ./examples/comptime/...   # small test packages, one per reason
    go test ./examples/comptime/...          # also the standard library and generated programs

`TestGeneratedPrograms` checks the analyzer against the generator: no function
with a planted impurity may be listed, and the log says how many of the
functions that are comptime by construction are.

`TestCorePrograms` does the same with core programs, which use only constructs
that the first rules cover, and requires that every comptime function is listed.

`TestDisabledRules` shows that these tests can fail. It disables one rule at a
time and requires that a function with a planted impurity is then listed.
