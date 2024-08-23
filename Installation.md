There are no prebuilt binaries. You have to compile the program yourself. There are 3 basic ways how to do it. Using:

- Rust and Redis installed on host system
- or [Docker](https://docs.docker.com/engine/install/)
- or [Nix](https://nixos.org/download)

## Installation using Rust and Redis
This guide assumes you're using Unix based OS (Linux/MacOS) with Git installed.

1. Install [Rust](https://www.rust-lang.org/tools/install) and [Redis](https://redis.io/docs/getting-started/installation/)
2. Clone the repository using `git clone https://github.com/quick-898/copycat.git` command
3. Enter copycat directory using `cd copycat` command
4. Compile the program using `cargo build --release` command

After that you can find `copycat` file in `/copycat/target/release/` directory.

Make the file executable using `chmod +x copycat` command and move it to project root directory (`/copycat/` folder - same directory where `/src/`, `/frontend/` and `/configuration/` directories are).

Now you can run the program using `./copycat` command. All files (and directories) except `/configuration/`, `/data/`, `/frontend/`, `/scripts/` and `copycat` can be deleted.

## Installation using Docker
TODO

## Installation using Nix
TODO