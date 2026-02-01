```
.-.-.-..-.,-.
| | | || . <
`-----'`-'`-'
```

# LuaWrapper for Raspberry Pi Pico

A lightweight C wrapper for [Lua](https://www.lua.org/) tailored for the **Raspberry Pi Pico 2** (RP2350).  
This library allows you to run Lua scripts on the Pico, with a custom `print()` function outputting to the Serial console.

---

## Features

- Full Lua 5.3.6 support (standard libraries)
- Custom `print()` function for Serial output
- Simple C API for executing Lua scripts and registering C functions
- Designed for bare-metal Raspberry Pi Pico projects
- REPL support via Serial input

---

## Prerequisites

- [Raspberry Pi Pico SDK](https://github.com/raspberrypi/pico-sdk)
- CMake ≥ 3.13
- Ninja (optional)
- ARM toolchain (arm-none-eabi-gcc)

---

## Installation

Clone the repository into your project:

```bash
git clone https://github.com/yourusername/LuaWrapper-Pico.git
```

Add the library to your `CMakeLists.txt`:

```bash
add_subdirectory(LuaWrapper-Pico/lib)
target_link_libraries(your_project PRIVATE lua_wrapper)
```

Include the header in your project:

```C
#include "LuaWrapper.h"
```

---

## Usage

### Initialize Lua

```C
lua_State* lua = lua_wrapper_new();  // Creates a Lua state and registers print()
```

### Execute Lua Scripts

```C
const char* script = "print('Hello world!')";
int err = lua_dostring(lua, script);
if (err) {
    Serial.println("Lua script error");
}
```

### Register Custom C Functions in Lua

```C
int my_function(lua_State* L) {
    int arg = lua_tointeger(L, 1);
    printf("Received %d\n", arg);
    return 0;
}

lua_register_func(lua, "my_function", my_function);
```

### REPL Example (Serial Lua Interpreter)

```C
void luaREPL() {
    lua_State* lua = lua_wrapper_new();
    char buffer[256];

    while (1) {
        printf("Enter Lua command:\n");
        int n = serial_fgets(buffer, sizeof(buffer));
        if (n <= 0) continue;

        int err = lua_dostring(lua, buffer);
        if (err) printf("Lua error\n");
    }
}
```

---

## API

| Function                                                                     | Description                                                |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------- |
| `lua_State* lua_wrapper_new(void)`                                           | Create a new Lua state and register the `print()` function |
| `int lua_dostring(lua_State *L, const char *script)`                         | Execute a Lua script string                                |
| `void lua_register_func(lua_State *L, const char *name, lua_CFunction func)` | Register a C function callable from Lua                    |
| `int lua_wrapper_print(lua_State *L)`                                        | Custom `print()` implementation for Lua                    |

---

## Example Project Structure

```Text
MyPicoProject/
├── CMakeLists.txt
├── main.c
├── lib/
│   └── LuaWrapper/          # Your LuaWrapper library
│       ├── LuaWrapper.h
│       ├── LuaWrapper.c	
│       └── lua/
└── pico_sdk_import.cmake
```

---

## Note
This library was only tested on Raspberry Pi Pico *2*.
