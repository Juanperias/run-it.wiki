# Installing run-it

currently run-it is not found in nixpkgs, nor in AUR, although the objective is to upload it to some of those packets logs.


But now the only way to install run-it is to compile it manually.

## Installing build requirements
The first thing is to have git and podman installed in arch-based distracts you can do
```bash
sudo pacman -S git podman

```
in nixos can do in your configuration.nix
```nix
  environment.systemPackages = [
    pkgs.git
    pkgs.podman
  ];
```

## Installing rust
to be able to build you need to have rust installed, to install it in most distros you can use, in nixos you can skip this
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

## Compiling from source
to compile it there are two methods in most of distros and nixos

nix or nixos:
```bash
nix develop
```

other distros:
```bash
git clone https://github.com/Juanperias/run-it
cd run-it
cargo install runit --path .
```

and you need to add ~/.cargo/bin and ~/.run-it
```bash
export PATH=~/.cargo/bin:~/.run-it:$PATH
```
