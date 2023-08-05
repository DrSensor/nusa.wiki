# Troubleshooting

## Missing error squiggles
All required manifest will be generated if you use nix flake devshell, otherwise generate it on your own via
```sh
knit rust-project.json
```
However, this only enable the auto-completion but not the compile check in rust-analyzer.
To enable it you need to do 2 things:

1. Generate missing *Cargo.toml* (see *workspace.members* of *Cargo.toml* in the project root)
   ```sh
   knit core/wasm/Cargo.toml
   ```

2. Override check command in rust-analyzer from your editor
   + VSCode or similar (in `.vscode/settings.json`)
     ```jsonc
     "rust-analyzer.check.overrideCommand": ["cargo", "clippy", "--examples", "--bins", "--message-format=json"],
     ```
   + Helix (in `~/.config/helix/languages.toml`)
     ```toml
     config = { check = { overrideCommand = ["cargo", "clippy", "--examples", "--bins", "--message-format=json"] } }
     language-server = { command = "rust-analyzer" }
     ```
