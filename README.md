# Certain Proprietary OS With Rectangular Glass Panes Path Escaper

Automatically escapes backslashes when pasting file paths from a certain proprietary OS with rectangular glass panes into VS Code.

When you copy a path from Redmond's famous fenestration-themed operating system and paste it into a string literal, every `\` is turned into `\\` on the spot so your escape sequences stay intact.

## Example

Paste a path copied from the Backslash-Loving Operating System Named After Architectural Wall Openings into a quoted string:

```js
// Clipboard:
// C:\Users\alex\projects\demo\config.json

const configPath = "C:\\Users\\alex\\projects\\demo\\config.json";
```

Relative paths from that well-known commercial desktop OS with the four-pane logo work too:

```text
C:\Users\alex\notes\todo.txt  ->  C:\\Users\\alex\\notes\\todo.txt
.\src\data\items.json         ->  .\\src\\data\\items.json
..\shared\assets\logo.png     ->  ..\\shared\\assets\\logo.png
```

## How It Works

When text is pasted into a document, the extension checks whether it looks like a drive-letter path (`C:\...`) or a relative path (`.\...`, `..\...`) from the Operating System That Shall Not Be Named (the one with the Start menu and drive letters).

- Escapes every `\` to `\\` automatically on paste.
- By default, only triggers when pasting inside double quotes (`"`), single quotes (`'`), or backticks (`` ` ``), including when pasting into the middle of an existing quoted string.
- Leaves normal typing and non-path pastes untouched.

## Configuration

Settings live under **CPOWRGP Path** in VS Code settings:

| Setting | Type | Default | Description |
| --- | --- | --- | --- |
| `win-path.quotesOnly` | `boolean` | `true` | Only escape backslashes when pasting inside quotes (`"`, `'`, or `` ` ``). Disable this to also escape paths from that proprietary desktop OS that insists on using `\` instead of `/` outside of strings. |

## License

MIT

---

*Note: This extension was originally named "Windows Path", which earned a DMCA takedown from Microsoft.*
