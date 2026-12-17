<!--
module_id: build
author:   David Croft
email:    david.croft@warwick.ac.uk
version: 0.0.1

language: en
narrator: UK English Female

mode: Textbook

title: C++ build process
comment:  This module explains C++ build configuration, including compiler versions and flags, optimization, warnings, PlatformIO, dependencies, and debugging.
long_description: This module covers the Arduino sketch structure, hardware pin control, serial communication, blocking vs non-blocking code, and fundamental patterns for embedded programming.
estimated_time_in_minutes: -1

@learning_objectives  
- Configure builds for different C/C++ versions and compiler flags.
- Explain how optimization levels and compiler warnings affect a build.
- Configure PlatformIO environments and manage project dependencies.
- Use debugger controls, breakpoints, and inspection tools.
@end

@style
.flex-container {
    display: flex;
    flex-wrap: wrap; /* Allows the items to wrap as needed */
    align-items: stretch;
    gap: 20px; /* Adds both horizontal and vertical spacing between items */
}

.flex-child { 
    flex: 1;
    margin-right: 20px; /* Adds space between the columns */
}

@media (max-width: 600px) {
    .flex-child {
        flex: 100%; /* Makes the child divs take up the full width on slim devices */
        margin-right: 0; /* Removes the right margin */
    }
}
@end

@version_history 

Previous versions: 

@end

import: https://raw.githubusercontent.com/liaTemplates/AVR8js/main/README.md
import: https://raw.githubusercontent.com/dscroft/mermaid_template/refs/heads/master/README.md
import: https://raw.githubusercontent.com/dscroft/CodeRunner/master/README.md

import: ../assets/macros.md

-->

# C++ build process

@overview

# Compiler flags

So far on the module we have been content to take whatever default settings have been set.
But the behaviour of our compiler and therefore the resulting code can be significantly improved is we move away from the 'most generally convenient' defaults.

## C/C++ versions

One of the most commonly adjusted options is what version of C++ (or C) you are compiling for.
On this module we are assuming that you are using the GNU Compiler Collection (GCC) in either it's gcc or g++ incarnations.

<div class="learn-more">
@boxheader(Um actually...)

We are using the GNU Compiler Collection (GCC), which was originally stood for the GNU C Compiler.
Despite the fact that GCC contained multiple compilers not just a C one.

The command to use GCC to compile C code is `gcc`. 

`g++` is used to compile C++ code using GCC.
Or we can use `gcc -lstdc++` to compile C++. 

GCC also does fortran with `gfortran` but we are not touching that.

Just use `gcc` for C code and `g++` for C++.
</div>

There are a multiple different versions of both C and C++ which introduces a vast amount of additional functionality and language improvements over the years.
We are going to be focussing on *modern* C++, which means any version after C++11.
Although because we are working on embedded systems, we will need to be aware of *traditional* C++ methods.

To change your C++ version in g++ use the standard flag, e.g. `g++ -std=c++17`

```mermaid @mermaid
timeline TD
    title Timeline

    1969 : C development starts being developed alongside UNIX at Bell Labs 
    1978 : C. First published spec by Kernighan & Ritchie
    1979 : Stroustrup starts developing "C with Classes"
    1983 : C++ name adopted
    1985 : Stroustrup's "The C++ Programming Language" published
    1989 : C89 — ANSI C
         : First formal standard
    1990 : C90 — ISO C
         : ISO ratification of C89, functionally identical to C89
    1998 : C++98
         : First C++ ISO standard
    1999 : C99
         : Variables can be declared anywhere in a block, not just at the top
    2003 : C++03
         : Bug-fix revision of C++98
    2011 : C11 and C++11
         : Modern C++ starts here, major changes
    2014 : C++14
         : Refinement of C++11
    2017 : C17
         : Bug-fix revision of C11, no new language features
    2017 : C++17
         : Multiple quality of life improvements; structured bindings, CTAD
    2020 : C++20
         : Concepts, ranges, coroutines, modules, three-way comparison (<=>)l
    2023 : C23
         : bool/true/false as keywords, binary literals (0b...)
    2023 : C++23
         : Multiple quality of life improvements; std::print, std::expected
```


