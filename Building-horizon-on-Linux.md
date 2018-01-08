Building horizon on Linux is as simple as `make` after you've cloned this repo. Make sure you got these dependencies installed:
- Gtkmm3 ≥ 3.20
- cairomm-pdf
- librsvg
- util-linux
- yaml-cpp
- sqlite
- boost
- zeromq
- glm
- libgit2
- curl

On Ubuntu ≥17.04 run:
```
sudo apt install libyaml-cpp-dev libsqlite3-dev util-linux librsvg2-dev \
    libcairomm-1.0-dev libepoxy-dev libgtkmm-3.0-dev uuid-dev libboost-dev \
    libzmq5 libzmq3-dev libglm-dev libgit2-dev libcurl4-gnutls-dev liboce-ocaf-dev 
```

On Arch Linux:
```
sudo pacman -S yaml-cpp zeromq gtkmm3 cairomm librsvg sqlite3 libgit2 curl opencascade
````

The resulting binaries are self-contained and don't require any external data files like icons or so.