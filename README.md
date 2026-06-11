# apeiron-packages

The package repository for [ApeironOS](https://github.com/shamns23/ApeironOS) —
a from-scratch 32-bit x86 hobby OS.

`Packages` is a Debian-format index; the `.bas` files are Apeiron BASIC
programs. The OS fetches them over plain HTTP (it has no TLS):

```
api update
api install fortune
run fortune.bas
```