## Optimisation levels

Modern C++ compilers are remarkably capable. 

They analyse code and, depending on the optimisation settings, can simplify expressions, remove unnecessary work, inline functions, and transform loops into efficient machine instructions. 
The generated assembly can look quite different from the source, while still preserving the program's observable behaviour.

This is one reason to favour writing code that is clear and easy to understand. 
Express your intent directly and let the compiler take care of many low-level improvements. 

This works within reason; the compiler cannot fix a poor algorithm or unsuitable data structure, but there is no need to cram multiple actions into a single line.
Write for clarity, measure when performance matters, and manually optimise only when measurements justify it.

```cpp 
#include <iostream>

int main() 
{
  constexpr long long iterations = 100'000'000;
  long long total = 0;
  for( long long i = 0; i < iterations; ++i ) 
  {
    total += 42;
  }
  std::cout << total << std::endl;

  return 0;
}
```
@LIA.evalWithDebug(`["visible.h",["main.cpp","assets/timer.cpp"]]`, `g++ -O0 --std=c++17 main.cpp`, `./a.out`)

⬆ Compile with `-O0`.

```cpp duplicate.cpp
#include <iostream>

int main() 
{
  constexpr long long iterations = 100'000'000;
  long long total = 0;
  for( long long i = 0; i < iterations; ++i ) 
  {
    total += 42;
  }
  std::cout << total << std::endl;

  return 0;
}
```
@LIA.evalWithDebug(`["visible.h",["main.cpp","assets/timer.cpp"]]`, `g++ -O3 --std=c++17 main.cpp`, `./a.out`)
@hidecode("duplicate.cpp")

⬆ Compile with `-O3`

<script style="display: none">
// disable code editting for this slide
document.querySelectorAll('lia-editor').forEach(editor => {
    ace.edit(editor).setReadOnly(true);
});
</script>

<div class="good-task">
@boxheader(In the browser)

See the impact of compiler level optimisation on the runtime of the program.
</div>

<div class="good-task">
@boxheader(Question)

**Which statement about `-O0` and `-O3` is correct?**

[[X]] `-O0` generally gives the least optimisation and makes debugging easier.
[[ ]] `-O3` removes the need to understand the source code.
[[X]] `-O3` may transform or remove code while preserving the observable behaviour.
[[ ]] Both options always produce code with the same runtime and size.
***
`-O0` prioritises straightforward compilation and usually makes source-level debugging easier. `-O3` enables more aggressive optimisation, but the observable behaviour must remain consistent. Optimisation does not make algorithms or poor data structures efficient.
***
</div>

<div class="adv-task">
@boxheader(Learn more)

