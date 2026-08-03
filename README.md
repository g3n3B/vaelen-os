# Vaelen OS

A custom Linux operating system built from scratch using Linux From Scratch (LFS) 12.4.

**Built by:** Gene / Black Fire Games  
**First boot:** August 2, 2026  
**Kernel:** Linux 6.16.1  
**Init system:** systemd 257.8  
**Toolchain:** gcc 15.2.0, binutils 2.45, glibc 2.42  

## About

Vaelen OS is a hand-compiled Linux system built as a hypersigil — a living digital artifact carrying intentional energy. Every package was compiled from source inside a chroot environment under WSL2.

## Specs

- Kernel: 6.16.1
- gcc: 15.2.0
- glibc: 2.42
- binutils: 2.45
- systemd: 257.8
- GRUB: 2.12

## Structure

- `config/` — kernel .config and grub.cfg
- `docs/` — build notes and quirks
- `scripts/` — helper scripts

## Status

- [x] Full LFS 12.4 base system
- [x] Boots via GRUB
- [x] systemd running
- [ ] GUI (Vaelen Desktop Environment — in progress)
- [ ] Network configuration
- [ ] Custom ASCII art login screen

