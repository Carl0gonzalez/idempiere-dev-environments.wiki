# Instalar requisitos previos

[English version](04-Install-Prerequisites)

## Paquetes del sistema

En Pop!_OS o Ubuntu:

```sh
sudo apt update
sudo apt install -y direnv git openssh-client openjdk-17-jdk
```

En otras distribuciones confirme los nombres. Verifique con `direnv version`, `git --version`, `ssh -V` y `java -version`.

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

Si usará SSH, verifique `ssh -T git@github.com`. Descargue Eclipse desde su proyecto oficial y prepárelo para que exista `iDempiere13/eclipse/eclipse`. No instale Maven global para este entorno: se usa el Wrapper del clon.
