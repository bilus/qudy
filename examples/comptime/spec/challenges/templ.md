# Rendering templ templates with one interpreter

## Challenge

[templ](https://github.com/a-h/templ) compiles `.templ` files into Go code.
A program would rather ship one implementation that works both ways: as an
interpreter that parses and renders a template at run time, and as a compiler
whose output is plain Go, with no parsing or reflection left in the binary.
Writing both, and keeping them in agreement, doubles the work.

The challenge uses a small subset of templ:

- one `templ Name(p1 T1, …) { … }` declaration;
- elements with constant attributes, such as `<ul class="users">…</ul>`, and
  text;
- `{ path }`, where a path is a parameter or loop variable followed by field
  names: a string is HTML-escaped, an int is written as a number;
- `if path { … } else { … }` on a bool, and `for _, x := range path { … }` on a
  slice. As in templ, each starts a line.

```templ
templ UserList(title string, users []User, showEmail bool) {
	<h1>{ title }</h1>
	<ul class="users">
		for _, u := range users {
			<li>
				<b>{ u.Name }</b>, { u.Age }
				if showEmail {
					<span class="email">{ u.Email }</span>
				} else {
					<i>hidden</i>
				}
			</li>
		}
	</ul>
}
```

The interpreter is a package `tmpl` with two functions:

```go
// Parse parses a template. It panics on a template outside the subset, or on
// a path that starts with an undefined name.
//
//qudy:comptime
func Parse(src string) Template

// Render writes the template with its parameters bound to args, in order.
func Render(w io.Writer, t Template, args ...any) error
```

A caller parses once and renders on each request:

```go
//qudy:comptime
var userList = tmpl.Parse(userListSrc)

// UserList writes the list of users.
func UserList(w io.Writer, title string, users []User, showEmail bool) error {
	return tmpl.Render(w, userList, title, users, showEmail)
}
```

The goals:
- Without `go-comptime`, the program parses at startup and interprets.
- With `go-comptime`, a mistake in a template is a build error, and the
  rendering is plain Go.
- Errors point at the template's own line and column.

## Solution

> **Opportunistic. The first part is within the first version; the second
> part needs specialization, which R1 to R18 do not cover. Reading the
> template from a file needs a new rule.**

### Part 1: parsing at build time (first version)

R14 tags `Parse`, R2 tags `userList`, and R6 replaces the call with its value:

```go
var userList = /*line ../users.go:33:16*/tmpl.Template{Name: "UserList", Params: "title users showEmail", Code: "T4:<h1>E5:titleT23:</h1><ul class=\"users\">F7:u usersT7:<li><b>E6:u.NameT6:</b>, E5:u.AgeT1: I9:showEmailT20:<span class=\"email\">E7:u.EmailT7:</span>L0:T13:<i>hidden</i>N0:T5:</li>N0:T5:</ul>"}/*line ../users.go:33:39*/
```

Two choices in `tmpl` make this possible:
- `Template` holds only strings. The parsed ops are a string, not a tree: a
  tree of slices holds references, and by R3 it cannot leave build time.
- Its fields are exported, because the literal is written in the caller's
  package. A type with unexported fields from another package cannot be
  written as a literal there, so R6 could not replace the call.

A template mistake, such as `range usrs`, panics during evaluation, which R1
makes a build error. Rendering is unchanged.

### Part 2: the interpreter specialized on the template (beyond the first version)

`Render(w, userList, title, users, showEmail)` has its template known at build
time and the types of its other arguments known from the call. Specializing
`Render` on them turns the interpreter into a compiler: the dispatch over the
ops folds away, the loop over `users` stays, and each path becomes a field
access. The call is rewritten in the caller's package, as in
[rowscan-opportunistic.md](rowscan-opportunistic.md):

```go
// renderUserList is tmpl.Render specialized for userList.
func renderUserList(w io.Writer, title string, users []User, showEmail bool) error {
	…
	write("<h1>")
	write(html.EscapeString(/*line ../users.go:17:8*/title))
	write("</h1><ul class=\"users\">")
	for _, u := range /*line ../users.go:19:21*/users {
		write("<li><b>")
		write(html.EscapeString(/*line ../users.go:21:10*/u.Name))
		write("</b>, ")
		write(strconv.Itoa(/*line ../users.go:21:26*/u.Age))
		write(" ")
		if /*line ../users.go:22:8*/showEmail {
			write("<span class=\"email\">")
			write(html.EscapeString(/*line ../users.go:23:28*/u.Email))
			write("</span>")
		} else {
			write("<i>hidden</i>")
		}
		write("</li>")
	}
	write("</ul>")
	return err
}
```

`Parse` cannot check field names, because to it the parameter types are only
text. The specialized code is checked by Go's type checker, and the line
directives point each path at its place in the template.

### Part 3: the template in a `.templ` file (needs a new rule)

```go
//go:embed users.templ
var userListSrc string

//qudy:comptime
var userList = tmpl.Parse(userListSrc)
```

- A tagged function that calls `os.ReadFile` would not do: at run time it
  reads relative to the working directory, not the package, so the program
  without `go-comptime` would read another file or none.
- With `//go:embed`, both builds see the same text. The proposed rule: a
  `string` or `[]byte` variable with `//go:embed` of one file is comptime. Go
  already confines the file to the package directory and below.
- R12 and R13 would have to name the embedded file as an input of the comptime
  file, so that a changed `.templ` file gets a new comptime file.
- Line directives may name the `.templ` file, so errors report its lines.
- A tagged function that reads files outside the package, such as a schema at
  the root of the repository, could be allowed in strict comptime, which has
  no run-time version to keep in agreement.

## Why there is no strict version

A strict version would drop the interpreter from the binary, which is what
templ does today. The opportunistic version already yields the same compiled
code with the tool, and keeps the interpreter for templates loaded at run time.

## Evidence

These checks ran on Go 1.27. No tool produced the comptime files; each was
written by hand, the literal of part 1 by running `Parse`.

- `go vet` and `go test` pass without an overlay, with the overlay of part 1,
  and with the overlay of part 2.
- The test expects the output of templ v0.3.1118 for the same template, on two
  users, among them `"Bo <admin>"`, with `showEmail` true and false, and on no
  users. That includes templ's rule that a newline after text or an expression
  becomes one space.
- Rendering two users into a `bytes.Buffer`:

  | Build | Time | Allocations |
  | --- | --- | --- |
  | interpreter, without the tool or with part 1 | 2.55 µs | 16 |
  | specialized, part 2 | 0.30 µs | 2 |
  | templ v0.3.1118, for comparison | 1.2 µs | 16 |

  `Parse` costs 6.6 µs and 44 allocations once, at startup; part 1 moves that
  to build time.
- `range usrs` in the template panics at startup with
  `templ: line 4: undefined: usrs`.
- `u.Nmae` planted in the specialized code reports
  `./users.go:21:12: u.Nmae undefined (type User has no field or method Nmae)`,
  the column of `Nmae` in the template text.
- With the template moved to `users.templ` and embedded, the test passes, and
  `/*line ../users.templ:6:10*/u.Nmae` makes both `go build` and `go vet` report
  `./users.templ:6:12`.

## Open points

- Specializing an interpreter is harder than the other cases. The ops and the
  position in them are known at build time, but
  `scope map[string]reflect.Value` mixes names known at build time with values
  known only at run time, and C6 excludes maps. The interpreter may have to be
  written so that a specializer can separate the two. The specialized copy
  above was written by hand.
- `Parse` errors give the template's line, not the line in `users.go`. With the
  template in a `.templ` file, that line is the right one.
- The whitespace rules match templ on this template only.
