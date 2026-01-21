# Brain Rot Bash 🧠💀

A Bash transpiler that uses Gen-Z/meme slang keywords. Educational tool for learning shell scripting through humor.

## Installation

```bash
# Clone or download, then add to PATH
chmod +x brb
sudo ln -s $(pwd)/brb /usr/local/bin/brb

# Or just run directly
./brb script.brb
```

## Usage

```bash
# Run a brainrot script
brb script.brb

# See the translated Bash
brb --translate script.brb

# Pipe brainrot code
echo 'yapping "hello world"' | brb

# Show help with full keyword reference
brb --help
```

## Keyword Reference

| Brainrot | Bash | Category | Meaning |
|----------|------|----------|---------|
| `yapping` | `echo` | I/O | Talking/outputting |
| `rizz` | `read` | I/O | Charm/getting input |
| `edgy` | `if` | Control | Conditional, edgy choice |
| `amogus` | `else` | Control | The alternative (sus) |
| `ohio` | `case` | Control | Only in Ohio... |
| `flex` | `for` | Loops | Showing off iterations |
| `goon` | `while` | Loops | Keep going... |
| `skibidi` | `function` | Functions | Skibidi toilet = function |
| `bussin` | `return` | Flow | This slaps, return it |
| `bruh` | `break` | Flow | Bruh moment, stop |
| `grind` | `continue` | Flow | Keep grinding |
| `nocap` | `true` | Boolean | No lie, it's true |
| `cap` | `false` | Boolean | That's cap (false) |
| `slay` | `&&` | Operators | Slay both conditions |
| `flop` | `\|\|` | Operators | If first flops, try second |
| `vibe` | `\|` | Operators | Pass the vibe (pipe) |
| `yeet` | `>` | Redirect | Yeet output to file |
| `slurp` | `<` | Redirect | Slurp input from file |
| `sus` | `test` | Test | That's sus, test it |

## Examples

### Hello World
```bash
yapping "Hello, World!"
```

### User Input
```bash
yapping "What's your name?"
rizz name
yapping "Hey $name, you're slaying!"
```

### Conditionals
```bash
edgy [ "$mood" = "good" ]; then
    yapping "Let's gooo!"
amogus
    yapping "That's lowkey cap..."
fi
```

### Loops
```bash
flex i in 1 2 3; do
    yapping "Number: $i"
done

goon nocap; do
    yapping "infinite grind"
    bruh
done
```

### Functions
```bash
skibidi greet() {
    yapping "Hello, $1!"
    bussin 0
}

greet "bestie"
```

### Pipes and Redirects
```bash
# Pipe the vibe
yapping "hello" vibe tr '[:lower:]' '[:upper:]'

# Yeet to file
yapping "saved" yeet output.txt

# Slurp from file
rizz line slurp input.txt
```

### Chained Commands
```bash
# Both must slay
mkdir newdir slay cd newdir

# If first flops, try second
rm file.txt flop yapping "file didn't exist, no cap"
```

## Known Limitations

**Keywords in strings transform too.** This is intentional as a teaching moment:

```bash
yapping "I'm just yapping here"
# Becomes: echo "I'm just echo here"
```

This demonstrates why real programming language parsers need proper lexers to distinguish between code and string literals. Consider it a feature, not a bug!

## Why?

1. **Learning tool**: Makes bash syntax memorable through humor
2. **Teaching moment**: The string transformation "bug" teaches lexer concepts
3. **Fun**: Sometimes coding should just be fun

## Contributing

Feel free to suggest new keywords! The best ones:
- Have a clear meme/slang meaning
- Map naturally to bash concepts
- Are fun to say

## License

MIT - Do whatever, no cap.
