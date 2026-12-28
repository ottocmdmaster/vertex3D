# Vertex 3D – instalační soubory / install files

Tato větev se **generuje automaticky** (GitHub Actions, workflow `build` ve větvi `windows-app`) a obsahuje vždy jediný commit s čerstvě sestavenými balíčky. Zdrojový kód je ve větvích `main` / `ios-app` (macOS), `linux-app`, `windows-app`.
*This branch is generated automatically by GitHub Actions and holds freshly built packages in a single commit.*

| Soubor | Systém | Poznámka |
|---|---|---|
| `Vertex3D-setup.exe` | Windows 10/11 | instalátor (bez práv správce); sestaveno a kouřově otestováno na Windows runneru |
| `Vertex3D-windows.zip` | Windows 10/11 | přenosná verze, rozbal a spusť `Vertex3D.exe` |
| `cad3d_1.0_all.deb` | Debian / Ubuntu | `sudo apt install ./cad3d_1.0_all.deb` (stáhne závislosti z internetu) |
| `Vertex3D-linux.tar.gz` | Linux | zdroje + instalátor bez sudo: `./install-linux.sh` |
| `Vertex3D-macOS.zip` | macOS 13+ (Apple Silicon) | podepsáno jen ad-hoc |

Soubory jsou nepodepsané: Windows SmartScreen zobrazí varování (*Další informace → Přesto spustit*), na macOS otevři přes pravé tlačítko → *Otevřít*.

Panel s Claude vyžaduje nainstalovaný a přihlášený [Claude Code](https://claude.ai/code) (`claude` v `PATH`).

## Linux bez .deb
```sh
tar xzf Vertex3D-linux.tar.gz && cd Vertex3D-linux
./install-linux.sh     # příkaz `cad3d` + položka v menu;  nebo jen ./run.sh bez instalace
```

# Instalace přes apt a brew

Repozitář je veřejný, takže stahování nepotřebuje žádné přihlášení ani token. Hotové balíčky vždy čerstvě sestavuje GitHub Actions do větve `install-files`.

### apt (Debian / Ubuntu)

```sh
curl -Lo cad3d.deb https://github.com/ottocmdmaster/vertex3D/raw/install-files/cad3d_1.0_all.deb
sudo apt install ./cad3d.deb      # apt sám doinstaluje závislosti (python3-venv, …)
cad3d                             # spuštění (nebo z menu aplikací)
```

Při instalaci si balíček sám vytvoří virtuální prostředí v `/opt/cad3d` a stáhne PySide6, manifold3d a numpy, takže potřebuje internet. Aktualizace: stáhni nový `.deb` a spusť `sudo apt install ./cad3d.deb` znovu. Odinstalace: `sudo apt remove cad3d`.

Skutečný apt repozitář (`apt install cad3d` bez stahování souboru) zatím není, jen tento přímý odkaz na `.deb`.

### brew (macOS)

```sh
brew tap ottocmdmaster/apps https://github.com/ottocmdmaster/homebrew_apps.git
brew trust ottocmdmaster/apps                       # Homebrew 7 vyžaduje důvěru k cizímu tapu
brew install --cask ottocmdmaster/apps/vertex3d     # nainstaluje Vertex3D.app do Aplikací
```

Nepotřebuješ SSH klíč ani token (tap se klonuje přes HTTPS). Aktualizace: `brew update && brew upgrade --cask vertex3d`. Odinstalace: `brew uninstall --cask vertex3d` (s `--zap` smaže i `~/.vertex3d`).


# Install with apt and brew

The repository is public, so downloading needs no login or token. GitHub Actions rebuilds the packages into the `install-files` branch on every build.

### apt (Debian / Ubuntu)

```sh
curl -Lo cad3d.deb https://github.com/ottocmdmaster/vertex3D/raw/install-files/cad3d_1.0_all.deb
sudo apt install ./cad3d.deb      # apt pulls in the dependencies itself (python3-venv, …)
cad3d                             # run it (or from the applications menu)
```

On install the package creates a virtual environment in `/opt/cad3d` and downloads PySide6, manifold3d and numpy, so it needs internet access. To update, download the new `.deb` and run `sudo apt install ./cad3d.deb` again. To remove: `sudo apt remove cad3d`.

There is no real apt repository yet (`apt install cad3d` without downloading a file), only this direct link to the `.deb`.

### brew (macOS)

```sh
brew tap ottocmdmaster/apps https://github.com/ottocmdmaster/homebrew_apps.git
brew trust ottocmdmaster/apps                       # Homebrew 7 asks you to trust third-party taps
brew install --cask ottocmdmaster/apps/vertex3d     # installs Vertex3D.app into Applications
```

You need neither an SSH key nor a token (the tap is cloned over HTTPS). To update: `brew update && brew upgrade --cask vertex3d`. To remove: `brew uninstall --cask vertex3d` (add `--zap` to also delete `~/.vertex3d`).
