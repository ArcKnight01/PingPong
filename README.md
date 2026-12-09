<h1 align="center">PingPong(1)</h1>

<p align="center">
  <a href="https://isocpp.org/"><img src="https://img.shields.io/badge/language-C%2B%2B-00599C" alt="C++" /></a>
  <a href="https://visualstudio.microsoft.com/"><img src="https://img.shields.io/badge/IDE-Visual%20Studio-5C2D91" alt="Visual Studio" /></a>
  <a href="https://www.microsoft.com/windows"><img src="https://img.shields.io/badge/platform-Windows-0078D6" alt="Windows" /></a>
  <a href="https://www.sfml-dev.org/"><img src="https://img.shields.io/badge/library-SFML-8CC445" alt="SFML" /></a>
</p>

Two-player ping pong game built with SFML, with ball and paddle classes.

**Key Dependencies:** [SFML](https://www.sfml-dev.org/)

**Repository:** [github.com/ArcKnight01/PingPong](https://github.com/ArcKnight01/PingPong)

## Installation

- Windows with [Visual Studio](https://visualstudio.microsoft.com/) and the "Desktop development with C++" workload
- [SFML](https://www.sfml-dev.org/download.php); the project expects headers at `C:/Program Files/SFML/include` and the matching `lib` folder

```bash
git clone https://github.com/ArcKnight01/PingPong.git
```

## Build

Open `PingPong.sln` in Visual Studio, select a configuration (Debug/Release, x86/x64), and build with **Build > Build Solution**.

## Usage

Run from Visual Studio with **Debug > Start Without Debugging** (Ctrl+F5).

## Dependencies

- [SFML](https://www.sfml-dev.org/)

## File Structure

```text
PingPong(1)/
├── PingPong/
│   ├── Font/
│   │   └── Candal.ttf
│   ├── ball.cpp
│   ├── ball.h
│   ├── paddle.cpp
│   ├── paddle.h
│   ├── PingPong.cpp
│   ├── PingPong.vcxproj
│   └── PingPong.vcxproj.filters
├── .gitattributes
├── .gitignore
├── PingPong.sln
└── README.md
```

## Key Files

- [`PingPong.sln`](PingPong.sln): Visual Studio solution.
- [`PingPong/PingPong.cpp`](PingPong/PingPong.cpp): Program source (`main`).
- [`PingPong/ball.cpp`](PingPong/ball.cpp): Implementation of `ball`.
- [`PingPong/ball.h`](PingPong/ball.h): Declarations for `ball`.
- [`PingPong/paddle.cpp`](PingPong/paddle.cpp): Implementation of `paddle`.
- [`PingPong/paddle.h`](PingPong/paddle.h): Declarations for `paddle`.

## References

- Source comments credit the [iD Tech](https://www.idtech.com/) "Game Plan" SFML template/curriculum as the starting point.

## Authors and Contributors

- [ArcKnight01](https://github.com/ArcKnight01): Repository owner.
