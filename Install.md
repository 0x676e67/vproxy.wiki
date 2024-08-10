- curl

```bash
curl -s -o /tmp/install.sh https://raw.githubusercontent.com/0x676e67/vproxy/main/.github/install.sh && bash /tmp/install.sh
```

- cargo

```bash
cargo install vproxy
```

- Dokcer

```bash
docker run --rm -it ghcr.io/0x676e67/vproxy:latest run http
```

- Compile

To compile on a Linux machine (e.g., Ubuntu):

```shell
git clone https://github.com/0x676e67/vproxy.git && cd vproxy
cargo build --release
```