# Jeevs Code IDE Customization Changes

## Summary
This document outlines all the changes made to rebrand VS Code to "Jeevs Code IDE" and change the primary color scheme to San Juan.

## Changes Made

### 1. Branding Updates (`product.json`)
- **nameShort**: Changed from "Code - OSS" to "Jeevs Code IDE"
- **nameLong**: Changed from "Code - OSS" to "Jeevs Code IDE"
- **applicationName**: Changed from "code-oss" to "jeevs-code-ide"
- **dataFolderName**: Changed from ".vscode-oss" to ".jeevs-code-ide"
- **win32MutexName**: Changed from "vscodeoss" to "jeevscodeide"
- **serverApplicationName**: Changed to "jeevs-code-server"
- **serverDataFolderName**: Changed to ".jeevs-code-server"
- **tunnelApplicationName**: Changed to "jeevs-code-tunnel"
- **win32DirName**: Changed to "Jeevs Code IDE"
- **win32NameVersion**: Changed to "Jeevs Code IDE"
- **win32RegValueName**: Changed to "JeevsCodeIDE"
- **win32AppUserModelId**: Changed to "Jeevs.CodeIDE"
- **win32ShellNameShort**: Changed to "J&eevs Code IDE"
- **darwinBundleIdentifier**: Changed to "com.jeevs.codeide"
- **linuxIconName**: Changed to "jeevs-code-ide"
- **urlProtocol**: Changed to "jeevs-code-ide"
- **reportIssueUrl**: Updated to your GitHub repository

### 2. Package Name (`package.json`)
- **name**: Changed from "code-oss-dev" to "jeevs-code-ide-dev"

### 3. Color Scheme Updates (`src/vs/workbench/services/themes/common/workbenchThemeService.ts`)

#### San Juan Color Palette Used:
- **Primary**: `#2F4F6F` (main San Juan color)
- **Darker**: `#1F3F5F` (for hover states)
- **Lighter**: `#5A7A8A` (for links)
- **Very Light**: `#6F8FAF` (for selected states)

#### Colors Replaced:
- `#0078D4` → `#2F4F6F` (primary blue)
- `#005FB8` → `#2F4F6F` (light theme primary)
- `#026EC1` → `#1F3F5F` (hover states)
- `#0258A8` → `#1F3F5F` (light theme hover)
- `#4daafc` → `#5A7A8A` (links)
- `#6caddf` → `#6F8FAF` (selected tabs)

#### UI Elements Updated:
- Activity bar active border and badges
- Button backgrounds and hover states
- Focus borders
- Editor gutter modified background
- Panel title active borders
- Progress bars
- Status bar items
- Tab active borders
- Terminal cursor and tab borders
- Text links
- Menu selection backgrounds
- And many more UI elements

## Next Steps to Build and Run

### Prerequisites:
1. **Visual Studio Build Tools** (required for native modules):
   - Install Visual Studio 2022 with "Desktop development with C++" workload
   - Or install Visual Studio Build Tools separately
   - Download from: https://visualstudio.microsoft.com/downloads/

2. **Node.js** (already installed - v22.14.0)

### Build Steps:

1. **Install Dependencies**:
   ```bash
   npm install
   ```
   This may take 15-30 minutes on first run.

2. **Compile the Code**:
   ```bash
   npm run compile
   ```
   Or use the VS Code Build task in the IDE.

3. **Run the Application**:
   ```bash
   .\scripts\code.bat
   ```
   Or on Linux/Mac:
   ```bash
   ./scripts/code.sh
   ```

   The script will automatically:
   - Download Electron if needed
   - Compile TypeScript if needed
   - Launch the application

### Alternative: Use Watch Mode for Development

For active development with auto-compilation:

```bash
# Terminal 1: Start watch mode
npm run watch

# Terminal 2: Run the app
.\scripts\code.bat
```

## Verification Checklist

After building and running, verify:

- [ ] Application title shows "Jeevs Code IDE"
- [ ] Window title shows "Jeevs Code IDE"
- [ ] Activity bar active indicator uses San Juan color (#2F4F6F)
- [ ] Buttons use San Juan color
- [ ] Focus borders use San Juan color
- [ ] Links use San Juan color shades
- [ ] Status bar items use San Juan color
- [ ] Tab active borders use San Juan color
- [ ] All primary UI elements reflect San Juan color scheme

## Notes

- The color changes affect both dark and light themes
- Some colors may need fine-tuning based on your preferences
- Icons and logos are not changed in this update (would need to replace image files in `resources/` folder)
- The application will use the new branding throughout the UI
