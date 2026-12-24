# Java 25+ Installation Guide

This guide covers how to install Java 25 (or greater) on macOS, Windows, and Linux, along with setting up the `JAVA_HOME` environment variable.

## Table of Contents
- [macOS Installation](#macos-installation)
- [Windows Installation](#windows-installation)
- [Linux Installation](#linux-installation)
- [Setting up JAVA_HOME](#setting-up-java_home)
- [Verifying Installation](#verifying-installation)

---

## macOS Installation

### Using Homebrew (Recommended)

1. **Update Homebrew:**
   ```bash
   brew update
   ```

2. **Install OpenJDK 25:**
   ```bash
   brew install openjdk@25
   ```

3. **Create symlink (if needed - example below):**
   ```bash
   sudo ln -sfn $(brew --prefix openjdk@25)/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk-25.jdk
   ```

### Alternative: Manual Installation

1. Download the macOS `.dmg` installer from:
   - [Oracle JDK](https://www.oracle.com/java/technologies/downloads/)
   - [Adoptium (Eclipse Temurin)](https://adoptium.net/)

2. Run the installer and follow the prompts.

---

## Windows Installation

### Using the Installer (Recommended)

1. **Download the installer:**
   - Visit [Oracle JDK Downloads](https://www.oracle.com/java/technologies/downloads/#java25) or [Adoptium](https://adoptium.net/)
   - Download the Windows `.msi` or `.exe` installer for Java 25

2. **Run the installer:**
   - Double-click the downloaded file
   - Follow the installation wizard
   - Note the installation path (typically `C:\Program Files\Java\jdk-25`)

3. **Continue to [Setting up JAVA_HOME on Windows](#windows)**

### Using ZIP Archive

1. Download the ZIP version of JDK 25
2. Extract to a directory (e.g., `C:\Java\jdk-25`)
3. Continue to [Setting up JAVA_HOME on Windows](#windows)

---

## Linux Installation

### Debian/Ubuntu

```bash
# Update package lists
sudo apt update

# Install OpenJDK 25
sudo apt install openjdk-25-jdk

# Verify installation
java -version
```

### Red Hat/CentOS/Fedora

```bash
# Install OpenJDK 25
sudo yum install java-25-openjdk-devel

# Or for newer versions:
sudo dnf install java-25-openjdk-devel
```

### Arch Linux

```bash
# Install OpenJDK 25
sudo pacman -S jdk25-openjdk
```

### Manual Installation (All Linux Distributions)

1. **Download the tar.gz archive:**
   ```bash
   wget https://download.oracle.com/java/25/latest/jdk-25_linux-x64_bin.tar.gz
   ```

2. **Extract to /opt:**
   ```bash
   sudo mkdir -p /opt/java
   sudo tar -xzf jdk-25_linux-x64_bin.tar.gz -C /opt/java
   ```

3. **Continue to [Setting up JAVA_HOME on Linux](#linux)**

---

## Setting up JAVA_HOME

### macOS

1. **Find your Java installation path:**
   ```bash
   /usr/libexec/java_home -v 25
   ```

2. **Add to your shell profile** (`.zshrc` for Zsh or `.bash_profile` for Bash):
   ```bash
   # Open your profile
   nano ~/.zshrc

   # Add these lines:
   export JAVA_HOME=$(/usr/libexec/java_home -v 25)
   export PATH="$JAVA_HOME/bin: $PATH"
   ```

3. **Reload your profile:**
   ```bash
   source ~/.zshrc
   ```

### Windows

1. **Open Environment Variables:**
   - Right-click on "This PC" or "My Computer"
   - Select "Properties"
   - Click "Advanced system settings"
   - Click "Environment Variables"

2. **Create JAVA_HOME variable:**
   - Under "System variables", click "New"
   - Variable name: `JAVA_HOME`
   - Variable value: `C:\Program Files\Java\jdk-25` (adjust to your installation path)
   - Click "OK"

3. **Update PATH variable:**
   - Find "Path" under "System variables"
   - Click "Edit"
   - Click "New"
   - Add:  `%JAVA_HOME%\bin`
   - Click "OK" on all dialogs

4. **Restart Command Prompt or PowerShell** for changes to take effect

### Linux

1. **Add to your shell profile** (`.bashrc`, `.bash_profile`, or `.zshrc`):
   ```bash
   # Open your profile
   nano ~/. bashrc

   # Add these lines (adjust path if using manual installation):
   export JAVA_HOME=/usr/lib/jvm/java-25-openjdk-amd64
   export PATH=$JAVA_HOME/bin: $PATH
   ```

   For manual installation in `/opt`:
   ```bash
   export JAVA_HOME=/opt/java/jdk-25
   export PATH=$JAVA_HOME/bin:$PATH
   ```

2. **Reload your profile:**
   ```bash
   source ~/.bashrc
   ```

---

## Verifying Installation

After installation and setting up `JAVA_HOME`, verify everything is working:

```bash
# Check Java version
java -version

# Check Java compiler version
javac -version

# Verify JAVA_HOME is set
echo $JAVA_HOME    # macOS/Linux
echo %JAVA_HOME%   # Windows (CMD)
echo $env:JAVA_HOME # Windows (PowerShell)
```

**Expected output:**
```
openjdk version "25.0.x" 2025-xx-xx
OpenJDK Runtime Environment (build 25.0.x+xx)
OpenJDK 64-Bit Server VM (build 25.0.x+xx, mixed mode, sharing)
```

---

## Managing Multiple Java Versions

### Using SDKMAN!  (macOS/Linux)

```bash
# Install SDKMAN!
curl -s "https://get.sdkman.io" | bash

# Install Java 25
sdk install java 25-open

# Switch between versions
sdk use java 25-open
```

### Using jEnv (macOS/Linux)

```bash
# Install jEnv
brew install jenv

# Add Java version
jenv add $(/usr/libexec/java_home -v 25)

# Set global version
jenv global 25
```

---

## Troubleshooting

### "java: command not found"
- Ensure `JAVA_HOME/bin` is in your PATH
- Restart your terminal or IDE

### JAVA_HOME not recognized
- Check for typos in environment variable names
- Ensure you've restarted your terminal/command prompt
- On Windows, verify you edited "System variables" not "User variables"

### Multiple Java versions conflict
- Use version management tools (SDKMAN!, jEnv)
- Ensure your PATH prioritizes the correct Java installation

---

## Why Set JAVA_HOME?

The `JAVA_HOME` environment variable is essential because: 

1. **Build Tools:** Maven, Gradle, and Ant use `JAVA_HOME` to locate the JDK
2. **IDEs:** IntelliJ IDEA, Eclipse, and VS Code rely on it for project configuration
3. **Application Servers:** Tomcat, WildFly, and other servers need it to run
4. **Scripts:** Many shell scripts and batch files reference `JAVA_HOME`
5. **Consistency:** Provides a single source of truth for Java location across all tools

---

## Additional Resources

- [Oracle JDK Documentation](https://docs.oracle.com/en/java/javase/25/)
- [OpenJDK Installation Guide](https://openjdk.org/install/)
- [Adoptium (Eclipse Temurin)](https://adoptium.net/)
- [SDKMAN!](https://sdkman.io/)