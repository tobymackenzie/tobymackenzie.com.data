---
date: 2026-12-15T16:11:51-05:00
categories: [computer, www]
tags: [development, setup, linux, os]
id: 4902
name: distrobox
guid: 'https://www.tobymackenzie.com/blog/2026/12/15/distrobox'
---

Ditrobox
========

In my quest to switch to Linux as my main OS, I've been looking for a good development setup.  I kind of want to get a setup like I have on my Mac that uses virtual machines for some stuff, but have had trouble figuring out how to get that to my liking on Linux.  I eventually settled on trying out [Distrobox](https://distrobox.it/) with [Podman](https://podman.io/), a containerized solution that's integrated into the host OS, and I think I like it for at least most of my development needs.  I've made a simple shell wrapper, `devbox`, that makes it easy to set up and run.  It feels nice to work with.
<!--more-->

Distrobox is basically a wrapper for Podman, a Docker alternative, that does a lot of extra integration with the host automatically.  It uses the host home directory, network, devices, etc, so it feels like it is just a shell running on the host.  It also provides integration to the host GUI, so apps can be installed in the container and windows spawned in the host desktop environment.  Any distribution with an OCI / Docker image can be used, allowing the full package repositories of that distro within the container.  It doesn't require host's root to set up containers or do anything within the container.

I'm running OpenSuse Slowroll but went with Ubuntu for the box, since I'm more familiar with it and it has some tools I couldn't find with Zypper.  It starts up quickly once set up and can be left going since it doesn't take any significant resources like a virtual machine would.  Using it feels seamless with the terminal.

I wanted to have my dev environment set up automatically with the tools I want on any capable machine, without having to enter complicated command options each run.  I created a Containerfile to specify the software I wanted to install, which looks like:

``` dockerfile
FROM docker.io/ubuntu:26.04

RUN << END
apt update
apt install -y tmux vim
apt install -y curl lynx w3m whois
apt install -y composer php-cli php-curl php-gd php-imagick php-intl php-mbstring php-xml php-zip phpunit
apt install -y git
apt install -y imagemagick node-postcss rollup sassc yarnpkg uglifyjs
apt install -y shellcheck zsh
END
```

It was a little confusing as to how to use this with Distrobox, but basically, it gets used by Podman to build an image first and then specified for use by Distrobox with command options.  That would look something like:

``` sh
podman build -f ./Containerfile --squash --tag localhost/dev .
podman create --image dev dev
devbox enter --name dev
```

To do this automatically first run and then use that same box without having to specify it going forward, I created a shell script that I call instead of `distrobox whatever`.  I can just call `devbox` whether or not the box is set up and it will start and connect to it.  [That script](https://github.com/tobymackenzie/dotfiles/blob/master/bin/devbox) looks like:

``` sh
#!/bin/sh
if hash 'podman' 2> /dev/null; then
	imagecmd='podman'
elif hash 'docker' 2> /dev/null; then
	imagecmd='docker'
else
	>&2 echo 'No image command found'
	exit 1
fi
if hash 'distrobox' 2> /dev/null; then
	boxcmd='distrobox'
elif hash 'toolbox' 2> /dev/null; then
	boxcmd='toolbox'
else
	>&2 echo 'No box command found'
	exit 1
fi

if ! $imagecmd image exists localhost/dev; then
	echo "building image"
	$imagecmd build -f "$TJMDOT/containers/dev.Containerfile" --squash --tag localhost/dev "$TJMDOT/containers"
fi
if ! ( $boxcmd ls | grep '| dev' > /dev/null ); then
	echo "creating image"
	$boxcmd create --image dev dev
fi
if [ "$#" -eq 0 ]; then
	set -- "$@" 'enter'
fi
if [ "$#" -eq 1 ] && [ "$1" != 'assemble' ] && [ "$1" != 'generate-entry' ] && [ "$1" != 'list' ] && [ "$1" != 'ls' ]; then
	if [ "$1" != 'stop' ]; then
		set -- "$@" '--name'
	fi
	set -- "$@" 'dev'
fi
echo "running $boxcmd $*"
$boxcmd "$@"
```

With all the sharing between host and container, this is not exactly isolated or immune to supply chain attacks.  It also doesn't allow reproducing my server and setup like Vagrant, VirtualBox, and Ansible do on my Mac setup.  But it is at least more isolated than the Homebrew setup I use for most of the rest of my development there.  I will try to figure out how to get Qemu working with Vagrant so I can have a similar setup just for the server testing part.  But that isn't necessary most of the time.

I'd love to figure out a Qubes-like setup, with everything isolated in virtual machines, just using Qemu and company, to isolate against supply chain and other nefarious attacks with the many build tools I use.  But I don't know Qemu well, so I've had trouble getting something I like and that is easy to use.  More notably, that can get heavy and slow quickly.

Distrobox is a good compromise for most of my development needs, I think, and should help convince me to switch Linux to my main OS.
