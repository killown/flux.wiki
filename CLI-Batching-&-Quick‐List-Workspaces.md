
## CLI Arguments

### Quick‑List & Standard Input

| Argument | Description |
|----------|-------------|
| `--quick-list PATH...` | Opens Flux with the Quick List pre‑populated with the specified directory paths. |
| `--quick-list-stdin` | Reads newline‑delimited folder paths from stdin. Empty lines and lines beginning with `#` are ignored. |

### Batch Icon Management

| Argument | Description |
|----------|-------------|
| `--set-icon TARGET IMAGE` | Applies a custom icon image to a file or directory without interactive UI. |
| `--set-icons-stdin` | Reads `<TARGET> <IMAGE>` pairs from stdin and applies custom icons in bulk. Tab‑separated input is supported. |
| `--reset-icon TARGET` | Removes the custom icon override from a file or directory. |
| `--reset-icons-stdin` | Reads target paths from stdin and resets their custom icons to the default. |

## Examples

### Dynamic Project Auditing

```bash
find ~ -maxdepth 1 -type d | flux-fm --quick-list-stdin
```

### Persistent Workspace Launchers

Desktop entry:

```ini
[Desktop Entry]
Type=Application
Name=Flux: Active Code Reviews
Exec=flux-fm --quick-list /home/user/Projects/core /home/user/Projects/api
Icon=applications-development
Categories=Utility;FileTools;
```

### Automated Asset Branding

```bash
cat project-icons.tsv | flux-fm --set-icons-stdin
```

### Project Scaffolding

```bash
mkdir -p ~/Projects/new-service
flux-fm --set-icon ~/Projects/new-service ~/.local/share/icons/rust-badge.png
```

### Bulk Icon Resets

```bash
cat archived-projects.txt | flux-fm --reset-icons-stdin
```