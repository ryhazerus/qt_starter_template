# Telemetry OS UI

A Qt6 application starter project.

## Project Structure

```
telemetry_os_ui/
├── CMakeLists.txt
├── include/
│   └── mainwindow.h
└── src/
    ├── main.cpp
    └── mainwindow.cpp
```

## Requirements

- CMake 3.16 or higher
- Qt6 (Core and Widgets modules)
- C++17 compatible compiler

## Building

```bash
mkdir build
cd build
cmake ..
make
```

## Running

```bash
./TelemetryOSUI
```

## Development

Add new source files to `src/` and headers to `include/`, then update the `SOURCES` and `HEADERS` lists in `CMakeLists.txt`.
