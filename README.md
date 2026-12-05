# CoD4x Server

[![build](https://github.com/K-Faktor/CoD4x_Server/actions/workflows/build.yml/badge.svg)](https://github.com/K-Faktor/CoD4x_Server/actions/workflows/build.yml)

<p align="center">
  <img src="assets/github/banner.png?raw=true" />
</p>

---

## 📦 Сборка

**🐧 Linux** — установите зависимости:

| Дистрибутив | Команда |
|---|---|
| **RHEL / CentOS / Rocky Linux (32-bit)** | `sudo yum install -y glibc-devel glibc-devel.i686 libgcc.i686 libstdc++-devel.i686 nasm` |
| **Debian / Ubuntu (32-bit)** | `sudo apt install nasm make git` |
| **Debian / Ubuntu (64-bit)** | `sudo dpkg --add-architecture i386`<br>`sudo apt-get update`<br>`sudo apt-get install nasm:i386 make gcc-multilib g++-multilib git` |
| **openSUSE (32-bit)** | `sudo zypper install nasm gcc-32bit gcc-c++-32bit` |
| **Arch Linux (64-bit)** | `sudo pacman -S nasm gcc lib32-gcc-libs make` |

Соберите сервер: `make` → бинарник появится в папке `/bin/`.

**🪟 Windows** — требуемые инструменты: [NASM](http://www.nasm.us/pub/nasm/releasebuilds/?C=M;O=D) и [MinGW](https://downloads.sourceforge.net/mingw-w64/i686-8.1.0-release-posix-dwarf-rt_v6-rev0.7z) (`gcc` и `mingw32-make`). Соберите сервер: `mingw32-make` → бинарник появится в папке `/bin/`.

---

## 📚 Полезные ссылки

- 💬 [Форумы](https://cod4x.ovh)
- 🌐 [Masterserver](http://cod4master.cod4x.ovh/)
- 📖 [Wiki: настройка сервера](https://github.com/callofduty4x/CoD4x_Server/wiki/Server-setup)
- 🚫 [Баны и изменения в 15.9+](https://github.com/callofduty4x/CoD4x_Server/wiki/Banlists-in-version-15.9--and-other-changes)
- 🎮 [CoD4x_Client_pub](https://github.com/callofduty4x/CoD4x_Client_pub)

---

## 📄 Лицензия

Проект распространяется под лицензией **AGPL3** — см. [License.md](./License.md).