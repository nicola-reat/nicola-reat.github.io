# Build from source

Requirements:

- Windows 10/11
- A USB-CAN adapter ([adapters](../getting-started/adapters.md)); for the
  PCAN-USB the [PEAK driver](https://www.peak-system.com/) (PCAN-Basic)
- Qt 6.12 with MinGW, including **Qt Serial Bus**, **Qt Serial Port**,
  Qt Quick, Qt Shader Tools and Qt Linguist (translations)
- CMake and Qt Creator

Steps:

1. Open `SW/BusWrench/CMakeLists.txt` in Qt Creator and select the Qt 6.12
   MinGW kit.
2. Build and run. After every build `windeployqt` copies the Qt files next to
   the exe, so it also starts outside Qt Creator.
3. To make a release, build the **`release_zip`** target in Release (it is
   not built by a normal build: in Qt Creator **Ctrl+K**, `cm release_zip`).
   It creates `BusWrench-x.y.z-win64.zip` in the build folder (and the same
   files, not compressed, in `release/`), with everything needed.
   The version is `BUSWRENCH_VERSION` in `SW/BusWrench/CMakeLists.txt`.

The UI was designed in Qt Design Studio (`*.ui.qml` files); the logic is in
C++ and in `App.qml`. The source texts are in English; the Italian translation
is `SW/BusWrench/i18n/buswrench_it.ts` (open it with Qt Linguist).

## Project structure

```
Assets/                        Logo of the README
SW/BusWrench/
├── CMakeLists.txt             main project: version, translations, windeployqt, release_zip
├── App/                       C++ backend
│   ├── canbackend.cpp         adapters, protocol, parameters, bus monitor
│   ├── slcandevice.cpp        slcan adapters (CANable, WeAct, CAN_PDM on USB)
│   ├── pdmconfig.cpp          configuration of the CAN_PDM
│   ├── updatemanager.cpp      firmware update
│   ├── devicemodel.cpp        list of the boards found
│   ├── nodeconfig.cpp         known nodes (name and icon)
│   ├── appsettings.cpp        settings (bitrate, language, ...)
│   └── main.cpp               start, language
├── BusWrenchContent/          user interface
│   ├── App.qml                logic of the pages
│   ├── InputTab.qml           Input tab of the Configuration page
│   ├── *.ui.qml               pages designed in Qt Design Studio
│   └── images/, fonts/        icons and fonts
├── i18n/buswrench_it.ts       Italian translation
└── BusWrench.qmlproject       Qt Design Studio project
```
