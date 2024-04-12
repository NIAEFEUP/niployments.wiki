### Controller commands

Ensure that `helm`, `cilium-cli`, and `avahi` is installed:
```sh
sudo pacman -Sy helm cilium-cli avahi
```

Ensure that your computer can configure IPV4LL routes or install `avahi-autoipd` and then configure it to the target interface connected to the switch.

Ensure that `jmespath` is installed:
```sh
pip install jmespath
```

```sh
TARGET_DEV="end0"
rm ~/.ssh/known_hosts # to avoid failed host verification issues, if multiple tries are made
sudo ip a add 10.10.0.199/24 dev $TARGET_DEV || sudo ip r add 10.10.0.0/24 dev $TARGET_DEV src 10.10.0.199
```