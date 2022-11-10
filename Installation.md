# Requirements

There are two basic requirements that you will need on any platform:
- Cargo (Rust compiler)
- Vulkan

Cargo can best be installed and managed through [Rustup](https://rustup.rs/).
You can download Vulkan for every major platform [here](https://vulkan.lunarg.com/sdk/home).

Note that Korangar requires Rust nightly to compile. If you need help configuring Rustup accordingly, please read [this stackoverflow issue](https://stackoverflow.com/questions/58226545/how-to-switch-between-rust-toolchains).

# OS-specific

### 🐧 Notes on Linux
On Linux you can likely install Vulkan through your package manager, which will make the installation a lot simpler.

### 🪟 Notes on Windows
On Windows you will need the following additional dependencies to be installed:
- Make
- Ninja
- Git
- Python3

I would highly recommend installing these through a package manager like `choco` or `scoop`, since it saves you a lot of manual configuration.

### 🍎 Notes on MacOS
_None_

# Compiling
You can compile Korangar by running:

```cargo build --release```

### 🪲 Debug tools

There are extensive tools for debugging implemented in the client. To enable them you can run:

```cargo build --release --features debug```

If you are on a Unix-like operating system, you might also want to enable these additional features for some nicer terminal output:

```cargo build --release --features "debug colors unicode"```

There is also a tool for debugging the packets sent between server and client. To enable it, simply change `debug` to `debug_network` as such:

```cargo build --release --features debug_network```

# Running

For information on how to use Korangar, please take a look at the wiki page called [[Running|Running]].
