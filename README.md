# Everforest for Discord

<p align="center">
	<img src="https://raw.githubusercontent.com/sainnhe/everforest/master/assets/everforest.png" width="400" alt="Logo"/><br/>
	🌲 A peaceful and forest-like theme for <a href="https://discord.com/">Discord</a>
</p>

## Usage

### BetterDiscord / Vencord

1. Open your Discord client.
2. Go to **Settings** > **Themes** (BetterDiscord) or **Themes** (Vencord).
3. Click **Open Themes Folder**.
4. Create a new file named `everforest.theme.css`.
5. Paste the following into the file:

```css
@import url("https://ducnm.github.io/everforest-discord/dist/everforest-dark-medium.theme.css");
```

### Supported Flavours

- `everforest-dark-hard`
- `everforest-dark-medium`
- `everforest-dark-soft`
- `everforest-light-hard`
- `everforest-light-medium`
- `everforest-light-soft`

## Development

1. Install dependencies:
```bash
pnpm install
```

2. Build the theme:
```bash
pnpm run build
```

3. Generate all accent variations:
```bash
pnpm run release
```

## Credits

- [sainnhe](https://github.com/sainnhe) for the Everforest color palette.
- [Catppuccin Org](https://github.com/catppuccin) for the original Discord theme structure.

## License

MIT
