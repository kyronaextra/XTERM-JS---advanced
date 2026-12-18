# XTERM-JS---advanced
let my minty view the web❤️‍🔥
stack
Frontend: @xterm/xterm plus the fit addon. It handles ANSI, color, cursor, mouse, selection, and resize. Do not hand-roll an escape-sequence parser.
Transport: WebSocket with binary frames. Resize, exit, and title changes go on a small JSON side-channel or a type-prefixed frame — don't multiplex them as text into the PTY stream.
Backend: node-pty (Node), creack/pty (Go), or Python's pty/ptyprocess, spawning a shell inside a per-session container.
Don't want to build it: ttyd, gotty, Wetty, or code-server already do this. Fork one and wire your agent in rather than starting from zero.

Where agents differ from humans
giving my agent aexec tool that returns stdout, stderr, and exit code..not a keystroke stream. Raw PTY output is full of ANSI garbage and partial lines; models reason far better over clean, pure terminated output. Reserve the PTY path for things that genuinely need a TTY: REPLs, password prompts, curses UIs, long-lived interactive processes.
Detect completion with a sentinel (cmd; echo "__DONE__$?") or real shell integration marks (OSC 133), never by scraping for a prompt string.
Run the session under tmux so reconnects, disconnects, and agent-to-human handoffs survive.
For takeover: one shared PTY, both sides write, and the UI attributes each keystroke to a source. Gate writes and destructive commands behind approval.

Security:

because a browser terminal is RCE on your box
Token auth on a header or short-lived cookie, strict Origin checks, TLS only. One container per session, non-root user, cgroup caps on memory/CPU/PID count, read-only root with a scratch volume, and an egress allowlist. Never mount the Docker socket. Add timeouts and output caps so a stray yes doesn't eat the tab.
Gotchas that actually bite: SIGWINCH on resize (send rows/cols, call pty.resize), split UTF-8 across frames, xterm scrollback memory, reconnect backoff, and TTY detection flipping programs into interactive mode and hanging forever.
Here's a working mock of the frontend with a fake shell so you can see the shape and UX: