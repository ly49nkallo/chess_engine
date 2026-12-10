# Chess Engine

Author: Ty Brennan

[Github](https://github.com/ly49nkallo): ly49nkallo

## AI Usage 

I, Ty Brennan, do solemnly swear, that to the best of my knowledge, no AI generated code is present in this repository.

Additionally, all ideas and choices that affect the project in a structural capacity are, likewise, my own, in origin and in execution.

## Description

Simple Chess Engine, inspired by the lovely [Chess Programming Wiki](https://chessprogramming.org/), which has been an invaluable asset in working on this repository. Some code (such as bitwise operations) is inspired by or copied from this wiki.

## License

This game sources are licensed under an unmodified zlib/libpng license, which is an OSI-certified, BSD-like license that allows static linking with closed source software. Check [LICENSE](LICENSE) for further details.

## CMake

- Extract the zip of this project
- Type the follow command:

```sh
cmake -S . -B build
```

> if you want with debug symbols put the flag `-DCMAKE_BUILD_TYPE=Debug`

- After CMake config you project build:

```sh
cmake --build build
```

- Inside the build folder are another folder (named the same as the project name on CMakeLists.txt) with the executable and resources folder.
