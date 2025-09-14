1. VSCode create a new Profile named "STM32" based on Empty profile.
1. install plugins
![vscode-plugins](https://github.com/user-attachments/assets/1132672c-2648-47e4-a86e-876bbb70c3fd)
1. setting up "STM32" settings
```code
{
    "cmake.cmakePath": "C:/Program Files/Microsoft Visual Studio/2022/Community/Common7/IDE/CommonExtensions/Microsoft/CMake/CMake/bin/cmake.exe",
    "cmake.configureEnvironment": {
        "PATH": "%PATH%;D:/Program Files/STMicroelectronics/STM32CubeIDE_1.19.0/STM32CubeIDE/plugins/com.st.stm32cube.ide.mcu.externaltools.gnu-tools-for-stm32.13.3.rel1.win32_1.0.0.202411081344/tools/bin;C:/Program Files/Microsoft Visual Studio/2022/Community/Common7/IDE/CommonExtensions/Microsoft/CMake/Ninja;"
    },
    "cortex-debug.liveWatchRefreshRate": 300,
    "cortex-debug.JLinkGDBServerPath": "C:/Program Files/SEGGER/JLink_V866/JLinkGDBServerCL.exe",
    "cortex-debug.openocdPath": "D:/Software/Dev/OpenOCD-20250710-0.12.0/bin/openocd.exe",
    "cortex-debug.armToolchainPath": "D:/Program Files/STMicroelectronics/STM32CubeIDE_1.19.0/STM32CubeIDE/plugins/com.st.stm32cube.ide.mcu.externaltools.gnu-tools-for-stm32.13.3.rel1.win32_1.0.0.202411081344/tools/bin",
    "workbench.iconTheme": "vs-nomo-dark",
    "cmakeIntelliSence.cmakePath": "C:/Program Files/Microsoft Visual Studio/2022/Community/Common7/IDE/CommonExtensions/Microsoft/CMake/CMake/bin/cmake.exe",
    "editor.formatOnSave": true,
    "workbench.editor.empty.hint": "hidden",
    "git.autofetch": true
}
```
