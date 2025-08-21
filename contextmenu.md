# How PowerToys File Locksmith Adds "Unlock with File Locksmith" to Windows 11 Context Menu

This document explains how PowerToys File Locksmith integrates with the Windows 11 File Explorer context menu to add the "Unlock with File Locksmith" option.

## Overview

File Locksmith uses different approaches for context menu integration depending on the Windows version:

- **Windows 11**: MSIX sparse package registration with `IExplorerCommand` interface
- **Windows 10 and below**: Traditional shell extension registration with `IContextMenu` interface

## Windows 11 Implementation

### 1. MSIX Sparse Package Approach

For Windows 11, File Locksmith uses an MSIX sparse package to register the context menu handler. This is the modern approach that integrates with Windows 11's updated context menu system.

#### Key Files:
- `src/modules/FileLocksmith/FileLocksmithContextMenu/AppxManifest.xml` - Package manifest
- `src/modules/FileLocksmith/FileLocksmithContextMenu/dllmain.cpp` - COM implementation
- `src/modules/FileLocksmith/FileLocksmithExt/PowerToysModule.cpp` - Registration logic

### 2. MSIX Package Manifest

The `AppxManifest.xml` file defines the sparse package:

```xml
<Package xmlns="http://schemas.microsoft.com/appx/manifest/foundation/windows10"
  xmlns:desktop4="http://schemas.microsoft.com/appx/manifest/desktop/windows10/4"
  xmlns:desktop5="http://schemas.microsoft.com/appx/manifest/desktop/windows10/5">
  
  <Identity Name="Microsoft.PowerToys.FileLocksmithContextMenu" 
            Publisher="CN=Microsoft Corporation..." 
            Version="1.0.0.0" />
  
  <Applications>
    <Application Id="Microsoft.PowerToys.FileLocksmithContextMenu" 
                 Executable="FileLocksmithUI.exe">
      <Extensions>
        <desktop4:Extension Category="windows.fileExplorerContextMenus">
          <desktop4:FileExplorerContextMenus>
            <!-- For directories -->
            <desktop5:ItemType Type="Directory">
              <desktop5:Verb Id="FileLocksmithCommand" 
                           Clsid="AAF1E27D-4976-49C2-8895-AAFA743C0A7E" />
            </desktop5:ItemType>
            <!-- For all files -->
            <desktop5:ItemType Type="*">
              <desktop5:Verb Id="FileLocksmithCommand" 
                           Clsid="AAF1E27D-4976-49C2-8895-AAFA743C0A7E" />
            </desktop5:ItemType>
          </desktop4:FileExplorerContextMenus>
        </desktop4:Extension>
        
        <!-- COM Server registration -->
        <com:Extension Category="windows.comServer">
          <com:ComServer>
            <com:SurrogateServer DisplayName="Context menu verb handler">
              <com:Class Id="AAF1E27D-4976-49C2-8895-AAFA743C0A7E" 
                        Path="PowerToys.FileLocksmithContextMenu.dll" 
                        ThreadingModel="STA"/>
            </com:SurrogateServer>
          </com:ComServer>
        </com:Extension>
      </Extensions>
    </Application>
  </Applications>
</Package>
```

### 3. Registration Process

When File Locksmith is enabled in PowerToys settings:

1. **Version Check**: The system checks if running on Windows 11 using `package::IsWin11OrGreater()`
2. **Package Registration**: If Windows 11+, it calls `package::RegisterSparsePackage()` from `PowerToysModule.cpp`:

```cpp
virtual void enable() override
{
    Logger::info(L"File Locksmith enabled");

    if (package::IsWin11OrGreater())
    {
        std::wstring path = get_module_folderpath(globals::instance);
        std::wstring packageUri = path + L"\\FileLocksmithContextMenuPackage.msix";
        if (!package::IsPackageRegisteredWithPowerToysVersion(constants::nonlocalizable::ContextMenuPackageName))
        {
            package::RegisterSparsePackage(path, packageUri);
        }
    }
    // ... Windows 10 logic
}
```

3. **COM Registration**: The manifest registers the COM class that implements `IExplorerCommand`
4. **Context Menu Integration**: Windows Explorer loads the COM object when right-clicking on files/folders

### 4. COM Implementation

The COM class in `FileLocksmithContextMenu/dllmain.cpp` implements:

- **`GetTitle()`**: Returns "Unlock with File Locksmith" text
- **`GetIcon()`**: Returns the File Locksmith icon path
- **`Invoke()`**: Handles the menu item click by:
  - Launching `PowerToys.FileLocksmithUI.exe`
  - Passing selected file paths via IPC
  - Using `IShellItemArray` to get selected items

## Windows 10 Implementation

### Traditional Shell Extension

For Windows 10 and below, File Locksmith uses traditional shell extension registration via registry:

#### Key Files:
- `src/modules/FileLocksmith/FileLocksmithExt/RuntimeRegistration.h` - Registry definitions
- `src/modules/FileLocksmith/FileLocksmithExt/ExplorerCommand.cpp` - Shell extension implementation

#### Registry Registration:

```cpp
runtime_shell_ext::Spec spec;
spec.clsid = L"{84D68575-E186-46AD-B0CB-BAEB45EE29C0}";
spec.contextMenuHandlerKeyPaths = {
    L"Software\\Classes\\AllFileSystemObjects\\ShellEx\\ContextMenuHandlers\\FileLocksmithExt",
    L"Software\\Classes\\Drive\\ShellEx\\ContextMenuHandlers\\FileLocksmithExt"
};
```

This registers the shell extension for all file system objects and drives.

## Process Flow

1. **User Action**: Right-click on file/folder in Windows Explorer
2. **Context Menu**: Windows loads registered context menu handlers
3. **Menu Display**: "Unlock with File Locksmith" appears in the context menu
4. **User Click**: User clicks the menu item
5. **COM Invoke**: The `Invoke()` method is called with selected items
6. **IPC**: File paths are written to temporary file for inter-process communication
7. **UI Launch**: `PowerToys.FileLocksmithUI.exe` is launched
8. **File Processing**: UI reads file paths and scans for locking processes

## Technical Details

### Version Detection
```cpp
inline BOOL IsWin11OrGreater()
{
    // Checks for Windows build number >= 22000 (Windows 11)
    osvi.dwBuildNumber = 22000;
    return VerifyVersionInfo(&osvi, VER_BUILDNUMBER, dwlConditionMask);
}
```

### Package Registration Function
The `RegisterSparsePackage()` function in `src/common/utils/package.h`:
- Uses Windows Runtime APIs (`PackageManager`)
- Registers the MSIX package with external location
- Handles deployment results and error reporting

### File Type Support
The context menu appears for:
- All file types (`Type="*"` in manifest)
- Directories (`Type="Directory"` in manifest)
- Drives (via Windows 10 registry registration)

## Architecture Benefits

**Windows 11 MSIX Approach:**
- ✅ Modern, supported by Microsoft
- ✅ Cleaner integration with new context menu
- ✅ Better security model
- ✅ Automatic cleanup on uninstall

**Windows 10 Shell Extension:**
- ✅ Backward compatibility
- ✅ Works with classic context menu
- ✅ Direct registry control

This dual approach ensures File Locksmith works across all supported Windows versions while using the most appropriate integration method for each.