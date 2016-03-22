Canonical deployment method is [in the documentation](https://thelounge.github.io/docs/getting_started/install.html) but there are other platform-specific ways, some of them are easier to use than regular install, depending on your platform:

- Unofficial [YunoHost app](https://github.com/Kloadut/shout_ynh) ***Needs transfer from Shout to The Lounge (see [open issue](https://github.com/Kloadut/shout_ynh/issues/4))***
- [OpenShift Online recipe](https://github.com/tomnx/openshift-thelounge) 

Start by creating a Node.js application:

    `rhc app create <appname> nodejs-0.10 --from-code=https://github.com/tomnx/openshift-thelounge.git`

Connect to your application remotely using SSH:

    rhc ssh <appname>

This setup assumes you want to run lounge in its private mode. You will need to create your lounge login:
    
    cd $OPENSHIFT_REPO_DIR
    ./lounge add <username>

Additionally, remove the default user (optional):

    ./lounge remove default

- [Ansible role using Supervisor to keep The Lounge running](https://github.com/astorije/ansible-lounge)
- [Bytesized Hosting](https://bytesized-hosting.com/) as an app for The Lounge.
- [The Lounge on Docker Hub](https://hub.docker.com/r/w7pea/docker-lounge/) `docker pull W7PEA/docker-lounge` 
- [ArchLinux AUR package](https://aur.archlinux.org/packages/thelounge/)
  The package provides both a system and a user service to allow you to run The Lounge as your liking. Simply build and install the AUR package, and start the service:
  - **[System](https://wiki.archlinux.org/index.php/Systemd):** `systemctl start thelounge.service`. The configuration is stored in `/etc/thelounge`and runs as `thelounge` user.
  - **[User](https://wiki.archlinux.org/index.php/Systemd/User):** `systemctl --user start thelounge.service`. The configuration is stored in your home directory in `~/.lounge`.
- [Cozy](https://cozy.io/en/) has an app for Shout **Follow-up with them about transitioning to The Lounge**