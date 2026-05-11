# Contributing

Thanks for helping improve libdeflate. Contributions are welcome when they keep the library fast, portable, maintainable, and easy to integrate.

## Getting Started

1. Fork the repository and create a topic branch.
2. Build the project with CMake:

   ```sh
   cmake -B build
   cmake --build build
   ```

3. For changes that touch library code, compression behavior, decompression behavior, checksums, or command-line programs, enable and run the test programs:

   ```sh
   cmake -B build -DLIBDEFLATE_BUILD_TESTS=ON
   cmake --build build
   ctest --test-dir build
   ```

4. When practical, also run the repository test script:

   ```sh
   scripts/run_tests.sh
   ```

## Pull Request Guidelines

- Keep each pull request focused on one bug fix, feature, optimization, or documentation improvement.
- Explain the motivation for the change and any compatibility impact.
- Include tests for behavior changes and regression fixes.
- Preserve the public API unless an API change has been discussed first.
- Keep generated files, local build directories, and benchmark output out of commits.
- Update `README.md` or `NEWS.md` when user-visible behavior, build options, or release-facing details change.

## Code Guidelines

- Follow the existing C style and naming conventions in nearby files.
- Keep code C99-compatible and portable across the supported compilers listed in `README.md`.
- Be careful with architecture-specific optimizations. Keep fallback paths working and avoid assuming a CPU feature is always present.
- Keep compression and decompression changes deterministic and covered by round-trip or invalid-input tests where applicable.
- For performance-sensitive changes, include benchmark notes that describe the test platform, compiler, flags, data set, and before/after results.

## Reporting Issues

When reporting a problem, include:

- The libdeflate version or commit.
- Operating system, CPU architecture, compiler, and build configuration.
- A minimal reproducer or input file when possible.
- The exact command, expected result, and actual result.

Please do not include private data in issues or pull requests. Reduce test files to the smallest public sample that still reproduces the problem.
