# syntax=docker/dockerfile:1

FROM alpine:3 AS rootfs-stage

ARG BOOTSTRAP_URL="https://arch-linux-repo.drzee.net/arch/tarballs/os/aarch64/archlinux-bootstrap-latest-aarch64.tar.zst"
ARG REPO_KEY_URL="https://arch-linux-repo.drzee.net/arch/extra/os/aarch64/public.key"

RUN \
  apk add --no-cache \
    curl \
    tar \
    zstd

RUN \
  echo "**** download/extract bootstrap rootfs ****" && \
  curl -fsSL -o /rootfs.tar.zst "${BOOTSTRAP_URL}" && \
  mkdir /extract && \
  tar --zstd -xf /rootfs.tar.zst -C /extract && \
  if [ -d /extract/root.aarch64 ]; then \
    mv /extract/root.aarch64 /root-out ; \
  else \
    mv /extract /root-out ; \
  fi && \
  rm -rf /extract /rootfs.tar.zst && \
  curl -fsSL -o /root-out/tmp/drzee.key "${REPO_KEY_URL}"

# runtime stage
FROM scratch
COPY --from=rootfs-stage /root-out/ /

ENV TERM="xterm"

RUN \
  echo "**** configure locale ****" && \
  echo "en_US.UTF-8 UTF-8" > /etc/locale.gen && \
  locale-gen && \
  echo "**** configure pacman ****" && \
  sed -i 's/^DownloadUser = alpm/#DownloadUser = alpm/' /etc/pacman.conf && \
  sed -i 's/^CheckSpace/#CheckSpace/' /etc/pacman.conf && \
  echo "**** initialize pacman keyring ****" && \
  pacman-key --init && \
  pacman-key --populate archlinux && \
  pacman-key --add /tmp/drzee.key && \
  pacman-key --lsign-key "$(gpg --show-keys --with-colons /tmp/drzee.key | awk -F: '/^fpr:/ {print $10; exit}')" && \
  echo "**** install build dependencies ****" && \
  pacman -Syu --noconfirm base-devel ccache devtools git sudo && \
  echo "**** create builder user ****" && \
  useradd -m -G wheel builder && \
  echo "builder ALL=(ALL) NOPASSWD: ALL" > /etc/sudoers.d/builder && \
  echo "**** cleanup ****" && \
  rm -rf /var/cache/pacman/pkg/* /tmp/*

USER builder
ENV HOME="/home/builder"
WORKDIR /home/builder

ENTRYPOINT ["/bin/bash"]
