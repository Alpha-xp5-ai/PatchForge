# Patch Forge

**Advanced Content Patching System for Unreal Engine 4.27 -5.7**

![Version](https://img.shields.io/badge/version-1.0-blue.svg)
![Engine](https://img.shields.io/badge/UE4-4.27-orange.svg)
![Engine](https://img.shields.io/badge/UE4-5.7-orange.svg)
![License](https://img.shields.io/badge/license-Commercial-green.svg)

## Overview

Patch Forge is a professional-grade content patching and distribution system for Unreal Engine . It provides a comprehensive solution for managing game updates, DLC, and incremental content delivery with an intuitive interface and powerful automation features.

## Key Features

### 🚀 One-Click Patch Generation
- **Quick Setup** - Auto-fill settings with intelligent defaults
- **Smart Asset Scanning** - Automatically detect and include modified content
- **Multi-Platform Support** - Build patches for all target platforms simultaneously
- **Incremental Patching** - Generate minimal updates based on version differences

### 📦 Advanced Release Management
- **Version Control** - Synchronized version IDs across all configurations
- **Metadata Backup** - Preserve asset registry and project configuration
- **External Assets** - Include platform-specific external files
- **Chunk Support** - Organize content into manageable chunks

### 🔧 Professional Tools
- **Comprehensive Logging** - All operations logged to `Saved/Logs/PatchForge/`
- **Error Recovery** - Detailed crash reports with system information
- **PAK Encryption** - Secure your content with AES encryption
- **Binary Patching** - Efficient executable updates

### 🎨 Modern UI Design
- **Compact Layout** - Streamlined interface for quick access
- **Professional Styling** - Material Design-inspired color palette
- **Responsive Controls** - Adaptive UI elements
- **Quick Actions** - Essential tools always accessible

## Quick Start

### Installation

1. Copy the `PatchForge` folder to your project's `Plugins` directory
2. Open your project in Unreal Engine 4.27
3. The plugin will automatically compile on first launch
4. Access Patch Forge from the toolbar or Window menu

### Creating Your First Patch

1. **Open Patch Forge** - Click the Patch Forge icon in the toolbar
2. **Click "Quick Setup"** - Automatically configure settings
3. **Review Settings** - Verify version ID and asset directories
4. **Generate Patch** - Click "Generate Patch" and wait for completion
5. **Check Logs** - Click "Open Logs" to verify success

### Creating a Release

1. Navigate to the **Release** tab
2. Click **"Quick Setup"** for automatic configuration
3. Review the asset filters and save path
4. Click **"Export Release"** to build
5. Find your release in `Saved/PatchForge/Releases/`

## Configuration

### Patch Settings

- **Version ID** - Unique identifier for this patch (auto-generated or custom)
- **Base Version** - Reference version for incremental patching
- **Asset Filters** - Directories to include in the patch
- **Platform Targets** - Platforms to build for (Windows, Mac, Linux, etc.)
- **Save Path** - Output directory for patch files

### Advanced Options

- **Cook Settings** - Shader compilation and cooking options
- **Encryption** - AES key configuration for PAK security
- **Chunk Management** - Split content into multiple chunks
- **Binary Patching** - Update executables alongside content

## Workflow

### Standard Patch Workflow

```
1. Develop content updates
2. Open Patch Forge → Patch tab
3. Set Base Version (previous release)
4. Set New Version ID
5. Configure asset filters
6. Generate Patch
7. Test patch installation
8. Distribute to players
```

### Full Release Workflow

```
1. Finalize content
2. Open Patch Forge → Release tab
3. Configure version and assets
4. Enable metadata backup
5. Export Release
6. Archive release files
7. Distribute to platforms
```

## Logging & Debugging

All operations are automatically logged to `Saved/Logs/PatchForge/`:

- **Operation Logs** - Timestamped logs for each patch/release
- **Crash Reports** - Detailed system information on failures
- **Error Codes** - Specific error identification
- **Performance Data** - Operation duration and timing

### Viewing Logs

Click the **"Open Logs"** button in any tab to access the logs folder directly.

## System Requirements

- **Unreal Engine**: 4.27 or later
- **Platform**: Windows 10/11 (64-bit)
- **Compiler**: Visual Studio 2019 or 2022
- **Memory**: 8GB RAM minimum (16GB recommended)
- **Storage**: Varies based on project size

## Best Practices

### Version Management
- Use semantic versioning (e.g., 1.0.YYYYMMDD)
- Keep release JSON files for reference
- Archive previous versions

### Asset Organization
- Use consistent directory structures
- Avoid renaming folders between versions
- Test patches in isolated environments

### Performance
- Enable parallel cooking for large projects
- Use chunk system for DLC content
- Optimize asset registry size

## Troubleshooting

### Common Issues

**"Quick Setup doesn't fill all settings"**
- Manually verify platform targets
- Check asset directory permissions
- Ensure Content folder is accessible

**"Patch generation fails"**
- Check logs in `Saved/Logs/PatchForge/`
- Verify base version file exists
- Ensure sufficient disk space

**"Missing assets in patch"**
- Review asset filter configuration
- Check dependency analysis settings
- Verify asset registry is up to date

### Getting Help

1. Check the operation log files
2. Review error codes and messages
3. Verify system requirements
4. Consult documentation

## Updates & Support

- **Version**: 2.0
- **Release Date**: 2026
- **Documentation**: Included with plugin
- **Support**: Professional commercial support available

## Credits

**Developed by**: AlphaCore Studios
**Copyright**: 2024-2026 AlphaCore Studios. All Rights Reserved.

## License

This plugin is commercial software. Redistribution and modification are permitted under the terms of your license agreement.

---

**Built with ❤️ for the Unreal Engine community**
