# Welcome to the ShortLang Installation Guide

Follow these steps to set up your environment and start coding in ShortLang.

## Install from Releases

The recommended way to install and run ShortLang is through one of our available built-in [releases](https://github.com/ShortLang/ShortLang/releases). These releases contain the most stable versions and ensure easy installation.

To get started, follow these steps:

### 1. Download the Latest Release:
   - Visit the [ShortLang Releases Page](https://github.com/ShortLang/ShortLang/releases).
   - Download the latest stable release for your operating system (Windows, macOS, or Linux).

### 2. Installation:
   - Open the console within the installation directory.
   - Run the command:
     ```bash
     name.exe main.sl
     ```
     Replace `name.exe` with the actual executable file name, and `main.sl` with the name of your ShortLang script file.

## Installing from Source

If you prefer the most recent version of ShortLang or a release for your specific operating system doesn't exist, you can install from source. Follow these steps:

### 1. Install Rust:
   ShortLang is built using Rust, so you need to have Rust installed on your OS for this to work.

### 2. Clone the Repository:
   Open a terminal or command prompt and run the following command to clone the ShortLang repository:
   ```bash
   git clone https://github.com/ShortLang/ShortLang.git
   ```

### 3. Build and Install:
   - Navigate to the cloned repository directory.
   - Run the following command:
      ```bash
      cargo build --release
      ```
   - This command creates a new `releases` folder with an executable that you can use just like any other release.

   - Alternatively, you can also install the executable by running the following command:
      ```bash
      cargo install --git https://github.com/ShortLang/ShortLang
      ```