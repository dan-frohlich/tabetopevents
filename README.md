# tabetopevents

A terminal client for browsing convention schedules on
[tabletop.events](https://tabletop.events).

(The repo name is a typo for "tabletop events".)

## `cmd/buddy`

An interactive TUI (built with [`huh`](https://github.com/charmbracelet/huh) /
[`lipgloss`](https://github.com/charmbracelet/lipgloss)) that walks you through:

1. Authenticating with a tabletop.events API key + username/password
   (cached locally so you only enter it once).
2. Picking an active convention.
3. Listing events, with a per-event-type summary.
4. Filtering events by type, title, id, description, hosting group, or
   liked/not-liked.
5. Marking events **liked** / **un-liked**; likes persist to a local cache DB
   per convention.
6. Optionally opening all liked events in your browser.

```bash
go run ./cmd/buddy            # add -v / --verbose for debug logging
```

## Internal packages

| Package                    | Purpose                                                |
|----------------------------|------------------------------------------------------|
| `internal/gateway/tte`     | tabletop.events REST client, session, and response cache |
| `internal/tui`             | shared lipgloss styles / theme                        |
| `internal/logging`         | leveled logger                                        |
