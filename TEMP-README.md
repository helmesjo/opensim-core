## temp-test-patches

This branch merges 9 upstream-candidate patches onto main for integration
testing. It is temporary -- do not base other work on it.

The patches cover: MSVC runtime forwarding in the superbuild, MinGW support,
a missing `fmt::formatter` specialization, miscellaneous correctness fixes,
static-library build support (CMake, DLL guards, Object SIOF, SimTK SIOF),
and test gating for CasADi-only Moco tests and BUILD_API_ONLY plugin tests.

---

### Building and testing on Linux

All paths below use `/tmp/opensim-test` as the working root. Adjust as needed.

**Prerequisites:** CMake 3.15+, a C++17 compiler, Ninja, and the system
libraries that the opensim dependencies require (BLAS, LAPACK, etc.).

#### 1. Clone

```sh
git clone --branch temp-test-patches \
  https://github.com/helmesjo/opensim-core.git /tmp/opensim-test/src
```

#### 2. Build dependencies

```sh
cmake -S /tmp/opensim-test/src/dependencies \
  -B /tmp/opensim-test/deps-build \
  -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_INSTALL_PREFIX=/tmp/opensim-test/deps \
  -DSUPERBUILD_ezc3d=ON -DOPENSIM_WITH_CASADI=OFF
cmake --build /tmp/opensim-test/deps-build -j$(nproc)
```

#### 3. Shared build

```sh
cmake -S /tmp/opensim-test/src \
  -B /tmp/opensim-test/build-shared \
  -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DOPENSIM_DEPENDENCIES_DIR=/tmp/opensim-test/deps \
  -DBUILD_API_ONLY=ON -DOPENSIM_WITH_CASADI=OFF \
  -DBUILD_PYTHON_WRAPPING=OFF -DBUILD_JAVA_WRAPPING=OFF \
  -DBUILD_SHARED_LIBS=ON
cmake --build /tmp/opensim-test/build-shared -j$(nproc)
ctest --test-dir /tmp/opensim-test/build-shared --output-on-failure -j$(nproc)
```

#### 4. Static build

```sh
cmake -S /tmp/opensim-test/src \
  -B /tmp/opensim-test/build-static \
  -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DOPENSIM_DEPENDENCIES_DIR=/tmp/opensim-test/deps \
  -DBUILD_API_ONLY=ON -DOPENSIM_WITH_CASADI=OFF \
  -DBUILD_PYTHON_WRAPPING=OFF -DBUILD_JAVA_WRAPPING=OFF \
  -DBUILD_SHARED_LIBS=OFF
cmake --build /tmp/opensim-test/build-static -j$(nproc)
ctest --test-dir /tmp/opensim-test/build-static --output-on-failure -j$(nproc)
```

---

### Expected results (both builds)

```
100% tests passed, 0 tests failed out of 92

The following tests did not run:
  testMocoInterface      (Disabled -- requires CasADi)
  testMocoImplicit       (Disabled -- requires CasADi)
  testMocoConstraints    (Disabled -- requires CasADi)
  testMocoControllers    (Disabled -- requires CasADi)
  testMocoAnalytic       (Disabled -- requires CasADi)
  testAnalysisPluginExample   (Disabled -- requires opensim-cmd, not built with BUILD_API_ONLY)
  testBodyDragExample_Example1 (Disabled -- same reason)
  testBodyDragExample_Example2 (Disabled -- same reason)
```

---

### Bug found during integration testing (fixed)

The static build (`BUILD_SHARED_LIBS=OFF`) initially failed to link two
plugin example targets, `exampleCoupledBushingForcePlugin` and
`testAnalysisPluginExample`:

```
/usr/bin/ld: libosimCommon.a(Component.cpp.o): relocation R_X86_64_TPOFF32
against `...derivativeName...' can not be used when making a shared object:
local-exec is incompatible with -shared
```

**Root cause:** these plugin targets are always built as `SHARED` libraries
(plugins must be `.so` to be loaded dynamically), regardless of
`BUILD_SHARED_LIBS`. They link against the static `osimCommon`,
`osimSimulation`, etc. libraries, which were not compiled with `-fPIC`
(`CMAKE_POSITION_INDEPENDENT_CODE` was never set for the main build, only for
the `dependencies/` superbuild). Most non-PIC code still links into a shared
object via text relocations, but the function-local `thread_local
std::string derivativeName` in `OpenSim/Common/Component.cpp` cannot: the
local-exec TLS model it is compiled under is a hard error in a shared
object, not just a PIC warning.

**Fix:** default `CMAKE_POSITION_INDEPENDENT_CODE` to `ON` in the top-level
`CMakeLists.txt` so static libraries remain link-compatible with the plugin
`.so` targets:

```cmake
if(NOT BUILD_SHARED_LIBS AND NOT DEFINED CMAKE_POSITION_INDEPENDENT_CODE)
    set(CMAKE_POSITION_INDEPENDENT_CODE ON)
endif()
```

After this fix, a clean static build/test run passes 586/586 targets built
and 100% tests passed (92/92), matching the shared build's results above.
