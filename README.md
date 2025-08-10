

# Chip8 Emulator

This is a small project to learn and practice the basics of emulation and gain hands-on experience with machine code.
The emulator is written in C++ and uses [SDL3](https://libsdl.org/) for system operations such as windowing, input handling, and (in the future) sound.

Example ROMs are in the `roms` directory.
You can also use any other valid Chip-8 ROM.

## Build and Run with CMake

**Prerequisites:**

* CMake 3.20 or later
* A C++17 compiler (GCC, Clang, or MSVC)
* SDL3 development libraries installed (or built from source)

**Steps:**

```bash
# Clone the repository
git clone https://github.com/nipunsingh27/EMULATOR_CHIP8.git
cd EMULATOR_CHIP8

# Create a build directory
mkdir build
cd build

# Configure and build
cmake ..
cmake --build .

# Run the emulator with a ROM
./chip8 ../roms/BRIX
```

**Note for Windows users:**
If SDL3 is not installed system-wide, place `SDL3.dll` in the same directory as the `chip8` executable.

---

## Key Mapping

### Chip8 Keypad

| 1 |  2  |  3  |  C  |
| - | :-: | :-: | :-: |
| 4 |  5  |  6  |  D  |
| 7 |  8  |  9  |  E  |
| A |  0  |  B  |  F  |

### Keyboard Map

| 2 |  3  |  4  |  5  |
| - | :-: | :-: | :-: |
| Q |  W  |  E  |  R  |
| A |  S  |  D  |  F  |
| Z |  X  |  C  |  V  |

---

## References

* [CHIP-8 - Wikipedia](https://en.wikipedia.org/wiki/CHIP-8)
* [Cowgod's Chip-8 Technical Reference](http://devernay.free.fr/hacks/chip8/C8TECH10.HTM)

---

## Developer

**Nipun Singh**
B.Tech CSE, IIT Jammu
[LinkedIn](https://www.linkedin.com/in/nipunsingh99/)
[Email](mailto:nipunsingh27.10.2004@gmail.com)

