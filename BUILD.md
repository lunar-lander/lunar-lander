# Building Lunar Lander

This guide explains how to build Lunar Lander from source and create distributable packages.

## Prerequisites

- Node.js 18 or higher
- Yarn package manager
- Platform-specific build tools:
  - **Linux**: `rpm`, `fakeroot`, `dpkg`
  - **Windows**: Windows SDK
  - **macOS**: Xcode Command Line Tools

## Quick Start

```bash
# Install dependencies
yarn install

# Development mode with hot reload
yarn dev

# Build for production
yarn build

# Run the built application
yarn start
```

## Creating Distributable Packages

### All Platforms

```bash
# Using Make
make package

# Or using Yarn
yarn dist
```

### Linux Only

```bash
# Using Make
make package_linux

# Or using Yarn
yarn dist:linux
```

This creates:
- **AppImage**: Universal Linux package (no installation required)
- **deb**: For Debian/Ubuntu-based systems
- **rpm**: For Fedora/RHEL-based systems
- **tar.gz**: Manual installation archive

### Windows Only

```bash
# Using Make
make package_win

# Or using Yarn
yarn dist:win
```

This creates:
- **NSIS installer** (.exe): Recommended for end users
- **Portable zip** (.zip): No installation required

### macOS Only

```bash
# Using Make
make package_mac

# Or using Yarn
yarn dist:mac
```

This creates:
- **DMG** (.dmg): Recommended for end users
- **Portable zip** (.zip): No installation required

### All Platforms at Once

```bash
# Using Make
make package_all

# Or using Yarn
yarn dist:all
```

**Note**: Building for all platforms requires the appropriate platform or a CI/CD system.

## Build Output

All build artifacts are placed in the `build/` directory with the following naming convention:

```
Lunar-Lander-{version}-{platform}-{arch}.{ext}
```

Examples:
- `Lunar-Lander-0.1.0-linux-x64.AppImage`
- `Lunar-Lander-0.1.0-win-x64-installer.exe`
- `Lunar-Lander-0.1.0-mac-arm64.dmg`

## Automated Builds (CI/CD)

The project includes a GitHub Actions workflow that automatically builds packages for all platforms:

### On Push to Master/Main

- Runs tests and type checking
- Builds packages for Linux, Windows, and macOS
- Creates a "nightly" release with all packages
- Keeps only the 3 most recent nightly releases

### On Version Tags

```bash
# Create and push a version tag
git tag v1.0.0
git push origin v1.0.0
```

- Runs tests and type checking
- Builds packages for all platforms
- Creates an official release (not marked as prerelease)
- Includes auto-generated release notes

### On Pull Requests

- Runs tests and type checking
- Builds the application (no packages created)
- Ensures the code compiles successfully

## Development Commands

```bash
# Install dependencies
make install
# or
yarn install

# Start development server
make dev
# or
yarn dev

# Build for production
make build
# or
yarn build

# Run linter
make lint
# or
yarn lint

# Run type checker
make typecheck
# or
yarn typecheck

# Run all quality checks
make check
# or
yarn test

# Clean build artifacts
make clean

# View all Make commands
make help
```

## Troubleshooting

### Linux Build Issues

If you encounter errors building on Linux, ensure you have the required dependencies:

```bash
sudo apt-get update
sudo apt-get install -y rpm fakeroot dpkg
```

### Windows Build Issues

On Windows, you may need to install the Windows Build Tools:

```powershell
npm install --global windows-build-tools
```

### macOS Code Signing

By default, macOS builds are not code-signed. To enable code signing:

1. Obtain an Apple Developer certificate
2. Set the `CSC_LINK` and `CSC_KEY_PASSWORD` environment variables
3. Remove `CSC_IDENTITY_AUTO_DISCOVERY: false` from the build

### Node Version Issues

If you encounter build errors, ensure you're using Node.js 18 or higher:

```bash
node --version  # Should be v18.x.x or higher
```

## Architecture Support

- **Linux**: x64, arm64
- **Windows**: x64, ia32 (32-bit)
- **macOS**: x64 (Intel), arm64 (Apple Silicon)

## Clean Build

To perform a completely clean build:

```bash
# Clean all build artifacts
make clean

# Reinstall dependencies
rm -rf node_modules yarn.lock
yarn install

# Build
make build
```

## Release Process

1. Update version in `package.json`
2. Commit the version change
3. Create and push a version tag:
   ```bash
   git tag v1.0.0
   git push origin v1.0.0
   ```
4. GitHub Actions will automatically:
   - Build packages for all platforms
   - Create a GitHub release
   - Upload all packages to the release

## Support

For build issues or questions, please:
- Check this guide first
- Review existing GitHub issues
- Create a new issue with build logs if needed
