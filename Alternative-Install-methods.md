Canonical deployment method is [in the documentation](https://thelounge.github.io/docs/getting_started/install.html) but there are other platform-specific ways, some of them are easier to use than regular install, depending on your platform:

- [OpenShift Online recipe](https://github.com/pacbard/openshift-thelounge) for the Lounge.
- [Ansible role using Supervisor to keep The Lounge running](https://github.com/astorije/ansible-lounge)
- [Automated Install via PlexGuide - Ansible & Docker](https://github.com/thelounge/thelounge/wiki/Install-TheLounge-via-PlexGuide-(Ubuntu))
- [Bytesized Hosting](https://bytesized-hosting.com/) has an app for The Lounge.
- [The Lounge on Docker Hub](https://hub.docker.com/r/thelounge/lounge/) `docker pull thelounge/lounge` 
- [ArchLinux AUR package](https://aur.archlinux.org/packages/thelounge/)
  The package provides both a system and a user service to allow you to run The Lounge as your liking. Simply build and install the AUR package, and start the service:
  - **[System](https://wiki.archlinux.org/index.php/Systemd):** `systemctl start thelounge.service`. The configuration is stored in `/etc/thelounge`and runs as `thelounge` user.
  - **[User](https://wiki.archlinux.org/index.php/Systemd/User):** `systemctl --user start thelounge.service`. The configuration is stored in your home directory in `~/.lounge`.
- [Cozy](https://cozy.io/en/) has an app for The Lounge
- [Cloudron](https://cloudron.io/) has The Lounge on its app store ([Source](https://git.cloudron.io/cloudron/thelounge-app), [Demo](https://my-demo.cloudron.me)).
- [linuxserver.io](https://hub.docker.com/r/lsioarmhf/thelounge/) provides ARMHF docker images
- [![Install The Lounge with YunoHost](https://install-app.yunohost.org/install-with-yunohost.png)](https://install-app.yunohost.org/?app=thelounge)