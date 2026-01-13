# Improvement Specifications

This document outlines the current state of the repository and proposes improvements to enhance code quality, maintainability, functionality, and the build process.

## 1. Current State Analysis

The repository contains a set of C-based digital audio effects (flanger, echo, FM, phaser, etc.) and a Python visualization tool.

*   **Architecture**: The C code relies heavily on global state (defined in `effect.h` and `util.h`), which limits the application to a single effect instance at a time. Effect implementations are header-only (`.h` files) containing `static inline` functions.
*   **Build System**: A simple `Makefile` handles building the main `convert` executable, generating the sine table (`gensin`), and running effects on sample MP3s.
*   **Audio I/O**: The system expects raw 32-bit integer PCM data via stdin/stdout, typically piped from `ffmpeg` and to `aplay`.
*   **Visualization**: A Python script (`visualize.py`) uses `matplotlib` and `numpy` to visualize waveform data, reading raw binary files.

## 2. Proposed Improvements

### 2.1. Code Structure & Quality

**Goal**: Improve modularity, encapsulation, and maintainability.

*   **Encapsulate Global State**:
    *   **Problem**: Global variables like `sample_array`, `effect_lfo`, `effect_delay`, etc., prevent chaining effects or using multiple instances.
    *   **Solution**: Create a `Context` or `EffectState` structure that holds all necessary state (delay buffers, LFO state, parameters). Pass this context to initialization and processing functions.
    *   **Benefit**: Allows for effect chains (e.g., Flanger -> Echo) and parallel processing.

*   **Separate Interface and Implementation**:
    *   **Problem**: Implementation logic is in `.h` files. This increases compilation dependencies and makes the codebase harder to navigate.
    *   **Solution**: Move implementation logic to `.c` files (e.g., `flanger.c`, `phaser.c`). Keep function prototypes and data structures in `.h` files.
    *   **Benefit**: Faster incremental builds, cleaner interfaces.

*   **Standardize Effect Interface**:
    *   **Problem**: While `struct effect` exists in `convert.c`, individual effects don't strictly adhere to a unified public API in their headers.
    *   **Solution**: Define a standard API for all effects, e.g.:
        ```c
        typedef struct EffectContext EffectContext;
        EffectContext* effect_create(void);
        void effect_init(EffectContext* ctx, float p1, float p2, float p3, float p4);
        float effect_process(EffectContext* ctx, float input);
        void effect_destroy(EffectContext* ctx);
        ```

*   **Refactor Utility Functions**:
    *   **Problem**: `util.h` includes `gensin.h` and defines functions that might cause multiple definition errors if included in multiple compilation units (unless static).
    *   **Solution**: Move shared utility implementations (like `fastsincos`, `fastpow`) to `util.c`.

### 2.2. Functionality Enhancements

**Goal**: Expand the capabilities of the audio processing engine.

*   **Stereo Support**:
    *   **Current**: Mono only (`ac 1`).
    *   **Proposed**: Update processing loop to handle interleaved stereo samples (Left/Right). Effects can either process channels independently or link them.

*   **Configurable Sample Rate**:
    *   **Current**: Hardcoded `#define SAMPLES_PER_SEC (48000.0)`.
    *   **Proposed**: Pass sample rate as a runtime argument or initialization parameter to the effect context.

*   **Argument Parsing**:
    *   **Current**: positional arguments.
    *   **Proposed**: Implement a proper CLI argument parser (using `getopt` or similar) to handle flags for sample rate, channels, input/output files, and effect parameters more gracefully.

### 2.3. Build System

**Goal**: Make the build process more robust and portable.

*   **Improve Makefile**:
    *   Use variables for compiler flags and tools.
    *   Define proper dependencies for object files.
    *   Add a `clean` target.
    *   Separate build artifacts (objects, binaries) from source.

*   **Consider CMake/Meson**:
    *   For better cross-platform support and dependency management, migrating to CMake or Meson would be beneficial.

### 2.4. Testing & CI

**Goal**: Ensure correctness and prevent regressions.

*   **Unit Tests**:
    *   Add unit tests for core math functions (`fastpow`, `fastsincos`) and Biquad filters.
    *   Use a lightweight framework like `unity` or just simple assert-based tests.

*   **Integration Tests**:
    *   Script a test that runs an effect on a known input (e.g., a simple sine wave or impulse) and checks the output against a "golden" reference file to detect regressions.

### 2.5. Documentation

**Goal**: Make the project easier to understand for new contributors.

*   **Comments**: Add Doxygen-style comments to public interfaces in header files.
*   **Architecture Overview**: Add a section to `README.md` explaining the data flow and the role of each component.

## 3. Implementation Plan (Example)

1.  **Refactor Utilities**: Move `fastsincos` and `fastpow` to `util.c`. Verify with existing tests.
2.  **Encapsulate State**: Create `struct EffectState` and update one effect (e.g., `flanger`) to use it.
3.  **Update Driver**: Modify `convert.c` to use the new state-based API.
4.  **Migrate Remaining Effects**: Update other effects to the new pattern.
5.  **Build System**: Update `Makefile` to handle new `.c` files.
