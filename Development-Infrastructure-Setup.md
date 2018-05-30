To have a functional development setup, you need two components

1) **[R-dyntrace](https://github.com/PRL-PRG/R-dyntrace/)**
2) **[evaldyntracer](https://github.com/PRL-PRG/evaldyntracer)**

Please find installation/building instructions for both projects in their respective `README.md` files.

Please make sure you fork both repositories and work with your fork. Send pull requests once you have finished working on a feature. I also recommend using clang-format and clang-tidy to ensure that the code has consistent look and feel.

Once the R-dyntrace is installed, it can be used:

```
R_LIBS="/mnt/nvme0/R/x86_64-pc-linux-gnu-library/3.5:/usr/local/lib/R/site-library:/usr/lib/R/site-library:/usr/lib/R/library" R-dyntrace/bin/R

...

> dim(installed.packages())
[1] 10969    16
```