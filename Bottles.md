Linuxbrew uses Ubuntu 16.04 LTS (Xenial Xerus) with glibc 2.23 and GCC 5.4.0 on CircleCI to build precompiled binary bottles. The minimum Linux kernel version required by glibc 2.23 is 2.6.32. The minimum GCC version required to build glibc is 4.7. We plan for the bottling architecture to follow the Ubuntu long term support releases.

# Portable bottles

Formulae that are dependencies of `glibc`, namely `binutils` and `patchelf`, are built on the oldest supported distribution of Linux, currently CentOS 6 and Ubuntu 11.04 LTS (Lucid Lynx). See [Build a portable bottle](https://github.com/Linuxbrew/brew/wiki/Build-a-portable-bottle).

# glibc version

| Distribution   | glibc
|----------------|------
| centos:5       | 2.5
| centos:6       | 2.12
| centos:7       | 2.17
| debian:6       | 2.11.3
| debian:7       | 2.13
| debian:8       | 2.19
| ubuntu:lucid   | 2.11.1
| ubuntu:precise | 2.15
| ubuntu:trusty  | 2.19
| ubuntu:xenial  | 2.23
