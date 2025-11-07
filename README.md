# VSCode Dark High Contrast Theme for IntelliJ IDEA

A high-contrast dark theme plugin for IntelliJ IDEA and all IntelliJ Platform-based IDEs that replicates Visual Studio Code's Dark High Contrast color theme.

## Features

- **Maximum Contrast**: Strong distinction between text and backgrounds using pure black and bright colors
- **Enhanced Readability**: Perfect for users with low vision or visual impairments
- **Comprehensive Coverage**: Complete theme coverage for all IntelliJ IDEA UI components
- **Syntax Highlighting**: Vivid colors for code syntax across all supported languages
- **VSCode Compatible**: Closely matches VSCode's Dark High Contrast theme

## Installation

### From JetBrains Marketplace (Recommended)

1. Open IntelliJ IDEA
2. Go to `Settings/Preferences` → `Plugins`
3. Click on `Marketplace` tab
4. Search for "VSCode Dark High Contrast Theme"
5. Click `Install`
6. Restart IDE when prompted

### Manual Installation

1. Download the latest release from [Releases](https://github.com/yourusername/vscode-dark-high-contrast-theme/releases)
2. Open IntelliJ IDEA
3. Go to `Settings/Preferences` → `Plugins`
4. Click on the gear icon ⚙️ and select `Install Plugin from Disk...`
5. Select the downloaded ZIP file
6. Restart IDE when prompted

## Activation

After installation:

1. Go to `Settings/Preferences` → `Appearance & Behavior` → `Appearance`
2. Select **"VSCode Dark High Contrast"** from the Theme dropdown
3. Click `Apply`
4. Restart IDE if required

## Color Palette

### Background Colors
- Primary Background: Pure Black (#000000)
- Secondary Background: Dark Gray (#0C0C0C)
- Selection: Bright Cyan (#007ACC)

### Syntax Highlighting
- Keywords: Bright Cyan/Blue (#569CD6)
- Strings: Bright Orange (#CE9178)
- Comments: Bright Green (#6A9955)
- Functions: Bright Yellow (#DCDCAA)
- Variables: Bright Cyan (#9CDCFE)
- Numbers: Bright Green (#B5CEA8)
- Classes/Types: Bright Cyan/Green (#4EC9B0)

## Compatibility

- **Minimum Version**: IntelliJ Platform 2020.3 (build 203)
- **Supported IDEs**: All IntelliJ Platform-based IDEs including:
  - IntelliJ IDEA (Community & Ultimate)
  - PyCharm
  - WebStorm
  - PhpStorm
  - Rider
  - CLion
  - GoLand
  - DataGrip
  - And more...

## Building from Source

### Prerequisites

- JDK 11 or later
- Gradle (wrapper included)

### Build Steps

```bash
# Clone the repository
git clone https://github.com/yourusername/vscode-dark-high-contrast-theme.git
cd vscode-dark-high-contrast-theme

# Build the plugin
./gradlew buildPlugin

# The plugin ZIP will be in build/distributions/
```

### Running in Development

```bash
./gradlew runIde
```

## Screenshots

_Screenshots coming soon_

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Inspired by Visual Studio Code's Dark High Contrast theme
- Built with the IntelliJ Platform SDK

## Support

If you encounter any issues or have suggestions, please [open an issue](https://github.com/yourusername/vscode-dark-high-contrast-theme/issues) on GitHub.

## Changelog

### Version 1.0.0
- Initial release
- Complete VSCode Dark High Contrast theme implementation
- Full syntax highlighting support for all languages
- High contrast UI components across all IDE areas
