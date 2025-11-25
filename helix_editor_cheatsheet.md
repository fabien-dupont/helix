# Helix Editor Cheatsheet

## Table of Contents

- [Modes](#modes)
- [Basic Movements](#basic-movements)
- [Selection & Editing](#selection--editing)
- [Search & Replace](#search--replace)
- [Text Objects](#text-objects)
- [Multiple Selections](#multiple-selections)
- [Surround](#surround)
- [Files & Buffers](#files--buffers)
- [Window Management](#window-management)
- [Language Server (LSP)](#language-server-lsp)
- [Space Mode](#space-mode)
- [Goto Mode](#goto-mode)
- [View Mode](#view-mode)
- [Registers](#registers)
- [Commands](#commands)
- [Configuration](#configuration)

## Modes

| Mode | Key | Description |
| --- | --- | --- |
| Normal | `Esc` | Default mode for navigation |
| Insert | `i` | Text input mode |
| Select | `v` | Multiple selection mode |
| Command | `:` | Execute commands |

## Basic Movements

### Character Movements

```markdown
h, Left      ← Move left
j, Down      ↓ Move down  
k, Up        ↑ Move up
l, Right     → Move right
```

### Word Movements

```markdown
w            Next word start
b            Previous word start
e            Next word end
W            Next WORD start (include punctuation)
B            Previous WORD start
E            Next WORD end
```

### Line Movements

```markdown
0, Home      Start of line
$, End       End of line
^            First non-whitespace character
gg           Beginning of file
G            End of file
:n           Go to line n
```

### Page Movements

```markdown
Ctrl-f, PageDown    Page down
Ctrl-b, PageUp      Page up
Ctrl-d              Half page down
Ctrl-u              Half page up
```

## Selection & Editing

### Basic Operations

```markdown
v            Enter select mode
y            Yank (copy)
p            Paste after
P            Paste before
d            Delete selection
c            Change (delete + insert mode)
```

### Line Operations

```markdown
x            Select current line, extend to next line
X            Select entire line
dd           Delete current line (x then d)
cc           Change current line (x then c)
yy           Yank current line (x then y)
J            Join lines
```

### Text Transformation

```markdown
~            Switch case
`            To lowercase
Alt-`        To uppercase
>            Indent
<            Unindent
=            Format selection (LSP)
```

### Undo/Redo

```markdown
u            Undo
U            Redo
Alt-u        Earlier in history
Alt-U        Later in history
```

## Search & Replace

### Search

```markdown
/            Search forward
?            Search backward
n            Next match
N            Previous match
*            Search word under cursor (word boundaries)
Alt-*        Search word under cursor
```

### Replace

```markdown
r            Replace character
R            Replace with yanked text
```

## Text Objects

### Basic Text Objects

```markdown
miw          Select inside word
maw          Select around word
mip          Select inside paragraph
map          Select around paragraph
```

### Surround Text Objects

```markdown
mi(, mi)     Inside parentheses
mi[, mi]     Inside brackets
mi{, mi}     Inside braces
mi", mi'     Inside quotes
mim          Inside closest surround
```

### Code Text Objects (requires tree-sitter)

```markdown
mif          Inside function
maf          Around function
mic          Inside class
mac          Around class
mit          Inside type
mat          Around type
mia          Inside argument
maa          Around argument
```

## Multiple Selections

### Creating Selections

```markdown
s            Select all regex matches
S            Split selection on regex
C            Add cursor below
Alt-C        Add cursor above
```

### Managing Selections

```markdown
Alt-;        Flip selection direction
;            Collapse to cursor
,            Keep primary selection
Alt-,        Remove primary selection
(            Rotate selection backward
)            Rotate selection forward
```

## Surround

### Surround Operations

```markdown
ms<char>     Add surround characters
mr<from><to> Replace surround characters
md<char>     Delete surround characters
```

### Examples

```markdown
ms"          Wrap selection with quotes
mr"'         Replace quotes with single quotes
md"          Remove quotes around selection
```

## Files & Buffers

### File Operations

```markdown
:o, :open    Open file
:w, :write   Save file
:wq          Save and quit
:q, :quit    Quit
:q!          Force quit
```

### Buffer Operations

```markdown
:bn, :bnext     Next buffer
:bp, :bprev     Previous buffer
:bd, :bdelete   Close buffer
```

### Space Mode File Operations

```markdown
Space-f      File picker (workspace)
Space-F      File picker (current directory)
Space-b      Buffer picker
Space-g      Changed file picker
```

## Window Management

### Window Commands

```markdown
Ctrl-w v     Vertical split
Ctrl-w s     Horizontal split
Ctrl-w h     Focus left window
Ctrl-w j     Focus down window
Ctrl-w k     Focus up window
Ctrl-w l     Focus right window
Ctrl-w w     Cycle through windows
Ctrl-w q     Close window
```

### Navigation

```markdown
Ctrl-w Ctrl-h    Focus left
Ctrl-w Ctrl-j    Focus down  
Ctrl-w Ctrl-k    Focus up
Ctrl-w Ctrl-l    Focus right
```

## Language Server (LSP)

### Navigation

```markdown
gd           Go to definition
gD           Go to declaration
gy           Go to type definition
gr           Go to references
gi           Go to implementation
```

### Code Actions

```markdown
Space-a      Code actions
Space-r      Rename symbol
Space-h      Find references
Space-k      Hover documentation
```

### Diagnostics

```markdown
Space-d      Document diagnostics
Space-D      Workspace diagnostics
]d           Next diagnostic
[d           Previous diagnostic
```

## Space Mode

### Navigation & Search

```markdown
Space-f      File picker
Space-b      Buffer picker  
Space-j      Jumplist picker
Space-/      Global search
Space-?      Command palette
```

### LSP Features

```markdown
Space-s      Document symbols
Space-S      Workspace symbols
Space-d      Diagnostics
Space-D      Workspace diagnostics
Space-a      Code actions
Space-r      Rename
Space-k      Hover
Space-h      References
```

### Utilities

```markdown
Space-'      Last picker
Space-c      Toggle comments
Space-C      Toggle block comments
Space-y      Yank to clipboard
Space-p      Paste from clipboard
Space-P      Paste before from clipboard
```

## Goto Mode (g)

### Navigation

```markdown
gg          Beginning of file
ge          End of file
gd          Go to definition
gD          Go to declaration
gy          Go to type definition
gr          Go to references
gi          Go to implementation
```

### Line Operations

```markdown
gh          Start of line
gl          End of line
gs          First non-whitespace
```

### Window Navigation

```markdown
gt          Top of window
gc          Center of window
gb          Bottom of window
```

## View Mode (z)

### Scrolling

```markdown
zj, zDown   Scroll down
zk, zUp     Scroll up
zt          Align top
zc          Align center
zb          Align bottom
```

### Page Navigation

```markdown
Ctrl-f      Page down
Ctrl-b      Page up
Ctrl-d      Half page down
Ctrl-u      Half page up
```

## Registers

### Register Usage

```markdown
"ay         Yank to register a
"ap         Paste from register a
"hc         Change and store in register h
```

### Special Registers

```markdown
"           Last yanked text
/           Last search
:           Last command
+           System clipboard
*           Primary clipboard
```

## Commands

### File Operations

```markdown
:w!           Force write
:q!            Force quit
:buffer-next      Next buffer
:buffer-close     Close buffer
```

### Configuration

```markdown
:theme <name>     Change theme
:set line-number relative
:set indent-width 4
:config-open      Open config
:config-reload    Reload config
```

### Utilities

```markdown
:check-health     System health check
:tree-sitter-subtree  View syntax tree
:version          Show version
```

## Configuration

### Key Config File Locations

```markdown
Linux/Mac:   ~/.config/helix/config.toml
Windows:     %AppData%\helix\config.toml
```

### Example config.toml

```toml
theme = "catppuccin_mocha"

[editor]
line-number = "relative"
mouse = false
auto-format = true
auto-completion = true

[editor.statusline]
left = ["mode", "spinner", "file-name"]
center = []
right = ["diagnostics", "selections", "position", "file-type"]

[keys.normal]
C-s = ":write"
```

### Language Servers (languages.toml)

```toml
[language-server.rust-analyzer]
command = "rust-analyzer"

[[language]]
name = "rust"
auto-format = true
language-servers = ["rust-analyzer"]
```

## Tips & Tricks

### Quick Navigation

```markdown
%           Jump to matching bracket
*           Search word under cursor
gf          Go to file under cursor
```

### Efficient Editing

```markdown
.           Repeat last insertion
Ctrl-a      Increment number
Ctrl-x      Decrement number
```

### Selection Power

```markdown
vip         Select inside paragraph
viw         Select inside word
ci"         Change inside quotes
di[         Delete inside brackets
```

### Debugging

```markdown
:check-health      Verify system setup
:log-open          Open log file
:tree-sitter-scopes View syntax scopes
```

This cheatsheet covers the most essential Helix commands and workflows. Use `:tutor` for an interactive tutorial or `:help` for complete documentation.