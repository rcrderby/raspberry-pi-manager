# syntax=docker/dockerfile:1

# Molecule test image: Debian Trixie with systemd, the user rcr, and the
# Raspberry Pi OS files that the roles edit.
FROM debian:trixie-slim@sha256:8aa5a7bf5a1955bddbe7d74fcdd0b91ab30e74362a8b73af672b0481b35b44a0

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

ARG DEBIAN_FRONTEND=noninteractive

# hadolint ignore=DL3008
RUN apt-get update \
    && apt-get install --no-install-recommends -y \
        dbus \
        keyboard-configuration \
        locales \
        procps \
        python3 \
        sudo \
        systemd \
        systemd-sysv \
        tzdata \
    && rm -rf /var/lib/apt/lists/*

RUN useradd --create-home --shell /bin/bash rcr \
    && echo 'rcr ALL=(ALL) NOPASSWD: ALL' > /etc/sudoers.d/010_rcr-nopasswd \
    && chmod 0440 /etc/sudoers.d/010_rcr-nopasswd \
    && mkdir -p /boot/firmware /etc/chromium.d /etc/cloud /etc/lightdm /etc/netplan /usr/share/wayland-sessions \
    && printf '[all]\n' > /boot/firmware/config.txt \
    && printf 'console=serial0,115200 console=tty1 root=/dev/mmcblk0p2 rootwait' > /boot/firmware/cmdline.txt \
    && printf '[Seat:*]\nautologin-user=rcr\nautologin-session=rpd-labwc\n' > /etc/lightdm/lightdm.conf \
    && printf '[Unit]\nDescription=PackageKit stand-in\n[Service]\nType=oneshot\nExecStart=/bin/true\n' > /usr/lib/systemd/system/packagekit.service

CMD ["/lib/systemd/systemd"]