To explore how compiler optimisation level affects the assembly that a compiler produces, visit [Compiler Explorer (Godbolt)](https://godbolt.org/). 
Choose a compiler, compare options such as `-O0` and `-O3`, and watch the generated assembly change as you edit the code.
</div>


## Warnings

Compiler warnings can identify likely mistakes before they become bugs. GCC and compatible toolchains provide several useful warning groups:

- `-Wall` enables a broad set of common warnings. Despite its name, it does not enable every warning.
- `-Wextra` enables additional warnings that are not included in `-Wall`.
- `-Wpedantic` warns about uses of language extensions that do not conform to the selected ISO C or C++ standard. This is useful when portability or strict standard conformance matters.

These options report potential issues without changing the program's behavior, and a warning is not necessarily an error. Read warnings and address those that apply; avoid suppressing them without understanding the cause. The example below intentionally contains two mistakes: the `adjustment` parameter is unused, and the calculated `sum` is ignored. The compiler should warn about both, pointing out a possible logic error as well as an unused parameter. To enable the three options in a PlatformIO project, add them to the relevant environment's `build_flags` in `platformio.ini`:

```cpp 
#include <iostream>

int add( int left, int right, int adjustment ) 
{
  int sum = left + right;
  return left;
}

int main()
{
  std::cout << add(20, 22, 1) << std::endl;
}
```
@LIA.evalWithDebug(`["main.cpp"]`, `g++ -Wall -Wextra -Wpedantic main.cpp`, `./a.out`)

*Compiled with `-Wall -Wextra -Wpedantic`*

<div class="good-task">
@boxheader(In the browser)

Compile the example code with an without warnings, fix the code so that the warnings disappear.

**What else is noticeable about these warnings?**

<script input="submit" default="Answer">
"LIASCRIPT: They weren't all warnings. Or more accurately, we were being warned of an actual error in the code.\n\nThis is why it is a good idea to have warnings turned on. They can help catch errors early."
</script>
</div>

<div class="pass-task">
@boxheader(Question)

**Which GCC option enables a broad set of common compiler warnings?**

[( )] `-O3`
[(X)] `-Wall`
[( )] `-std=c++17`
***
`-Wall` enables a broad set of common warnings. 
***
</div>


# PlatformIO

We are using PlatformIO for the embedded development on this module.
PlatformIO uses an existing compiler such as GCC for compiling the code but then provides extra functionality for e.g. uploading that code to the MCU, debugging, serial monitoring etc.

PlatformIO projects are managed and configured from the `platformio.ini` in each project. 
PlatformIO reads it to determine which hardware and software toolchain to use, which libraries the project needs, and how to build, upload, and monitor the firmware. 

Each build configuration is called an **environment**. An environment specifies the target `platform` (the PlatformIO supported family of boards), the `board` (the specific board identifier known to PlatformIO), and the `framework` (the software framework, such as `arduino` or `espidf`). 
The board identifier determines board-specific settings such as the upload method and memory layout; it must match a board supported by the selected platform. 
The framework tells PlatformIO which core APIs and framework packages to use.

For example, a project for an Arduino Uno might include:

<section class="flex-container">
<div class="flex-child">
AVR example
===================
```ini
[env:uno]
platform = atmelavr
board = uno
framework = arduino
```
</div>
<div class="flex-child">
Renesas example
=====================
```ini
[env:uno_r4_wifi]
platform = renesas-ra
board = uno_r4_wifi
framework = arduino
```
</div>
</section>

The contents after the : in a `[env:NAME]` block are just a name. 
It does not affect the project configuration, so you can set it to whatever is meaningful to you.

The exact `platform`, `board`, and `framework` values depend on the target platform.

-----------------------------

<section class="flex-container">
<div class="flex-child">
Projects can define more than one environment to build the same source code for different boards or platforms. 
The shared `[env]` section provides defaults to all environments, while named sections such as `[env:uno]` and `[env:esp32]` select and configure each target. Settings in a specific environment override the default.
</div>
<div class="flex-child">
```ini
[env]
framework = arduino
monitor_speed = 115200

[env:uno]
platform = atmelavr
board = uno

[env:uno_r4_wifi]
platform = renesas-ra
board = uno_r4_wifi

[env:esp32]
platform = espressif32
board = esp32dev
monitor_speed = 9600
```
</div>
</section>

----------------

<div class="good-task">
@boxheader(Question)

**Select all statements that correctly describe PlatformIO environments.**

[[X]] An environment specifies a target platform and board.
[[X]] Settings in a named environment override shared `[env]` defaults.
[[ ]] Every environment must use the same framework.
[[X]] A project can build several environments for different boards.
***
Each environment defines the target configuration, including values such as `platform`, `board`, and `framework`. Named environments can override shared defaults, and the project can contain more than one target environment.
***
</div>

The ability to manage for multiple different boards is a distinct benefit for PlatformIO over the default Arduino IDE.
When developing a real system you may well find yourself working across a combination of development and final product boards.
Keeping everything in a single project is a substantial benefit for your workflow and version control.

<div class="important">
@boxheader(Important)

Pressing the build/upload/monitor buttons when you have multiple environments specified may not have the result you expect.

- Build for example will build for *each* environment.
- Upload will upload to the first environment.

To a specify an environment, either:

- Use the individual commands available in the PlatformIO side bar.
- Select the specific environment on the bottom bar.
  - Will say "Default" by default. Click and change.
- Set a `default_envs` option in your `[env]` block.
  - E.g. `default_envs = uno_r4_wifi`

![PlatformIO sidebar](media/side_bar.webp "PlatformIO sidebar")
</div>


## Dependencies

Most substantive projects use reusable libraries rather than implementing every feature themselves. 
Dependency management lets a project declare the libraries it needs so PlatformIO can resolve and install them during a build. 
Libraries can be managed for each project and environment, helping keep one project's requirements from interfering with another's.

The PlatformIO Registry is the most convenient option for including libraries.
You can search for libraries, read their documentation, and find the identifier that you are going to need to use in your `platformio.ini` file. 
You can search from the **Libraries** section of PlatformIO Home in VSCode or browse the [PlatformIO Registry](https://registry.platformio.org). 

If the library is *not* available via the registry, PlatformIO also supports dependencies from Git repositories and local or remote archives and folders.

Declare common libraries in `[env]` and libraries needed by only one target in that target's `[env:NAME]` section. A named environment that defines its own `lib_deps` overrides the common list.

For full details, read the [documentation](https://docs.platformio.org/en/latest/librarymanager/dependencies.html)

```ini
[env]
platform = atmelavr
board = uno
framework = arduino
lib_deps =
    adafruit/Adafruit GFX Library
    adafruit/Adafruit BusIO

[env:uno]

[env:uno_debug]
lib_deps =
    ${env.lib_deps}
    bblanchon/ArduinoJson @ ^6.19.4
```

<div class="warning">
@boxheader(Warning)

Prefer the registry's owner/name identifier to avoid ambiguity between libraries with similar names. 
Where practical, specify a version constraint so builds do not unexpectedly pick up incompatible updates.

Dependency choices also have security implications. Package ecosystems have seen compromised releases and malicious look-alike packages published under names that closely resemble trusted libraries.
Giving a precise name and version helps, but they do not guarantee that a dependency is trustworthy.
</div>

<div class="pass-task">
@boxheader(Question)

**Where should a library dependency be declared to use it in one PlatformIO environment only?**

[( )] In the `[platformio]` section
[(X)] In that environment's `[env:NAME]` section
[( )] In the library's source file
[( )] In a debugger breakpoint
***
Dependencies needed by every environment can be declared in `[env]`. Dependencies needed by only one target belong in that target's `[env:NAME]` section.
***
</div>


## Compiler flags

In PlatformIO, compiler options we discussed at the start are usually set with `build_flags` in `platformio.ini`. For example, to select a C++ standard and enable a compiler optimisation level:

```ini
[env]
build_flags =
     -std=gnu++17
     -O2
```

The `[env]` section supplies defaults to all environments in that project. An environment can set its own `build_flags` when it needs different options; take care that doing so may replace the shared list. To add to the common flags, use PlatformIO's configuration interpolation, for example:

```ini
[env]
build_flags =
     -std=gnu++17
     -O2

[env:uno]
build_flags = ${env.build_flags} 
     -Wall 
     -Wextra 
     -Wpedantic
```

To share defaults across **multiple projects**, put the common settings in a separate INI file, such as `~/platformio/shared.ini`. Then include that file from each project's `platformio.ini`:

```ini
[platformio]
extra_configs = /home/your-user/platformio/shared.ini
```

# Debugging

Embedded debugging can use several approaches. 
Start with observable behavior: check power and wiring, inspect compiler and upload messages, and log important values over a serial console. 
LEDs, GPIO signals can be measured with a logic analyzer or oscilloscope.

But all of these options observe the system from an external vantage.

Debugger
========

In simple terms, a debugger is like a pause button for a program. 
You can stop it, look at what it is doing, and move through its instructions one step at a time to find problems.

A source-level debugger adds breakpoints, single-stepping, and memory inspection tools.
It allows us to observe which line is running and the status of any variables.
But requires compatible hardware and software.

An external debug probe connects to a target's debug interface (such as SWD or JTAG) and to a computer, where a debugger can halt the processor and inspect its state. 
A probe may add cost, and setup can require wiring, drivers, and board-specific configuration. 
The microcontroller has to support that debug interface, not every board or chip supports source-level debugging.

AVR debugging
==============

For many classic AVR-based Arduino boards, a software stub such as [avr-stub](https://docs.platformio.org/en/stable/plus/debug-tools/avr-stub.html) can provide debugging over a serial connection without a dedicated hardware probe. 
It uses the AVR's serial connection to exchange debugger information.
So unfortunately it means that the same connection cannot simultaneously carry normal `Serial` output: both uses would compete for the same pins and data stream, and log text would interfere with the debugger protocol. 

It is however a useful tool for many Arduino boards.

Renasa-Ra debugging
===================

A significant factor in picking the **Arduino UNO R4 WiFi** as the platform for this module is that it provides an onboard debugging option via a built in CMSIS-DAP debug adapter.
For the Uno R4, all communication is handled via USB without affecting the `Serial` output.
This makes this board extremely easy to debug.


## PlatformIO debugging

So how do we actually use the debugger in PlatformIO and VSCode?
This is assuming that you are debugging an Uno R4 Wifi, if it's a different board then the steps will be similar but not identical.

1. Configure your project. We need to inform PlatformIO what debugger to use.
    - Add the following to your `platformio.ini` file.
    ```
    [env]
    build_type = debug
    debug_tool = cmsis-dap
    debug_init_break = tbreak setup
    ```
    - At a minimum you need `build_type = debug`.
    - We need `debug_tool = cmsis-dap` for the R4 Wifi but this will change for other boards.
    - I also recommend `debug_init_break = tbreak setup`, which automatically stops code when you get to the `setup()` function.
2. Make sure your Arduino is plugged in.
3. Open your source code and add a breakpoint.
    - Left click just to the left of the line numbers for one of your lines of code. ![](media/add_breakpoint.webp)
4. Run the debugger.
    - You have the 'Run and Debug` button in the Activity Bar on the left.
    - Or Ctrl+Shift+D.
    - Or Ctrl+Shift+P, '>Debug: Start Debugging'
    - Or F5.
5. It's going to take a second to start.
    - You should see the control bar when it's ready ![](media/controls.webp)
    - If it doesn't try replugging your Arduino board and running again.


<div class="learn-more">
@boxheader(Learn more)

Compiling code in debug mode does a number of things to the compiled code:

- Includes additional information for the debugger.
  - So that it knows which assembly instructions correspond to which lines of C++ code.
  - The human readable names of the variables, not just the memory locations.
- Probably disables code optimisation, i.e. `-O0`.
  - Can't step through you code line by line if the compiler has removed lines as unnecessary.

The end result is that debug mode code will generally be larger and run slower than release mode code.
This can cause problems, e.g. if your code uses timers or does heavy processing.

But on the other hand if you are debugging your code line by line it's because it isn't working at the moment, so frankly performance is the least of your concerns.
</div>


## Controlling the debugger

Once the debugger is up and running, we have various options stepping through our code.

- **Continue/Pause**, **Restart** and **Stop**.
  - Pretty self explanatory.
- **Step Over**
  - Runs the current line and pauses at the next line. 
  - If the line calls another function, the debugger runs that function without stopping inside it.
- **Step Into**
  - Runs the current line and, if it calls another function, pauses at the first line of that function so you can follow its execution.
- **Step Out**
  - Continues running until the current function returns, then pauses in the function that called it.

<div class="good-task">
@boxheader(Question)

**Which debugger action would you choose to run the rest of the current function and pause after it returns?**

[( )] Continue
[( )] Step Over
[( )] Step Into
[(X)] Step Out
***
Step Out continues until the current function returns and then pauses in the calling function.
***
</div>


## Inspecting in the debugger

To visualise what's happening in our code, in the Debug side bar we going to be mostly concerned with:

- 'Variables': Showing the current values of all active variables in our program.
  - We can even edit the values whilst the program is running/paused.
- 'Watch': These are any specific variables that we have stated we want to observe.
  - You can also write your own expressions in you want to view variables in different formats
- 'Call Stack': Shows the current call stack.
  - I.e. what is the currently running function and which function called the current function.
  - And which function called the calling function.
  - And which function called that function, etc etc etc.

<div class="good-task">
@boxheader(On the hardware)

Take one of your previous programs and configure the project for debugging.

Add at least one breakpoint.

Run the debugger and step through code line by line until you are confident in the controls.
</div>


### Conditional breakpoints

A normal breakpoint pauses every time execution reaches its line. 
A conditional breakpoint pauses only when a condition you specify evaluates to true. 
This is useful inside a loop or frequently called function when you want to inspect a particular case without repeatedly stopping and continuing.

To set one in VS Code, add a breakpoint by clicking beside the line number, then right-click its breakpoint marker and choose **Edit Breakpoint**. 
There are different types of conditional breakpoint, but let's focus on 'Expression' breakpoints.
These allow you to specify conditions using the variables in scope, for example `i == 10` to stop only on the 11th iteration of a for loop.

<div class="good-task">
@boxheader(On the hardware)

Take the following example code and configure a new project for debugging.

- Add in the missing sections.
- Add a conditional breakpoint on the `analogWrite` line to trigger when the code >50%.

```cpp
void loop()
{
  static int percentage = 0;

  // convert 0-100% to 0-255 power scale
  const int pwr = static_cast<int>(100.f/255.f * percentage)
  analogWrite(LED_BUILTIN, pwr);

  Serial.print(percentage++);
  Serial.println("%");

  delay(10);
}
```

<script input="submit" default="Hint">
"LIASCRIPT: You need to add the `setup()` function, set the `Serial` baud rate and set the `pinMode()` for `LED_BUILTIN`."
</script>

<script input="submit" default="Hint">
"LIASCRIPT: You need to add the debug and debugging lines to your `platformio.ini` file.
</script>

<script input="submit" default="Hint">
"LIASCRIPT: On the `analogWrite()` line set and 'Expression' breakpoint to 'percentage > 50'."
</script>
</div>

<div class="adv-task">
@boxheader(On the hardware)

Take your percentage code and clamp the pwr value so that it doesn't exceed 100%.

Add breakpoints so you can easily observe your code when it approaches 100% and confirm that it doesn't go over.
</div>


# CMake

CMake is a tool that describes how a C++ project should be built. 
It lets you record the project structure once in a `CMakeLists.txt` file, then generate build files for the compiler and platform you are using.

For a very small project, such as the example below, the equivalent manual command might be:

```mermaid @mermaid
treeView-beta
project/                ## Your project directory
├── include/
│   └── add_two_squared.h    ## Function prototypes
└─  src/
    ├── main.cpp
    └── add_two_squared.cpp  ## Function definitions
```

```bash Manual build command
g++ -std=c++17 src/main.cpp src/add_two_squared.cpp -Iinclude -o main
```

This works while the project is small, but the command becomes harder to manage as more files and options are added. 

- For example the [OpenCV library](https://github.com/opencv/opencv), which is commonly used in computer vision applications, consists of 2257 source files at time of writing.
  - No-one is manually compiling that correctly.

----------------------------------------

CMake allows use to specify what needs to be built and how, and to then trigger the whole process.
This means that we don't have to try to remember everything, and also:

- Builds only the files that have changed.
- Handles compiler and header/include paths consistently.
- Makes the project easier to move to another computer or operating system.
- Gives IDEs and build tools a standard description of targets and dependencies.


<div class="learn-more">
@boxheader(Learn more)

CMake is actually a meta-build system. 
Rather than building your code directly, it works with other build systems to generate the appropriate build files and commands for the tools available on your system.

For example, CMake can generate Makefiles for use with make on Linux, or Visual Studio project files for use with MSBuild on Windows. 
The generated build system then takes care of compiling and linking your code.

This does, admittedly, introduce several layers of abstraction between you and the actual compiler. 
However, it also means that CMake projects can adapt to the tools available on a particular system and, importantly, to different operating systems.

A well-written CMakeLists.txt should work just as well on a Linux system using GCC and Make as it does on a Windows system using MSVC and MSBuild, without needing to change the project configuration.
</div>


## CMakeLists.txt

A CMake project is identified by the presence of a `CMakeLists.txt` file.
This is the project configuration file, much like a `platformio.ini` file.

A CMake works based on **targets**. 
A target is a named item that CMake builds, such as a library or an executable. 

A minimal `CMakeLists.txt` for a project containing `main.cpp` and `add_two_squared.cpp` with headers in `include/`, looks like this:

```mermaid @mermaid
treeView-beta
project/                ## Your project directory
├── include/
│   └── add_two_squared.h    ## Function prototypes
├── src/
|   ├── main.cpp
│   └── add_two_squared.cpp  ## Function definitions
└── CMakeLists.txt      ## Project configuration file
```

```cmake CMakeLists.txt
cmake_minimum_required(VERSION 3.16)

project(MinimalDemo LANGUAGES CXX)


# compile the add_two_squared.cpp file
add_library(add_two_squared src/add_two_squared.cpp)

# specify that the .h files are in include/
target_include_directories(add_two_squared PUBLIC include)

# Set the C++ version we want, i.e. C++17
target_compile_features(add_two_squared PUBLIC cxx_std_17)


# make an executable called "main"
add_executable(main src/main.cpp)

# link the add_two_squared library to the main executable
target_link_libraries(main PRIVATE add_two_squared)
```

Here, `add_library()` creates the `add_two_squared` library target and `add_executable()` creates the `main` executable target. 
Commands such as `target_include_directories()` and `target_compile_features()` then set properties for those targets.

- The `project()` command names the project. We are also specifying that this is a C++ project.
- `add_library()` creates a library target from `src/add_two_squared.cpp` 
- `target_include_directories()` tells targets that use the library where to find its header files. 
    - `PUBLIC` also passes that include directory to targets that link to `add_two_squared`.
- `target_compile_features()` is requesting the C++ version that we want to use, in this case C++17.
- `add_executable()` creates the `main` executable target from `src/main.cpp`. 
- `target_link_libraries()` links `main` with `add_two_squared`. 
    - `main` automatically sees the PUBLIC directories from the `add_two_squared` target, i.e. `include/`.

<div class="good-task">
@boxheader(Question)

**Which CMake command creates an executable target?**

[( )] `add_library(main src/main.cpp)`
[(X)] `add_executable(main src/main.cpp)`
[( )] `target_compile_features(main PUBLIC cxx_std_17)`
[( )] `cmake_minimum_required(VERSION 3.16)`
***
`add_executable()` defines an executable target and lists the source files used to build it.
***
</div>

<div class="pass-task">
@boxheader(Question)

**What is the purpose of `target_link_libraries(main PRIVATE add_two_squared)`?**

[( )] It creates a header file for `main`.
[( )] It sets the C++ standard for `main`.
[(X)] It links the `add_two_squared` target into `main`.
[( )] It compiles `main.cpp` twice.
***
This command connects the `main` executable to the `add_two_squared` library target so CMake can provide the correct compilation and linking information.
***
</div>


### -Wall etc

CMake can add the same warning and optimisation levels that we covered previously. 
We use `target_compile_options()` to set options for individual targets. 
Or we can set the settings for all targets.

**Per target**

```cmake
target_compile_options(target_name PRIVATE -Wall -Wextra -Wpedantic -O3)
```

`target_compile_options()` applies the flags only to the named target.

**For all**

```cmake
add_compile_options(-Wall -Wextra -Wpedantic -O3)
```

`add_compile_options()` applies them to targets in the current directory and its subdirectories; put it before the `add_library()` and `add_executable()` commands so the targets inherit the directory options.

<div class="warning">
@boxheader(Warning)

Unfortunately available compiler options depend on the compiler that you are using.

GCC and Clang use `-Wall`, `-Wextra`, and `-Wpedantic`, while MSVC uses `/W4`. 

For us on this module we are using GCC always so we do not need to worry about this. 
But if you are developing for other system or a publicly available project then you many need to adapt your flags based on the installed compiler.

```cmake Adaptive CMake example
if(CMAKE_CXX_COMPILER_ID STREQUAL "MSVC")             # MSVC options
  target_compile_options(target_name PRIVATE /W4)
elseif(CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang")     # GCC/Clang options
  target_compile_options(target_name PRIVATE -Wall -Wextra -Wpedantic)
endif()
```
</div>


## Building with cmake

CMake uses a two-step process. 
First, it **configures** the project and finds the available compiler. 
These instructions are assuming that you are running cmake yourself.
As we will see, it is quite possible that cmake will be integrated into your IDE. 
In which case there will be a button for you to press instead.

```bash Configure step
cmake -S . -B build
```
Here, `-S .` is the source directory containing `CMakeLists.txt`, and `-B build` is the directory used for CMake's generated build files. 
Run this command once to configure the `build/` directory. 
CMake stores the build configuration there. 
If you change the compiler or other options, re-run it.

Then to build the project:

```bash Build step
cmake --build build
```

The result is normally an executable in the `build` directory which can then be run. E.g.:

<section class="flex-container">
<div class="flex-child">
**Unix/Linux/Mac/FreeBSD**

```bash
./build/main
```
</div>
<div class="flex-child">
**Windows**

```powershell
.\build\main.exe
```
</div>
</section>

The build command can be run whenever source files change.
The build command can be called repeatedly but on subsequent runs will identify which files have been changed and will only re-build those elements.

You do not *need* to write CMake files for this module, but using it will make your general purpose C/C++ development much easier.

<div class="learn-more">
@boxheader(Learn more)

For an example of real world CMake usage; ROS2 commonly uses CMake to compile C++ packages. 
A ROS2 C++ package contains a `CMakeLists.txt` file that describes the executable or library to build and which ROS2 dependencies it needs. 
The package is then built by the ROS2 workspace build tools, which run CMake and the C++ compiler.

To learn how a ROS2 C++ publisher and subscriber are created and built, look at the official ROS2 tutorials. E.g. the [ROS2 Jazzy C++ publisher and subscriber tutorial](https://docs.ros.org/en/jazzy/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Cpp-Publisher-And-Subscriber.html).
</div>


### C C++ Toolkit

On this module we use the **C C++ Toolkit** extension for general C++ development. 
It includes GCC and additional tools, and importantly it uses CMake to configure and build projects.

The Toolkit can create a ready-to-build CMake project for us. 
The default generated `CMakeLists.txt` contains more configuration than the minimal example from the previous section but it's the same tool. 
If you wanted you could replace the generated contents with your own.

1. Open VS Code.
2. Create a new C++ project:
    - Open the Command Palette (`Ctrl+Shift+P`).
    - Search for "C C++ Toolkit: Create New C++ Project".
3. Follow the instructions to select a base folder and name the project.
4. Open `main.cpp` and replace the generated code with your program.
5. Build the project:
    - Click the green **Build** button at the bottom of VSCode.
6. Run the project:
    - Click the green **Run** button at the bottom of VSCode.
    - Or simply run the .exe file that was generated.
    
If you want to expand your project you just add the additional `add_library()` or `target_include_directories()` commands as needed.

<div class="good-task">
@boxheader(On your machine)

Set up a new C++ project in VScode and compile the add_two_squared example from the previous section.

<script input="submit" default="Hint">
"LIASCRIPT:  You will need to place the .h and .cpp files in the correct folders."
</script>

<script input="submit" default="Hint">
"LIASCRIPT: You will need to adjust the CMakeLists.txt file to compile add_two_squared.cpp as a library."
</script>
</div>

<div class="learn-more">
@boxheader(Learn more)

These materials barely touch the capabilities of cmake. 
In particular it's abilities when it comes to managing dependencies.

CMake is particuarly effective at locating and utilising external libraries with your code. 
Either by finding existing installations on your system, or by downloading and building the code itself.

If you want to explore further then have a look at the official [CMake Getting Started guide](https://cmake.org/getting-started/).
</div>

# Recap

@recap
