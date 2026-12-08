+++
title = "Exploring a Clean Homelab Deployment (Part 1)"
description = "Experimenting and figuring out diskless Alpine Linux"
date = 2026-12-08
template = "blog-post.html"

[taxonomies]
tags = ["work", "homelab", "technology"]
+++

Hello once again, and please excuse my absence for such a long time. Apart from my abysmal time management, I'm stuck attempting to reach system administration perfection.

### Brief summary

I was involved in a lot of projects such as [dn42](https://dn42.jp/), [CRXN](https://deavmi.assigned.network/projects/crxn), [BNET](https://bnet.eu.org/) using an old af laptop laying around the house repurposed as a homelab server, and later got ambitious hooking up to a global VPS cluster network for experimenting with anycasting, cold-potato routing, etc. Problem was, I did all of this stuff manually, which for every veteran sysops engineer knows, it's a recipe for shit going so wrong so fast. Well, 19yo me didn't care, configured as his heart contended, hooking up more and more ambitious projects... until the infrastructure began to collapse. VPSes I haven't been able to purchase gone down, the cluster network collapsed since of course I didn't think of making it full mesh, free time has shrank and I was left with scraps of what I made in the past barely working.

### I haven't given up the idea

Even so, I still want to continue contributing to these projects and play with my homelab, except this time I would like to make things better. So I went to the drawing board figuring out how to automate my cluster.

#### Ansible

Obviously, the most obvious option is to use a tried and tested tool. After all, a lot of capital and clout has been invested into this project, and it's the most documented afterall. But I was not happy with its architecture, client side push-based state machine. From my experiments, it's very capable of provisioning ready made VMs or client bare metals, but for a living server with as few moving parts as possible, I quickly encountered its inflexibilities. Of course, it was never meant to be pretty to manage, real world deployments just hook up a coding agent and pray for the best. Plus, I do not want to embrace yaml hell, thank you.

#### Nix

Organically, Nix should deliver on what ansible doesn't. It comes with a mathematically beautiful deployment paradigm, effectively ensuring your system comes up with a very predictable state, and an excellent rollback implementation. I do find it very useful on specific niches such as building container images cleanly, but for managing my homelab, I found it clunky, cumbersome, and kinda awful under the hood. To be straight, mathematically it's sound, but engineering wise, it sucks. It's inherently incompatible with the traditional FSH, and it gets over that by filling up resources building up temporary flake directories, gluing them together for packages, interpreting and associating functional paradigms. Its learning curve is big, and looking at production deployments, I do NOT want to look at the code, despite how elegant you'd want to make it.

#### Saltstack, k8s, etckeeper, custom shell/python scripts

No, no, could work but it's not as complete as I want, I try to avoid custom scripts as much as possible to avoid technical debt.

---

Growing frustrated from current solutions, and maybe also contemplating my life choices to a clanker, I came up with an underrated solution:

# Diskless Alpine

If you used Alpine Linux on a Raspberry PI, this is old news for you. But basically, you'd boot a kernel, an initramfs, find an apkovl.tar.gz somewhere (either on a separate partition, storage media, or just on a partition's subdirectory), and apk cache. It will then install all packages from the apk cache, creating a predictable-ish rootfs seed, and overwrite it with the contents from the apkovl. IMHO this is very elegant. Mathematicians would obviously seethe since it does not have any lean certificates guranteeing it's always getting its expected state, and pragmatically packages constantly change their config definitions, service scripts, so on, so yeah, I admit, it has **big** compromises. But based on how I managed servers in the past, and the learning curve I feel comfortable having, I find this approach the best for my usecase.

### We are going to deviate a bit from our standard procedures

The installation, or more specifically, bootstrapping process for a diskless installation is way more involved and complicated than a good ol' `sys` install. For starters, `setup-lbu` expects an opinionated diskless stack (saving the apkovl to a removable drive and loading the kernel image from an alpine removable media) and does not offer an automatic bootloader and kernel provisioner for booting off internal storage. I had to manually figure this out. I planned the partition layout inspired from `data` install type, but with room for a dedicated boot partition:

```bash
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
vda    253:0    0   40G  0 disk
├─vda1 253:1    0    8G  0 part [SWAP]
├─vda2 253:2    0   31G  0 part /var
└─vda3 253:3    0 1024M  0 part /boot
```

I know it may seem unorthodox to see the boot partition as the last partition, but I've seen no issues so far and it's easier to resize it if need may be in the future. The apkovl tarball I decided to save in `/var/lbu/<hostname>.apkovl.tar.gz`. This can be configured inside `/etc/lbu/lbu.conf`:

```bash
DEFAULT_CIPHER=aes-256-cbc

# You can save in a separate partition but I decided to use a directory
# LBU_MEDIA=usb

# Set the LBU_BACKUPDIR variable to save the apkovls
# in a normal directory instead of mounting an external media.
LBU_BACKUPDIR=/var/lbu
```

#### `update-kernel` esoterisms

There are two approaches towards installing the kernel image to the internal storage: either manually copying from the iso/usb image, or using `update-kernel` utility. Since I would obviously like to update the kernel, I decided to try the latter. This tool expects to pass the boot partition mountpoint to install the images. Fair enough. Pressed enter and instantly got OOMed. Wtf happened? 

Apparently the tool builds the kernel and initramfs containers inside the tmpfs. It's slow and error prone with default settings, but setting up `$TMPDIR` to a persistent mountpoint solved the issue, sans the slow part.

```bash
TMPDIR=/var/tmp/mkinitfs update-kernel /boot
```

#### `grub-efi` on hard mode

Installing grub manually is not that hard for a seasoned arch user, however one thing to note is that `/boot/grub/grub.cfg` has to be manually populated since there is no grub-mkconfig script. Here is what I currently use, in the future I would like to see if I can point to `vda2` based on its UUID.

```bash
set timeout=2
set default=0

menuentry "Alpine Diskless" {
	linux /vmlinuz-lts modules=loop,squashfs,ext4 loglevel=7 \
        apkovl=/dev/vda2:/lbu/<hostname>.apkovl.tar.gz
	initrd /initramfs-lts
}
```

#### Don't forget to `lbu`!

You should learn to be accustomed to using `lbu st` and `lbu commit -d` very time you'd make system changes. A feature of this deployment is that if something ever breaks, a reboot silently rollbacks everything using the last commited `apkovl`. 

### What does this try to solve?

A rather elegant approach to automate and backup deployment of different nodes using alpine idiomatic tools, with as less friction as possible for seasoned sysops engineers.

### What comes next?

Since this is the first part of attempting a piece of the stack, later I will expore how to integrate apkovl tarballs into a gitops pipeline, deploy lxc containers for isolating external, dn42 and internal services and software defined networking (with the most suckless network manager ifupdown-ng, the rest suck really bad it's not even funny).

---

#### Inspiration and Further reading:

* [Alpine Diskless wiki page](https://wiki.alpinelinux.org/wiki/Diskless_Mode)
* [Burble's network design](https://dn42.burble.com/network/design/)
* [RedXen's old deployment using metapackages](https://git.redxen.eu/RedXen/aports/)
* [RedXen's current deployment using nix + k8s](https://git.redxen.eu/RedXen/nix-containers)
