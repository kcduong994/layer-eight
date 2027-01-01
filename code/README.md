# Example Code

Example code accompanying the chapters, licensed under the [MIT License](../LICENSES/MIT.txt).

## Layout

```
code/
├── node/     Node.js examples (web security, authentication)
├── python/   scripts for hashing, log reading, analysis
├── csharp/   Windows / .NET examples
└── cpp/      low-level examples (memory, processes)
```

Each example lives in its own folder named after its chapter, for example `node/ch08-parameterized-queries/`, with a short `README.md` that explains:

1. What the example demonstrates;
2. How to run it;
3. How the *unsafe* version differs from the *safe* one.

## Rules

- Only **defensive** code, or code that demonstrates a flaw in an application **you build yourself**, running on `localhost`.
- No malware samples and no tools for attacking other people's systems.
- No real passwords, tokens or `.env` files. Use `.env.example` with fake values.
