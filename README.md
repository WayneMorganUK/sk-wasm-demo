# 🦀 SvelteKit Rust WASM Demo

A comprehensive demonstration project showcasing the seamless integration of **Rust-based WebAssembly (WASM)** modules into a modern **SvelteKit** application. This repository serves as both a learning resource and a practical template for building high-performance web applications that leverage Rust's speed and safety alongside SvelteKit's elegant developer experience.

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Prerequisites](#-prerequisites)
- [Project Setup](#-project-setup)
  - [Step 1: Create SvelteKit Project](#step-1-create-sveltekit-project)
  - [Step 2: Create Rust WASM Project](#step-2-create-rust-wasm-project)
  - [Step 3: Configure Rust for WebAssembly](#step-3-configure-rust-for-webassembly)
  - [Step 4: Build the WASM Module](#step-4-build-the-wasm-module)
  - [Step 5: Configure Vite](#step-5-configure-vite)
  - [Step 6: Integrate WASM into SvelteKit](#step-6-integrate-wasm-into-sveltekit)
- [Architecture](#-architecture)
- [Next Steps](#-next-steps)

---

## 🎯 Overview

This project demonstrates the powerful combination of:

- **SvelteKit**: A modern, full-stack framework for building web applications with excellent developer experience
- **Rust**: A systems programming language focused on safety, speed, and concurrency
- **WebAssembly (WASM)**: A binary instruction format that enables near-native performance in web browsers

By combining these technologies, you can write performance-critical code in Rust, compile it to WebAssembly, and seamlessly integrate it into your SvelteKit application. This approach is ideal for:

- Computationally intensive operations
- Image/video processing
- Cryptographic functions
- Game engines
- Scientific calculations
- Any scenario where native performance is desired in the browser

---

## 🛠️ Prerequisites

Before you begin, ensure you have the following tools installed on your system:

### Required Tools

*   **[Node.js](https://nodejs.org/en/)** - JavaScript runtime (includes npm)
    - Recommended version: 18.x or later
    - Verify installation: `node --version`

*   **[pnpm](https://pnpm.io/installation)** - Fast, disk space efficient package manager
    - Alternative: You can use npm or yarn if preferred
    - Verify installation: `pnpm --version`

*   **[Rust](https://www.rust-lang.org/tools/install)** - The Rust programming language
    - Includes `cargo` (Rust package manager) and `rustup` (Rust toolchain installer)
    - Verify installation: `rustc --version` and `cargo --version`

*   **[wasm-pack](https://rustwasm.github.io/wasm-pack/installer/)** - Tool for building Rust-generated WebAssembly packages
    - Verify installation: `wasm-pack --version`

### Installation Tips

If you haven't installed these tools yet:

1. **Node.js**: Download from the official website or use a version manager like `nvm`
2. **pnpm**: Run `npm install -g pnpm` after installing Node.js
3. **Rust**: Use rustup with `curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh`
4. **wasm-pack**: Run `cargo install wasm-pack`

---

## 🚀 Project Setup

Follow these steps carefully to set up your SvelteKit + Rust WASM project from scratch.

### Step 1: Create SvelteKit Project

First, we'll create a new SvelteKit project using the official SvelteKit scaffolding tool:

```sh
pnpx sv create sveltekit-rust-wasm
cd sveltekit-rust-wasm
```

**What this does:**
- Creates a new SvelteKit project with the name `sveltekit-rust-wasm`
- Sets up the basic project structure with routes, configuration, and dependencies
- Navigates into the newly created project directory

> **Note**: You'll be prompted to choose your preferences (TypeScript, ESLint, etc.). Choose options that fit your needs.

---

### Step 2: Create Rust WASM Project

Next, we'll create a Rust library project that will be compiled to WebAssembly:

```sh
cargo new --lib rust-wasm-project
```

**What this does:**
- Creates a new Rust library project (not a binary executable)
- Generates a `Cargo.toml` configuration file
- Creates a `src/lib.rs` file for your Rust code
- The `--lib` flag is crucial as we're creating a library to be imported, not a standalone program

---

### Step 3: Configure Rust for WebAssembly

Now we need to configure the Rust project to output WebAssembly. Open the `Cargo.toml` file in your Rust project and add the following configuration:

```toml
[lib]
crate-type = ["cdylib", "rlib"]
```

**What this configuration means:**
- `cdylib`: Creates a C-compatible dynamic library, which is required for WebAssembly compilation
- `rlib`: Creates a Rust library for use by other Rust code (useful for testing and development)

Next, add the `wasm-bindgen` dependency, which provides the glue code between Rust and JavaScript:

```sh
cd rust-wasm-project
cargo add wasm-bindgen
```

**About wasm-bindgen:**
- It facilitates high-level interactions between Rust and JavaScript
- Allows you to export Rust functions to JavaScript
- Enables importing JavaScript functions into Rust
- Handles type conversions automatically

---

### Step 4: Build the WASM Module

Now we're ready to compile our Rust code to WebAssembly:

```sh
wasm-pack build --target web
```

**What this does:**
- Compiles your Rust code to WebAssembly
- Generates JavaScript bindings in the `pkg` directory
- Creates TypeScript type definitions for better IDE support
- Optimizes the WASM binary for size
- The `--target web` flag ensures the output is compatible with ES modules

**Output:** After running this command, you'll find a `pkg` directory containing:
- `*.wasm` - The compiled WebAssembly binary
- `*.js` - JavaScript wrapper functions
- `*.d.ts` - TypeScript type definitions
- `package.json` - Package metadata

---

### Step 5: Configure Vite

SvelteKit uses Vite as its build tool. We need to configure Vite to allow access to the Rust WASM package files. Update your `vite.config.js` file:

```js
import { defineConfig } from 'vite';

export default defineConfig({
	plugins: [sveltekit()],
	server: {
		fs: {
			allow: ['./rustlib/pkg']
		}
	}
});
```

**What this configuration does:**
- `server.fs.allow`: Tells Vite's development server to allow serving files from the specified directory
- This is necessary because the WASM package is outside the normal SvelteKit source directory
- Without this, Vite would block access to the `rustlib/pkg` files for security reasons

> **Important**: Make sure the path `'./rustlib/pkg'` matches the actual location of your Rust project's compiled output.

---

### Step 6: Integrate WASM into SvelteKit

Finally, let's use our Rust WASM module in a SvelteKit page. Update your `+page.svelte` file:

```svelte
<script lang="ts">
	import init, { greet } from '../../rustlib/pkg';
</script>

<h1>Welcome to SvelteKit</h1>
<div>Is Rust ans WASM working?</div>

{#await init()}
	<p>Loading...</p>
{:then}
	<p>{greet('Wayne')}</p>
{:catch error}
	<p>Error: {error.message}</p>
{/await}
```

**How this works:**

1. **Importing WASM**: 
   - `init` - An async function that initializes the WASM module
   - `greet` - Your Rust function exposed to JavaScript (example function)

2. **Async Initialization**:
   - WASM modules must be initialized asynchronously
   - We use Svelte's `{#await}` block to handle the initialization promise
   - Shows "Loading..." while the WASM module is being fetched and initialized

3. **Using Rust Functions**:
   - Once initialized, we can call the `greet` function from Rust
   - The function is called with `'Wayne'` as a parameter
   - The result is displayed in the paragraph

4. **Error Handling**:
   - The `{:catch}` block handles any errors during initialization
   - Provides feedback if something goes wrong

---

## 🏗️ Architecture

### Project Structure

```
sveltekit-rust-wasm/
├── rust-wasm-project/          # Rust WASM module
│   ├── src/
│   │   └── lib.rs              # Rust source code
│   ├── pkg/                    # Generated WASM output (after build)
│   │   ├── *.wasm
│   │   ├── *.js
│   │   └── *.d.ts
│   └── Cargo.toml              # Rust dependencies and config
├── src/
│   └── routes/
│       └── +page.svelte        # SvelteKit page using WASM
├── vite.config.js              # Vite configuration
└── package.json                # Node.js dependencies
```

### How It Works

1. **Development**: You write Rust code in `rust-wasm-project/src/lib.rs`
2. **Compilation**: `wasm-pack` compiles Rust → WebAssembly + JavaScript bindings
3. **Integration**: SvelteKit imports the generated JavaScript module
4. **Runtime**: The browser loads and executes the WASM module
5. **Interaction**: JavaScript/Svelte can call Rust functions seamlessly

---

## 🎓 Next Steps

Now that you have the basic setup working, consider exploring:

### Expanding Functionality
- Add more complex Rust functions (calculations, data processing, etc.)
- Implement two-way communication between Rust and JavaScript
- Use Rust structs and enums in your WASM module

### Performance Optimization
- Profile your WASM code to identify bottlenecks
- Optimize WASM binary size with `wasm-opt`
- Implement lazy loading for WASM modules

### Advanced Topics
- Share memory between JavaScript and Rust using `wasm-bindgen`
- Use `web-sys` to interact with browser APIs from Rust
- Implement multi-threading with Web Workers and WASM

### Resources
- [Rust and WebAssembly Book](https://rustwasm.github.io/docs/book/)
- [wasm-bindgen Guide](https://rustwasm.github.io/wasm-bindgen/)
- [SvelteKit Documentation](https://kit.svelte.dev/docs)

---

## 📝 License

This demo project is licensed under the MIT License.

---

**Happy coding! 🚀** Enjoy the power of Rust in your SvelteKit applications!
# sk-wasm-demo
# sk-wasm-demo
