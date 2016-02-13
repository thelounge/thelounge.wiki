Canonical deployment method is [in the documentation](https://thelounge.github.io/docs/getting_started/install.html) but there are other platform-specific ways, some of them are easier to use than regular install, depending on your platform:

- Unofficial [YunoHost app](https://github.com/Kloadut/shout_ynh) ***Needs transfer from Shout to The Lounge (see [open issue](https://github.com/Kloadut/shout_ynh/issues/4))***
- [OpenShift PaaS recipe](https://github.com/Kornagan/openshift-shoutirc) ***Needs transfer from Shout to The Lounge***
- [Ansible role using Supervisor to keep Shout running](https://github.com/astorije/ansible-role-shout) ***Needs transfer from Shout to The Lounge (see [open issue](https://github.com/astorije/ansible-role-shout/issues/11))***
- [Bytesized Hosting](https://bytesized-hosting.com/) as an app for Shout. ***Make a request to switch to The Lounge***
- [The Lounge on Docker Hub](https://hub.docker.com/r/w7pea/docker-lounge/) `docker pull W7PEA/docker-lounge` 
- [ArchLinux AUR package](https://aur.archlinux.org/packages/thelounge/)
  The package provides both a system and a user service to allow you to run The Lounge as your liking. Simply build and install the AUR package, and start the service:
  * **[System](https://wiki.archlinux.org/index.php/Systemd):** `systemctl start thelounge.service`. The configuration is stored in `/etc/thelounge`and runs as `thelounge` user.
  * **[User](https://wiki.archlinux.org/index.php/Systemd/User):** `systemctl --user start thelounge.service`. The configuration is stored in your home directory in `~/.lounge`. 