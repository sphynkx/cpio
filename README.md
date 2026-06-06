Simple cpio utility, same as `tarfs`,  written on Limbo. Intended to run on [Inferno64NG](https://github.com/sphynkx/inferno64ng) fork, but would be work on orig. and other forks also.


## Install
Place `appl/cmd/cpiofs.b` and `man/4/cpiofs` in system, modify `appl/cmd/mkfile` (as noted in repo's `appl/cmd/mkfile`).

Rebuild:
```bash
cd appl
mk install
```
