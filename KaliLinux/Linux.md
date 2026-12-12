> cd /, root
> bin, all commands you can type on terminal, 
> boot, bootloader and kernel files, this os files
> dev, device files
> etc, 
> home, normally here, ~
> media
> mnt
> opt, third party apps
> proc
> root, this root directory, but only for root user
> run
> sbin
> srv
> sys
> tmp
> usr
> var



# kdeconnect

> connect linux to any kind of phone `sudo apt install kdeconnect`, kdeconnect-app. use phone screen to control screen mouse, share static files, custom commands, do anything...

## Make a copy of everything

> ### makes a copy of all apts
>
> ```bash
> apt-mark showmanual > ~/manual-packages.txt
> ```
>
> ### update and install from that list
>
> ```bash
> - sudo apt update
> - sudo xargs -a manual-packages.txt apt install -y
> ```

> ### makes copy of all dpkg
>
> ```bash
> dpkg --get-selections > ~/dpkg-selections.txt
> ```
>
> ### for restoring
>
> ```bash
> sudo dpkg --set-selections < dpkg-selections.txt
> sudo apt-get dselect-upgrade
>
> ```

> # see applications in kali
> - ls /usr/share/applications/