# Instalar requisitos previos

[English version](04-Install-Prerequisites)

## Paquetes del sistema

En Pop!_OS o Ubuntu:

```sh
sudo apt update
sudo apt install -y direnv git openssh-client openjdk-17-jdk
```

En otras distribuciones confirme los nombres. Verifique con `direnv version`, `git --version`, `ssh -V` y `java -version`.

En macOS con Homebrew:

```sh
brew install direnv git openjdk@17
/usr/libexec/java_home -V
```

Si Homebrew indica que debe registrar el JDK en macOS, siga la nota mostrada por `brew info openjdk@17` antes de activar el entorno.

## Hook de `direnv`

Zsh:

```sh
echo 'eval "$(direnv hook zsh)"' >> ~/.zshrc
exec zsh
```

Bash:

```sh
echo 'eval "$(direnv hook bash)"' >> ~/.bashrc
exec bash
```

Configure también la identidad Git antes de confirmar cambios:

```sh
git config --global user.name "Su Nombre"
git config --global user.email "usted@example.com"
```

Si usará SSH, verifique `ssh -T git@github.com`. Descargue Eclipse desde su proyecto oficial. El ejecutable debe quedar en `iDempiere14/eclipse/eclipse` en Linux o `iDempiere14/eclipse/Eclipse.app/Contents/MacOS/eclipse` en macOS. No instale Maven global para este entorno: se usa el Wrapper del clon.
