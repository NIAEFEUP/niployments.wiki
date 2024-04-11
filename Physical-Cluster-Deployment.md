### Controller commands

Ensure that `helm` and `cilium-cli` is installed:
```sh
sudo pacman -Sy helm cilium-cli
```

Ensure that `jmespath` is installed:
```sh
pip install jmespath
```

```sh
TARGET_DEV="end0"
rm ~/.ssh/known_hosts # to avoid failed host verification issues, if multiple tries are made
sudo ip a add 10.10.0.199/24 dev $TARGET_DEV || sudo ip r add 10.10.0.0/24 dev $TARGET_DEV src 10.10.0.199
```