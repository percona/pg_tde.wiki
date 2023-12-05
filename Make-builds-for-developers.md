# Building from sources

```sh
./configure
make USE_PGXS=1
sudo make USE_PGXS=1 install
```

# Changes to build scripts

We use autoconf for the make builds. So `configure` shouldn't be edited directly. Any changes instead should be made to `configure.ac` which must be processed with autoconf to produce a configure script.
The whole sequence:
1. Change `configure.ac`.
2. Run `autoconf` to produce an updated `configure`. 
3. Run `automake --add-missing` to update `config.sub` and `config.guess` (needed for configure).
4. Run `./configure` to create `Makefile` based on `Makefile.in`.
5. `make USE_PGXS=1 && sudo make USE_PGXS=1 install`.