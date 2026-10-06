# Install Prerequisites

[Versión en español](04-Instalar-Requisitos-Previos-es)

## 1. Install system packages

On Pop!_OS or Ubuntu, the packages used directly by the environment can be installed with:

```sh
sudo apt update
sudo apt install -y direnv git openssh-client openjdk-17-jdk
```

Package names may differ on other Linux distributions. Verify them rather than copying the command unchanged.

```sh
direnv version
git --version
ssh -V
/usr/lib/jvm/java-17-openjdk-amd64/bin/java -version
```

On macOS with Homebrew:

```sh
brew install direnv git openjdk@17
/usr/libexec/java_home -V
```

If Homebrew reports that the JDK must be registered with macOS, follow the caveat printed by `brew info openjdk@17` before activating the environment.

## 2. Enable `direnv`

For Zsh:

```sh
echo 'eval "$(direnv hook zsh)"' >> ~/.zshrc
exec zsh
```

For Bash:

```sh
echo 'eval "$(direnv hook bash)"' >> ~/.bashrc
exec bash
```

Confirm that the hook is active:

```sh
direnv status
```

## 3. Configure Git identity

This is required before creating commits:

```sh
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

## 4. Prepare GitHub access

HTTPS works for public cloning. A fork contribution workflow also needs credentials for pushes. If using SSH, verify it independently:

```sh
ssh -T git@github.com
```

GitHub normally returns a non-zero shell status even after successful authentication because it does not provide shell access; inspect the message.

## 5. Obtain Eclipse

Download a compatible Eclipse distribution from the official Eclipse project and extract it later into `iDempiere14/eclipse/`. The current `.envrc` does not pin a release or install Eclipse. The expected executable is platform-specific:

```text
Linux: iDempiere14/eclipse/eclipse
macOS: iDempiere14/eclipse/Eclipse.app/Contents/MacOS/eclipse
```

> **Important**
> A global Maven installation is not a prerequisite. iDempiere 14 uses the Maven Wrapper from the cloned project.

Continue with [Create and Activate the Environment](05-Create-and-Activate-the-Environment).
