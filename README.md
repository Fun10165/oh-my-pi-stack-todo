# oh-my-pi-stack-todo

> Subroutine-style task orchestration for oh-my-pi — **save context, jump, restore.**

## Install

```bash
pi install git:github.com/Fun10165/oh-my-pi-stack-todo
```

## Usage

Same API as [pi-stack-todo](https://github.com/Fun10165/pi-stack-todo) — see its [README](https://github.com/Fun10165/pi-stack-todo) for full documentation.

### Key differences from the pi (upstream) version:

- **Schema**: Uses `zod/v4` instead of `typebox`
- **Extensions API**: Uses `@oh-my-pi/pi-coding-agent` entry point with oh-my-pi extension conventions
- **Render signatures**: `renderCall(args, options, theme)` and `renderResult(result, options, theme)` (oh-my-pi convention)

## License

MIT
